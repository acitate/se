# Sonde — Software Requirements Specification (Minimal)

| | |
|---|---|
| **Product** | Sonde |
| **Document type** | Minimal SRS |
| **Version** | 0.1 (draft) |
| **Date** | 2026-12-02 |
| **Status** | Draft for review |

---

## 1. Introduction

### 1.1 Overview

Sonde is a browser-based network diagnostic tool. A logged-in user opens the web app in Chrome, starts a measurement session, and Sonde measures what the browser experiences on its current network path: latency to user-defined HTTPS targets, download and upload speed against Sonde's own endpoints, the exit IP address, and DNS and WebRTC leaks. Results are stored per account and shown as graphs over time, so the user can judge for themselves whether their connection has changed.

### 1.2 Purpose

The purpose of Sonde is to answer two questions for people who route their traffic through proxies or other circumvention tooling:

1. **Is my proxy path working right now, and how well?** (reachability, latency, throughput)
2. **Is my setup leaking my real identity?** (exit IP, DNS resolvers, WebRTC addresses)

This document defines what the first releases of Sonde must do and the constraints they operate under. It is the basis for design, implementation and review.

### 1.3 Scope

**In scope**

- A web application (React front end) and a backend service (FastAPI) with a relational database.
- Email/password accounts, invite-only.
- Measurements performed by the browser while the Sonde tab is open: latency, download speed, upload speed.
- Leak checks: exit IP, DNS leak, WebRTC leak.
- User-managed probe targets (HTTPS endpoints).
- User-defined path labels attached to measurements.
- Per-account storage of results and graphical history.
- Deletion of an account and all its data on the user's request.

**Out of scope for the MVP**

- Any native, desktop, mobile-app or browser-extension component.
- Scheduled or background measurements while the tab is closed.
- Direct probing of the user's proxy (SOCKS/HTTP) by the server or by the page.
- ICMP, raw TCP/UDP and non-HTTPS probes; SNI manipulation tests.
- Automated verdicts, alerts or thresholds on whether the connection "got worse".
- Server-side reachability comparison against user targets (deferred to v1).
- Self-service password reset, email verification, and an administration UI.
- Mirrors, domain rotation or other censorship-resistance of Sonde itself.
- Localization other than English; browsers other than Chrome.

### 1.4 Limitations

These follow from the decision to deliver Sonde purely as a web application.

- **L1 — Browser path only.** A web page cannot choose or inspect its network route. Sonde measures the path the browser is currently using. For a proxy to be measured, the user must already have routed the browser through it (system proxy, TUN/VPN, or a browser extension).
- **L2 — No background operation.** Browsers throttle or suspend inactive tabs and Sonde has no native component. Measurements run only while a Sonde tab is open and a session is running.
- **L3 — HTTPS-only reachability.** Targets are probed with HTTPS requests from the page. Raw port, protocol, ICMP and SNI-level testing is not possible from a browser.
- **L4 — Opaque failure causes.** The browser reports failed requests without detail. A timeout, DNS failure, connection reset and TLS failure (including interception) all appear as "unreachable". Sonde cannot tell the user why a target failed.
- **L5 — Cross-origin visibility.** Responses from user-defined targets are generally opaque to the page. Sonde can tell that a response arrived and how long it took, not what it contained.
- **L6 — Timing precision.** Measured latency includes browser, JavaScript and (on first use of a connection) TLS handshake overhead, and is therefore not equivalent to ICMP ping.
- **L7 — Server sees identifying data.** The backend necessarily observes the user's exit IP, and the developer can view stored data (see BR-4, BR-5).
- **L8 — Control plane reachability.** If the Sonde backend itself is blocked from the user's network, Sonde does not work. Detection and messaging for this case are planned for v1.

### 1.5 Target Demographic

- **Primary:** technically capable individuals who operate their own proxy/circumvention setups (e.g. VLESS/VMess/Shadowsocks/SOCKS chains) and want to verify behavior and leakage.
- **Secondary:** users of VPNs or commercial proxies who want a simple way to see whether their connection is stable and not leaking.
- **MVP audience:** a small number (a few) of invited testers of mixed technical skill, on Chrome, on any desktop operating system, using English.

