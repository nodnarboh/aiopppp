# PPPP ENGINEERING
## Investigating and Improving a PPPP-Based IoT Camera Client

**Author:** [nodnarboh](https://github.com/nodnarboh)  
**Project:** PPPP Engineering  
**Repository:** [nodnarboh/aiopppp](https://github.com/nodnarboh/aiopppp)  
**Upstream project:** [devbis/aiopppp](https://github.com/devbis/aiopppp)  
**Research date:** 22 December 2026  
**Status:** Research documentation and proposed engineering improvements

---

## 1. Introduction

Watchtower began with a straightforward question:

**Could we communicate directly with an IoT camera over its own wireless network, without depending on its manufacturer's mobile application or cloud infrastructure?**

The objective was to investigate the camera's local communication interfaces, understand the protocol used to exchange information with it, and establish an independently operated local video viewer.

The investigation initially followed conventional IP-camera testing approaches. RTSP, ONVIF, HTTP, HTTPS and multicast discovery were examined.

These approaches did not produce a usable video stream.

The investigation subsequently moved towards PPPP, a peer-to-peer communication protocol used by certain IoT camera ecosystems.

Rather than implementing the protocol from scratch, the decision was made to investigate an existing open-source Python implementation and adapt its behaviour to the requirements of the test environment.

This resulted in Watchtower: a locally operated camera client built around the existing `aiopppp` project, with targeted modifications to session management, asynchronous acknowledgement handling, diagnostics and local web access.

## 2. Initial investigation and methodology

The initial hypothesis was that the camera exposed a conventional local network interface.

The investigation followed several stages:

1. Identify the camera's wireless network.
2. Connect a Linux workstation directly to it.
3. Identify the camera's local network address.
4. Examine available network services.
5. Test conventional camera communication protocols.
6. Investigate the protocol used by the manufacturer's application.
7. Identify an existing open-source implementation.
8. Adapt the client for the test environment.
9. Establish a local browser-based viewing interface.

All testing was performed against a camera under our control.

### 2.1 Wireless discovery

The camera exposed its own Wi-Fi network.

NetworkManager was used to identify and connect to the wireless access point.

Example discovery command:

```bash
nmcli device wifi list
```

Connection was established using the identified SSID and BSSID:

```bash
nmcli device wifi connect CAMERA_SSID \
  bssid CAMERA_BSSID
```

The network configuration was inspected using:

```bash
ip -4 address
ip route
nmcli device status
```

The recorded laboratory configuration was:

| Component | Observed value |
|---|---|
| Workstation | Linux ThinkPad T490 |
| Camera gateway | 192.168.1.1 |
| Workstation address | 192.168.1.100/24 |
| Wireless band | 2.4 GHz |
| Discovery protocol investigated | PPPP |

The camera's wireless network was isolated from the workstation's normal internet connection during testing.

### 2.2 Conventional protocol testing

Before investigating proprietary communication, several conventional protocols were examined.

**RTSP**

RTSP is commonly used by network cameras to expose live media streams.

The initial attempt to open a conventional RTSP resource failed.

**ONVIF**

ONVIF discovery and SOAP service requests were attempted.

The test encountered:

```text
ONVIF: [Errno 111] Connection refused
```

No usable ONVIF media endpoint was established.

**HTTP and HTTPS**

HTTP-based service discovery did not reveal a usable local camera interface for the intended video workflow.

**mDNS**

Multicast DNS discovery did not identify a usable service.

These results did not establish that the camera lacked all conventional services. They established that the tested interfaces did not provide the required video access.

This distinction led to the next investigation.

## 3. The PPPP discovery

The manufacturer's mobile application was capable of displaying video even though the conventional RTSP and ONVIF attempts had failed.

This suggested that the camera was communicating through another protocol.

The investigation identified PPPP as the relevant communication mechanism.

PPPP stands for Peer-to-Peer Protocol.

Rather than building an entirely new protocol implementation, the investigation identified an existing Python project:

**[devbis/aiopppp](https://github.com/devbis/aiopppp)**

The project provided an existing implementation of the communication mechanisms needed for the investigation.

Its functionality included:

- Camera discovery.
- Device session establishment.
- Authentication.
- Binary protocol communication.
- Camera status requests.
- Acknowledgement handling.
- Video streaming.
- A local web interface.

The existing project provided the foundation for Watchtower.

### 3.1 Why reuse an existing implementation?

Reusing an existing implementation allowed the investigation to concentrate on understanding the communication flow and improving the client behaviour rather than recreating every protocol component.

The approach was:

1. Obtain the upstream repository.
2. Inspect its Python package structure.
3. Understand its session and HTTP components.
4. Establish a working local environment.
5. Identify the areas requiring modification.
6. Preserve the upstream implementation as the baseline.

This also made it possible to compare our changes directly against the original developer's code.

## 4. Understanding the communication workflow

The successful test followed this general sequence:

```text
Camera Wi-Fi
     |
     v
Linux workstation
     |
     v
PPPP discovery
     |
     v
Camera identification
     |
     v
Session establishment
     |
     v
Authentication
     |
     v
Camera status request
     |
     v
Acknowledgement received
     |
     v
Status response received
     |
     v
Video request
     |
     v
Video data received
     |
     v
Local browser interface
```

### 4.1 Discovery

The client initiated PPPP discovery and identified the camera on its local network.

The observed discovery port was UDP 32108.

### 4.2 Session establishment

The client established a session with the discovered device.

The logs confirmed that the device session had been created and registered.

### 4.3 Authentication

The client performed its login procedure.

During the successful laboratory run, the library's built-in/default credential behaviour was used when the credential fields were left blank.

The client reported:

```text
Login returned: True
```

This was an authenticated session, not an anonymous connection or authentication bypass.

### 4.4 Status requests and acknowledgements

The client requested camera status.

The communication flow involved an acknowledgement and a separate status response.

This distinction became important later when investigating asynchronous request handling.

### 4.5 Video delivery

The client requested video and received data through its existing PPPP implementation.

The local web interface presented the resulting video to the browser.

A successful run returned a substantial video response, and moving video was observed.

The implementation was therefore able to provide a local viewing path without relying on the manufacturer's cloud viewer.

## 5. The upstream implementation

The original project is maintained at:

https://github.com/devbis/aiopppp

The three files investigated and modified were:

| File | Responsibility |
|---|---|
| `__main__.py` | Application entry point and session management |
| `session.py` | Device sessions, requests and acknowledgement handling |
| `http_server.py` | Local browser interface and HTTP routes |

The original repository was preserved separately from the modified Watchtower files.

The development baseline was upstream version 0.2.3, commit:

```text
376b403
```

This allowed the modifications to be examined against the original implementation.

## 6. Watchtower modifications

The investigation identified three areas where targeted changes could improve reliability and usability.

These modifications are documented below using the recovered original and modified source files.

### 6.1 Modification one: `__main__.py`

**Objective: improve device session lifecycle management.**

#### Original implementation

The original implementation created a session when a device was discovered:

```python
session = make_session(
    device,
    on_device_lost=on_device_lost,
    login=login,
    password=password
)

SESSIONS[device.dev_id.dev_id] = session
session.start()
```

The original implementation did not contain the duplicate-session guard introduced in Watchtower.

#### Watchtower modification: duplicate discovery protection

```python
key = device.dev_id.dev_id

if key in SESSIONS:
    logger.info(
        "[WATCHTOWER] Duplicate discovery ignored"
    )
    return
```

**Why we changed it**

A device may be discovered more than once.

Without checking whether a session already exists, repeated discovery events can result in unnecessary session creation.

The modification prevents another session from being created when the device identifier is already registered.

#### Watchtower modification: stale disconnect protection

```python
def session_lost(dev):
    if SESSIONS.get(key) is session:
        on_device_lost(dev)
    else:
        logger.info(
            "[WATCHTOWER] Stale disconnect ignored"
        )
```

**Why we changed it**

Consider the following situation:

1. A camera establishes Session A.
2. Session A becomes disconnected.
3. A replacement Session B is established.
4. A delayed disconnect callback from Session A arrives.

An old callback must not remove the replacement session.

The identity comparison checks whether the session associated with the callback is still the session registered for that device.

This protects the newer session from stale cleanup callbacks.

#### Additional startup protection

The modified implementation also wraps session startup:

```python
try:
    session.start()
    tasks[key] = session.running_tasks()

except Exception:
    if SESSIONS.get(key) is session:
        SESSIONS.pop(key, None)
        tasks.pop(key, None)

    raise
```

This attempts to clean up the registry if session startup fails.

Further testing is required to establish whether partially started background tasks are also cleaned up correctly.

#### Future handling

The modified implementation checks the future before resolving it:

```python
fut = get_new_device_fut()

if fut is not None and not fut.done():
    fut.set_result(None)
```

This avoids attempting to resolve a missing or already-completed future.

**Engineering objective:** prevent unnecessary duplicate sessions, reduce stale-session cleanup problems and improve handling of asynchronous application events.

---

### 6.2 Modification two: `session.py`

**Objective: improve asynchronous acknowledgement handling.**

This was one of the most technically important changes.

The original implementation handled a DRW acknowledgement using the following approach:

```python
if cmd_idx_ack in self.drw_waiters:
    self.drw_waiters[cmd_idx_ack].set_result(pkt)

    await asyncio.sleep(0)

    del self.drw_waiters[cmd_idx_ack]
```

#### The problem

An asynchronous acknowledgement may arrive after the associated future has already completed or been cancelled.

Attempting to resolve an already-completed future can raise an `InvalidStateError`.

There is also a potential race when a request entry is replaced while another coroutine is processing its acknowledgement.

#### Watchtower modification

The modified implementation first retrieves the future:

```python
idx = int.from_bytes(
    pkt.get_payload()[4:6],
    "big"
)

future = self.drw_waiters.get(idx)

if future is None:
    return
```

It then checks whether the future is still pending:

```python
if not future.done():
    future.set_result(pkt)

    await asyncio.sleep(0)
```

Finally, it checks that the dictionary still references the same future before removing it:

```python
if self.drw_waiters.get(idx) is future:
    self.drw_waiters.pop(idx, None)
```

#### Why we changed it

The modified implementation accounts for:

- Unknown acknowledgement indexes.
- Late acknowledgements.
- Already-completed futures.
- Cancelled futures.
- Request entries that may have been replaced.

The identity check is particularly useful because it prevents cleanup from accidentally removing a different future that now occupies the same dictionary index.

#### Additional diagnostic logging

We also introduced logging around the camera status workflow:

```python
logger.info(
    "[WATCHTOWER] Waiting for acknowledgement"
)

await self.wait_ack(idx)

logger.info(
    "[WATCHTOWER] Acknowledgement received"
)

logger.info(
    "[WATCHTOWER] Waiting for status response"
)
```

The setup procedure now also records the login and status stages:

```python
logger.info("[WATCHTOWER] Starting login")

auth = await self.login()

logger.info(
    "[WATCHTOWER] Login returned: %s",
    bool(auth)
)

logger.info(
    "[WATCHTOWER] Requesting camera status"
)

self.dev_properties = await self.get_status()

logger.info(
    "[WATCHTOWER] Camera status received"
)
```

**Engineering objective:** make asynchronous acknowledgement processing more defensive and make failures easier to diagnose.

---

### 6.3 Modification three: `http_server.py`

**Objective: improve browser URL handling and restrict local viewer exposure.**

Two distinct changes were introduced.

#### Change A: URL encoding

The original implementation generated browser routes using the session identifiers directly:

```python
for x in SESSIONS.keys())
```

The modified implementation imports:

```python
from urllib.parse import quote
```

And encodes the identifiers:

```python
for x in (
    quote(key, safe='')
    for key in SESSIONS.keys()
))
```

**Why we changed it**

The camera identifier encountered during testing contained a NUL character.

When represented in a URL, this appeared as `%00`.

Characters with special meanings in URLs need to be represented safely when inserted into a path.

The modification applies percent-encoding to the complete identifier when generating the browser interface.

This is a URL-generation change. It does not introduce a separate server-side NUL-decoding implementation.

The existing route still needs to resolve the decoded identifier correctly, which should be covered by regression testing.

#### Change B: localhost-only binding

The original implementation started the web server using:

```python
site = web.TCPSite(
    runner,
    '0.0.0.0',
    port
)
```

Watchtower changed this to:

```python
site = web.TCPSite(
    runner,
    '127.0.0.1',
    port
)
```

**Why we changed it**

`0.0.0.0` listens on all available network interfaces.

`127.0.0.1` listens only on the local machine.

The Watchtower viewer was intended to run locally on the Linux workstation.

Restricting the listener to localhost reduces the risk of unintentionally exposing the camera control interface to other devices on the network.

The trade-off is that remote devices cannot access the viewer directly through the workstation's LAN address.

**Engineering objective:** handle camera identifiers safely in browser paths and reduce unnecessary network exposure of the local viewing interface.

---

## 7. Summary of the modifications

| File | Original behaviour | Watchtower modification |
|---|---|---|
| `__main__.py` | Session created on discovery | Duplicate discovery protection |
| `__main__.py` | Device cleanup by identifier | Session identity check for stale callbacks |
| `__main__.py` | Limited startup cleanup | Conditional registry cleanup |
| `__main__.py` | Unchecked future resolution | Check future state before resolving |
| `session.py` | Direct ACK future resolution | Check for missing and completed futures |
| `session.py` | Direct waiter deletion | Verify future identity before removal |
| `session.py` | Existing logging | Additional diagnostic milestones |
| `http_server.py` | Raw session IDs in browser URLs | URL-encoded identifiers |
| `http_server.py` | Listener on all interfaces | Localhost-only listener |

The changes are targeted modifications around the existing PPPP implementation.

They do not represent a new implementation of the PPPP protocol itself.

## 8. Testing and observed results

The following observations were recorded during the laboratory investigation.

### Successful observations

- The camera was discovered through PPPP.
- A device session was established.
- Authentication returned a successful result.
- Camera status was received.
- Acknowledgements were observed.
- Video data was received.
- Moving video was displayed in the local browser.
- Camera controls were observed responding during testing.

### Development observations

The recovered laboratory notes also recorded:

- Simulated acknowledgement tests.
- Session registry regression tests.
- Duplicate discovery handling.
- Browser route troubleshooting.
- Intermittent session setup timeouts.
- Empty video responses during some requests.

The earlier recorded regression results were 7/7 simulated ACK tests and 9/9 session registry tests. The original test source and outputs should be retained alongside any future submission before treating these as independently reproducible results.

### Outstanding validation

The following still require formal testing against the contribution branch:

1. Duplicate discovery while a session is active.
2. A stale disconnect arriving after a replacement session is registered.
3. Session startup failure and partial task cleanup.
4. Duplicate or late acknowledgement handling.
5. Cancelled acknowledgement futures.
6. Request-index reuse.
7. URL encoding and route lookup for identifiers containing special characters.
8. Localhost binding and browser functionality.
9. Compatibility with the upstream project's supported Python versions.

No claim is made that these outstanding tests have already passed.

## 9. Security considerations

The investigation demonstrated why local device interfaces deserve attention.

A camera may expose functionality over its own wireless network even when conventional network services are unavailable.

The presence of an open wireless setup network and reusable default credentials can create additional exposure.

In this particular laboratory investigation, the PPPP client successfully authenticated using the library's built-in/default credential behaviour.

This does not demonstrate anonymous access or an authentication bypass.

It also does not establish that the camera is accessible over the public internet.

### Suggested manufacturer improvements

- Unique credentials per device.
- Mandatory credential changes during onboarding.
- Restricted setup access.
- Authentication for all camera control operations.
- Clear local-network security documentation.
- Firmware security updates.
- Rate limiting and logging of authentication failures.

The objective is to make local device access secure by design, rather than assuming that a device is safe simply because it is not publicly accessible.

## 10. Proposed upstream contribution

The modifications may be useful to the maintainers of the original project.

The proposed contribution is focused on:

**Session lifecycle reliability, asynchronous acknowledgement safety, improved diagnostics and local web interface exposure.**

Suggested pull request title:

`Improve session lifecycle handling and local camera viewer reliability`

Suggested branch:

`watchtower-session-improvements`

Before submission, the recovered modifications should be transferred into a clean branch based on the exact upstream revision, tested, reviewed and submitted as focused changes.

The upstream maintainer should be able to inspect each change independently.

The objective is to propose improvements to the existing project, not to imply that the original implementation is fundamentally defective.

## 11. Reproducing the laboratory environment

The upstream repository:

https://github.com/devbis/aiopppp

A clean checkout can be obtained using:

```bash
git clone https://github.com/devbis/aiopppp.git aiopppp

cd aiopppp
```

Create an isolated Python environment:

```bash
python3 -m venv .venv

source .venv/bin/activate

python -m pip install --upgrade pip

python -m pip install .
```

For the recorded laboratory version, the client was launched using:

```bash
python -m aiopppp -a 192.168.1.1
```

The local viewer was then accessed at:

```text
http://127.0.0.1:4000/
```

The above commands describe the recorded environment and should be adapted to the current upstream installation instructions and actual camera network configuration.

A clean upstream installation does not automatically include the Watchtower modifications described in this document.

## 12. Conclusion

Watchtower began as an investigation into whether an IoT camera could be accessed and operated independently of its manufacturer's mobile application and cloud service.

The initial conventional protocol tests did not provide a usable video path.

The investigation then identified PPPP and an existing open-source Python implementation.

By studying that implementation, adapting its session management, improving acknowledgement handling, adding diagnostic visibility and restricting the local web interface to localhost, we established a working local camera viewing workflow.

The most important outcome was not simply displaying a video stream.

It was understanding how the underlying communication workflow operated, identifying areas where the client could be made more resilient and translating those findings into concrete source-code modifications.

The recovered modifications provide a basis for further testing and a potential contribution to the original open-source project.

---

## References

- Original project: https://github.com/devbis/aiopppp
- Watchtower research fork: https://github.com/nodnarboh/aiopppp
- Python documentation: https://docs.python.org/3/
- asyncio documentation: https://docs.python.org/3/library/asyncio.html
- aiohttp documentation: https://docs.aiohttp.org/

---

**Author:** nodnarboh  
**Project:** PPPP Engineering  
**Document:** Engineering investigation and source-code modification record

*This document describes an authorised laboratory investigation. Observations are limited to the tested device and environment and should not be interpreted as proof of equivalent behaviour across all PPPP-enabled cameras.*