### 1.6 Vision

Sonde becomes a trustworthy, low-friction "dashboard for your connection": open a tab, press start, and immediately see whether your path works, how fast it is, how it changes over time, and whether it leaks. Over time it grows into richer analysis (control comparison, blocking detection, curated target sets) without requiring users to install anything.

### 1.7 Assumptions

- **A1** — The user runs a current version of Chrome with JavaScript, WebRTC and cookies enabled.
- **A2** — For proxy measurement, the user has already routed the browser through their proxy before starting a session.
- **A3** — The supporting infrastructure is available and operational: hosting for the backend, TLS certificates, an authoritative DNS server for leak-test subdomains, and a STUN server for WebRTC testing.
- **A4** — The backend is reachable from the user's network when measurements are performed (see L8).
- **A5** — User-defined targets are HTTPS endpoints that respond to a standard HTTPS request.
- **A6** — The MVP serves a small user base; no high-scale or high-availability design is required.
- **A7** — Users are invited by the developer; open registration does not exist.
- **A8** — A measurement session is started manually by the user and ends when the user stops it or closes the tab.

---

## 2. Glossary

| Term | Definition |
|---|---|
| **Account** | A registered user identity (email + password) that owns targets, labels and measurement data. |
| **Administrator / Developer** | The person operating Sonde. Has direct access to the database and can issue invitations. |
| **Authoritative DNS server** | A DNS server controlled by Sonde that answers queries for Sonde's leak-test domain and records which resolver asked. |
| **Backend** | The FastAPI server: API, authentication, storage, measurement endpoints and leak-test services. |
| **Baseline** | A reference measurement level used for comparison. Not used for automated analysis in the MVP. |
| **Control plane** | The Sonde backend and its domain, as opposed to the targets being probed. |
| **CORS** | Cross-Origin Resource Sharing; browser rules that restrict what a page can read from other origins. |
| **DNS leak** | A situation where DNS queries are answered by a resolver that reveals the user's real network (e.g. the ISP) instead of the one expected for the proxy path. |
| **Download speed** | Throughput, in megabits per second (Mbps), measured while downloading a payload from a Sonde endpoint. |
| **Exit IP** | The public IP address from which the user's traffic appears to leave toward the internet, as seen by the backend. |
| **FastAPI** | The Python web framework used for the backend. |
| **HTTPS** | HTTP over TLS. The only protocol used for probing targets. |
| **ICE candidate** | A network address a browser discovers for WebRTC connectivity; may reveal local or real public IP addresses. |
| **Invitation** | A one-time code issued by the developer that allows a new account to be created. |
| **Latency** | Elapsed time, in milliseconds, between sending an HTTPS request and receiving its response (or its headers), measured in the browser. |
| **Low-bandwidth warning** | A message shown before speed tests when the pre-test indicates a slow connection. |
| **MITM (man-in-the-middle)** | A party that intercepts traffic between the browser and the real server. |
| **Opaque response** | A cross-origin response whose content and status the page cannot read, but whose arrival it can observe. |
| **Path** | The network route a browser's traffic currently takes (e.g. direct, via a specific proxy). |
| **Path label** | A user-defined name attached to a session or measurement to identify the path being tested (e.g. "direct", "xray-chain"). |
| **Pre-test** | A short, small transfer used to estimate connection speed before a full speed test. |
| **Probe** | A single measurement request sent to a target or Sonde endpoint. |
| **Probe target / Target** | A user-added HTTPS URL that Sonde probes for reachability and latency. |
| **Proxy (SOCKS/HTTP)** | An intermediary that relays the user's traffic. Sonde does not connect to the proxy directly; it observes its effect on the browser. |
| **Reachable** | A target is reachable if an HTTPS request to it completes with any HTTP status code. |
| **Session** | A period during which the user has started measurements and the tab remains open. |
| **SNI (Server Name Indication)** | The TLS extension that carries the hostname; used by censors for filtering. Not testable from a browser. |
| **SRS** | Software Requirements Specification, this document. |
| **STUN** | A protocol/server used by WebRTC to discover a client's public address. |
| **Throttling** | Deliberate or incidental limiting of a connection's speed. |
| **TLS** | Transport Layer Security; provides encryption and server authentication for HTTPS. |
| **Upload speed** | Throughput, in Mbps, measured while sending a payload to a Sonde endpoint. |
| **Web Worker** | A browser mechanism for running scripts in a background thread of the page, used to keep timing steady. |
| **WebRTC leak** | Exposure of the user's real local or public IP addresses through WebRTC ICE candidates. |

---

## 3. User Requirements

### 3.1 Roles

| Role | Description |
|---|---|
| **User** | An invited, registered person who runs measurements and views their own history. Can see and manage only their own data. |
| **Developer (Administrator)** | Operates Sonde. Issues invitations, resets passwords on request, and can view all stored data directly in the database. Has no in-app administration interface in the MVP. |

### 3.2 User functionality

| ID | Requirement |
|---|---|
| **UR-1** | As a user, I can create an account with an invitation code, an email and a password. |
| **UR-2** | As a user, I can log in and log out. |
| **UR-3** | As a user, I can add, edit and remove HTTPS probe targets that I want monitored. |
| **UR-4** | As a user, I can set a path label that describes the connection path I am currently testing. |
| **UR-5** | As a user, I can start and stop a measurement session. While it runs, Sonde repeatedly measures latency to my targets and Sonde's endpoints. |
| **UR-6** | As a user, I can run download and upload speed tests, and I am warned first if my connection appears slow. |
| **UR-7** | As a user, I can see whether each target is reachable and its current latency. |
| **UR-8** | As a user, I can run the leak checks and see my exit IP, the DNS resolvers detected, and any WebRTC addresses exposed, with a clear indication of what looks like a leak. |
| **UR-9** | As a user, I can view graphs of latency, download speed and upload speed over time, filtered by time range, target and path label. |
| **UR-10** | As a user, I am clearly told that measurements only run while the tab is open and that the browser path (not a direct proxy connection) is what is measured. |
| **UR-11** | As a user, I am clearly told what data Sonde stores, including my exit IP, and that the developer can view it. |
| **UR-12** | As a user, I can delete my account and all my data. |

### 3.3 Developer functionality

| ID | Requirement |
|---|---|
| **UR-13** | As the developer, I can create invitation codes. |
| **UR-14** | As the developer, I can view stored data and reset a user's password through direct database access. |

---

## 4. System Architecture

### 4.1 Overview

Sonde is a web application consisting of a React single-page application running in the user's browser and a FastAPI backend with a relational database. The browser performs all measurements. The backend hosts the measurement endpoints, the leak-test services, and the storage and authentication of results.

### 4.2 Diagram

```mermaid
flowchart LR
    subgraph Browser["User's browser (Chrome)"]
        UI["React SPA<br/>(UI, graphs, auth)"]
        W["Web Worker<br/>(measurement engine)"]
        RTC["WebRTC<br/>(ICE candidates)"]
        UI --> W
        UI --> RTC
    end

    subgraph Backend["Sonde backend"]
        API["FastAPI<br/>REST API + auth"]
        EP["Measurement endpoints<br/>(echo, download, upload,<br/>exit-IP reflector)"]
        DB[("Relational<br/>database")]
        API --> DB
    end

    subgraph Infra["Supporting services"]
        DNS["Authoritative DNS<br/>(leak-test domain)"]
        STUN["STUN server"]
    end

    T["User-defined<br/>HTTPS targets"]

    UI <-->|"HTTPS (API)"| API
    W -->|"latency, speed probes"| EP
    W -->|"reachability probes"| T
    W -->|"unique subdomain lookups"| DNS
    RTC -->|"candidate gathering"| STUN
    DNS -->|"resolver observations"| API
    EP -->|"exit IP seen"| API
```

### 4.3 Responsibility table

| Component | Responsibilities |
|---|---|
| **React SPA** | Login/registration UI; target and path-label management; session control; low-bandwidth warning; display of live results, leak results and history graphs; informing the user of limitations and data handling. |
| **Web Worker (measurement engine)** | Runs probes with stable timing: latency to targets and Sonde endpoints, pre-test, download and upload tests; classifies targets as reachable/unreachable; reports results to the SPA. Runs only while the tab is open. |
| **WebRTC (browser)** | Gathers ICE candidates using the STUN server so the SPA can detect exposed addresses. |
| **FastAPI backend (API)** | Authentication and sessions; invitation validation; CRUD for targets, labels and measurements; storage of results; account and data deletion; serving history queries. |
| **Measurement endpoints** | Serve an echo/latency endpoint, a download payload, an upload sink, and an exit-IP reflector. Record the exit IP seen for the requesting client. |
| **Relational database** | Persistent storage of accounts, invitations, targets, labels, measurements and leak results. Enforces ownership and integrity constraints. |
| **Authoritative DNS server** | Answers queries for unique leak-test subdomains and records which resolver IP made each query, so the backend can report DNS resolvers. |
| **STUN server** | Supports WebRTC candidate discovery. |
| **User-defined targets** | External HTTPS hosts probed by the browser. Not controlled by Sonde. |
| **Developer** | Operates infrastructure, issues invitations, views data and resets passwords directly. |

---

## 5. System Requirements

### 5.1 Business rules

| ID | Rule |
|---|---|
| **BR-1** | Sonde measures the browser's current network path only. It does not connect to or configure proxies. |
| **BR-2** | Measurements run only while a Sonde tab is open and the user has started a session. There is no background or scheduled measurement. |
| **BR-3** | Accounts are invite-only. An invitation code can be used once. |
| **BR-4** | Sonde stores the exit IP observed for each leak check or measurement, since it is part of the analysis. |
| **BR-5** | The developer may view all stored user data. Users must be informed of this. |
| **BR-6** | A user's data is deleted when the user requests it. Deleting an account deletes all data it owns. |
| **BR-7** | A user can access only their own data. |
| **BR-8** | A target is **reachable** if an HTTPS request to it completes with any HTTP status code (including 4xx and 5xx). A failed connection, a TLS failure (including an invalid or intercepted certificate) or a timeout is **unreachable**. Sonde does not distinguish between causes of failure. |
| **BR-9** | Only HTTPS targets are accepted. |
| **BR-10** | Sonde presents measurements as graphs and does not issue automatic verdicts about whether a connection has improved or degraded. |
| **BR-11** | Speed tests are preceded by a pre-test; if the connection is slow, the user must confirm before the full test runs. |
| **BR-12** | Every measurement carries the path label the user selected at the time. |
| **BR-13** | Passwords are stored only as salted hashes; the developer cannot read them. Password resets are performed manually by the developer in the MVP. |

### 5.2 Functional requirements

#### Accounts and access

| ID | Requirement |
|---|---|
| **FR-1** | The system shall allow account creation only with a valid, unused invitation code, an email and a password, and shall mark the invitation as used. |
| **FR-2** | The system shall require a unique email per account. |
| **FR-3** | The system shall authenticate users by email and password and maintain a session until logout or expiry. |
| **FR-4** | The system shall store passwords using a modern, salted, slow password-hashing algorithm. |
| **FR-5** | The system shall allow a logged-in user to delete their account, after confirmation, and shall remove all data owned by the account. |
| **FR-6** | The system shall restrict every data read and write to the authenticated owner. |

#### Targets and labels

| ID | Requirement |
|---|---|
| **FR-7** | The system shall let a user create, list, edit and delete HTTPS probe targets, each with a URL and a user-chosen name. |
| **FR-8** | The system shall reject targets that are not valid HTTPS URLs. |
| **FR-9** | The system shall let a user create, select and edit path labels and shall attach the selected label to every session and measurement. |
| **FR-10** | The system shall enforce a configurable maximum number of targets per user (default: 20). |

#### Measurement sessions

| ID | Requirement |
|---|---|
| **FR-11** | The system shall let the user start and stop a measurement session and shall show clearly whether a session is running. |
| **FR-12** | While a session runs, the system shall repeatedly probe each of the user's targets and Sonde's latency endpoint at a configurable interval, using HTTPS requests issued from a Web Worker. |
| **FR-13** | For each probe, the system shall record the target, timestamp, reachable/unreachable result and, when reachable, the latency in milliseconds. |
| **FR-14** | The system shall apply a per-probe timeout and treat expiry as unreachable. |
| **FR-15** | The system shall stop all measurements when the user stops the session or closes the tab. |
| **FR-16** | The system shall inform the user, before and during a session, that measurements stop when the tab is closed. |

#### Speed tests

| ID | Requirement |
|---|---|
| **FR-17** | Before a speed test, the system shall run a pre-test consisting of a small fixed-size transfer (default 256 KB) with Sonde's backend and compute the observed speed. |
| **FR-18** | If the pre-test speed is below a configurable threshold (default 2 Mbps), the system shall warn the user and require confirmation before proceeding. |
| **FR-19** | The system shall measure download speed by downloading a payload from a Sonde endpoint and compute throughput in Mbps. |
| **FR-20** | The system shall measure upload speed by uploading a payload to a Sonde endpoint and compute throughput in Mbps. |
| **FR-21** | The system shall record each speed test with its timestamp, download and upload results and the path label, and shall record failures as failed tests. |
| **FR-22** | The system shall let the user run a speed test on demand, and as part of a session at a user-selected interval. |

#### Leak checks

| ID | Requirement |
|---|---|
| **FR-23** | The system shall report the exit IP as observed by the backend for the user's current path. |
| **FR-24** | The system shall perform a DNS leak check by causing the browser to resolve unique subdomains of the leak-test domain, and shall report the resolver addresses recorded by the authoritative DNS server. |
| **FR-25** | The system shall perform a WebRTC leak check by gathering ICE candidates and shall report exposed local and public addresses. |
| **FR-26** | The system shall flag as a potential leak any WebRTC public address that differs from the observed exit IP, and shall present DNS resolver information so the user can judge whether it matches their expected path. |
| **FR-27** | The system shall store the results of each leak check, including the exit IP, with its timestamp and path label. |

#### History and visualization

| ID | Requirement |
|---|---|
| **FR-28** | The system shall display graphs of latency (per target), download speed and upload speed over time. |
| **FR-29** | The system shall let the user filter graphs by time range, target and path label. |
| **FR-30** | The system shall display failed or unreachable probes distinctly in graphs so gaps are visible. |
| **FR-31** | The system shall display the most recent leak check results and previous results on request. |

#### Information to users

| ID | Requirement |
|---|---|
| **FR-32** | The system shall present, in the application, the limitations in §1.4 that affect interpretation (browser path only, tab must stay open, reachability meaning, failure causes unknown). |
| **FR-33** | The system shall present a data-handling notice stating what is stored (including exit IPs), that the developer can view it, and how to delete it. |

#### Developer operations

| ID | Requirement |
|---|---|
| **FR-34** | The system shall support creation of invitation codes by the developer (command-line or direct database access; no UI required). |
| **FR-35** | The system shall allow the developer to reset a user's password by direct operation on the database or a script. |

#### Data stored

The system shall persist the following entities, each owned by an account where applicable:

| Entity | Key contents |
|---|---|
| **Account** | Email, password hash, creation time. |
| **Invitation** | Code, used flag, account that used it, creation time. |
| **Target** | Owner, name, HTTPS URL, creation time. |
| **Path label** | Owner, name. |
| **Session** | Owner, path label, start time, end time. |
| **Latency probe** | Owner, session, target (or Sonde endpoint), timestamp, reachable flag, latency in ms (when reachable), path label. |
| **Speed test** | Owner, session, timestamp, path label, download Mbps, upload Mbps, success/failure, pre-test speed. |
| **Leak check** | Owner, timestamp, path label, exit IP, DNS resolver addresses, WebRTC addresses, flagged-as-leak indicator. |

### 5.3 Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| **NFR-1** | Compatibility | The web application shall work on current stable Chrome on Windows, macOS and Linux. Other browsers are not supported in the MVP. |
| **NFR-2** | Language | The user interface shall be in English. |
| **NFR-3** | Capacity | The system shall support at least 10 concurrent users without degraded measurement accuracy. |
| **NFR-4** | Measurement accuracy | Probe timing shall be taken in a Web Worker using a high-resolution timer. The measurement endpoints shall add negligible server processing time to latency probes (target: under 5 ms). |
| **NFR-5** | Measurement impact | Speed-test payload sizes and probe frequency shall be limited so that a session does not consume excessive data. Defaults shall be documented and adjustable. |
| **NFR-6** | Security | All traffic between browser and backend shall use HTTPS. Sessions shall use secure, HTTP-only cookies. Authentication endpoints shall be rate-limited. |
| **NFR-7** | Security | All data access shall be authorized per account (see FR-6). Input shall be validated and parameterized queries used for database access. |
| **NFR-8** | Privacy | The system shall store no more than the data listed in §5.2; no third-party analytics or trackers shall be included. |
| **NFR-9** | Reliability | A failed or interrupted probe shall not stop the session or lose previously stored results. |
| **NFR-10** | Reliability | Account deletion shall be atomic: either all of the user's data is removed or none. |
| **NFR-11** | Usability | The measurement state (idle/running/warning) and the active path label shall be visible at all times during a session. |
| **NFR-12** | Usability | Leak results shall use plain wording that distinguishes "possible leak" from "no leak detected". |
| **NFR-13** | Maintainability | Backend and front end shall be separate deployable units with a documented REST API. |
| **NFR-14** | Data retention | Data shall be retained until the user deletes it; no automatic expiry is applied in the MVP. |

---

## 6. System Evolution and Roadmap

### 6.1 Phases

**Phase 1 — First working version**

- Invite-only email/password accounts and the FastAPI backend with storage.
- A manual run of latency and download/upload speed against Sonde's endpoints.
- Exit IP display.
- WebRTC and DNS leak checks.

**Phase 2 — MVP**

- User-managed HTTPS targets with reachability and latency probing from the browser.
- Sessions with repeated probing while the tab is open.
- Pre-test and low-bandwidth warning.
- Stored history and graphs of latency, download and upload.
- Path labels.
- Account deletion and the data-handling notice.
- Chrome, English, a small group of invited testers.

**Phase 3 — v1**

- Server-side reachability comparison ("control comparison"): the backend probes user targets and the result is compared with the browser's, to help distinguish blocking from a target being down. Requires protection against server-side request forgery (restricted schemes/ports, no private or internal addresses).
- Detection and clear messaging when the Sonde backend itself is unreachable.
- A curated list of well-known sites as ready-made targets.
- Data export.
- Additional browsers and languages.
- Refinements based on tester feedback.

### 6.2 Future considerations (not committed)

- Self-service password reset and email verification (requires email delivery).
- Administration interface for invitations and user management.
- Optional lightweight alerts or trend indicators on top of the graphs.
- A native or extension companion to enable background measurement and direct proxy probing, should the web-only constraint be revisited.
- Hardening and scaling for a larger user base.

### 6.3 Dependencies and risks

| Item | Impact | Mitigation |
|---|---|---|
| Browser timing and CORS limits (L3–L6) | Measurements are coarser than native tools and failure causes are opaque. | State limits clearly in the UI; treat results as trends, not exact values. |
| Backend blocked from user networks (L8) | Sonde cannot run for those users. | Detect and message in v1; no mitigation beyond that in the MVP. |
| Developer visibility of exit IPs (BR-4, BR-5) | Privacy-sensitive data held by the operator. | Clear notice, minimal data, deletion on request. |
| Dependence on DNS and STUN infrastructure (A3) | Leak checks fail if unavailable. | Assumed available; monitored by the operator. |
