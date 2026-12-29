# Sonde MVP Design

**Scope:** Stage B (MVP) of *Sonde: Minimal SRS, Draft 0.1*, plus the decisions made after that draft (section 0.2).
**Stack:** React single-page app, FastAPI backend, SQLite. Chrome only, English only, a handful of users.

## Contents

- [0. Design summary](#0-design-summary)
- [1. Use case diagrams](#1-use-case-diagrams): UC-1, UC-2
- [2. Class diagrams](#2-class-diagrams): CD-1, CD-2, CD-3
- [3. Sequence diagrams](#3-sequence-diagrams): SD-1 to SD-5
- [4. Activity diagrams](#4-activity-diagrams): AD-1, AD-2, AD-3
- [5. State machine diagrams](#5-state-machine-diagrams): ST-1, ST-2, ST-3
- [6. Component diagram](#6-component-diagram): CO-1
- [7. Package/module diagram](#7-packagemodule-diagram): PK-1
- [8. Deployment diagram](#8-deployment-diagram): DP-1

---

## 0. Design summary

### 0.1 The design in brief

1. **The browser probes, the server judges.** Probes run in the browser because only the browser is on the user's network path. Verdicts are computed on the server because only the server sees DNS queries, source addresses and GeoIP data.
2. **One run is one unit of work.** The client opens a run, receives its configuration and tokens, probes, and submits once. The server evaluates and stores the run.
3. **The server records what it saw itself.** Exit addresses and resolvers come from requests carrying a per-run token, not from values the client reports. WebRTC addresses are the one exception, since only the browser can see them.
4. **The analysis code is pure.** Signal and verdict rules take plain data and return plain data, so they can be unit tested without a network.
5. **One backend process, one database file.** There is no queue, cache server or background worker.

### 0.2 Where this design departs from the SRS draft

The SRS draft still lists several items as open or proposed. The design follows the later decisions.

| SRS Draft 0.1 | This design | Basis |
|---|---|---|
| GAP-1: meaning of "proxy working" | Test the browser's current path; the user labels it | Later decision |
| GAP-2, FR-14: anonymous use, history location open | Email and password accounts; history on the server | Later decision |
| GAP-3: repeated runs | A run starts when the tab opens or on request; nothing runs in the background | Later decision |
| GAP-4: speed test open | Download and upload test, preceded by a low-bandwidth pre-test | Later decision |
| GAP-6: backend stack | FastAPI and SQLite; existing schema adapted (see CD-1) | Later decision, adapted |
| FR-4: server-side curated site list | Targets are added by the user; curated list left out | Later decision |
| FR-12: trend verdict against a 7-day baseline | Plain graphs of latency, download and upload; no trend judgement | Later decision |
| NFR-1: no long-term raw IPs | Exit IP is stored with the run; all other raw addresses are discarded | Later decision |
| NFR-5: Chromium, Firefox, Safari | Chrome only | Later decision |
| History view is in Stage C | A basic graph view is in the MVP | **Design choice:** stored results are of little use if nobody can see them |
| FR-16: export and delete | Delete only; export moves to v1 | **Design choice:** keeps the MVP small |

### 0.3 Vocabulary

| Term | Meaning |
|---|---|
| **Path** | A user-named label for how the browser is currently connected, such as "Home ISP" or "VLESS Frankfurt". Its *kind* is `direct` or `proxy`. |
| **Target** | An HTTPS address the user wants to test from their own network. |
| **Matrix cell** | One combination of control host, port and transport. |
| **Token** | A random, single-run identifier used in hostnames and probe requests. |
| **Observation** | Something our DNS server or probe endpoint saw for a token. |
| **Signal** | One finding of a run, such as "DNS integrity: ok". |
| **Verdict** | The overall result of a run: `healthy`, `degraded`, `blocked` or `leaking`. |

### 0.4 Default limits

These values live in the server's probe configuration and can change without redeploying the client. They are starting points to tune during testing.

| Setting | Default |
|---|---|
| Timeout per probe request | 5 s |
| Budget for a run, excluding the speed test | 30 s |
| Low-bandwidth pre-test | 64 KiB download, warn below 1 Mbps |
| Speed test | 5 MB down, 2 MB up, 10 s cap in each direction |
| Latency samples | 5 on a warm connection, median reported |
| Targets per user | 10 |
| Run expiry | 5 minutes after opening |

---

## 1. Use case diagrams

Mermaid has no native use case diagram, so these use flowcharts: rounded nodes are use cases, rectangles are actors, and the box is the system boundary.

### UC-1: MVP use cases by actor

```mermaid
flowchart LR
    visitor["👤 Visitor"]
    user["👤 Signed-in user"]
    operator["👤 Operator"]

    subgraph sonde["Sonde MVP"]
        direction TB
        register(["Register"])
        signin(["Sign in"])
        paths(["Manage path labels"])
        targets(["Manage targets"])
        run(["Run analysis"])
        history(["View history graphs"])
        delrun(["Delete a run"])
        delacc(["Delete account and data"])
        config(["Edit probe configuration"])
        inspect(["Inspect stored data"])
    end

    visitor --- register
    visitor --- signin
    user --- paths
    user --- targets
    user --- run
    user --- history
    user --- delrun
    user --- delacc
    operator --- config
    operator --- inspect
```

**What it shows.** Everything the MVP lets each actor do. A visitor becomes a signed-in user by registering or signing in. The operator is the developer running the service.

**Details and rules**

- The operator has no screens in the MVP. Configuration is a versioned file on the server, and data is inspected directly in SQLite.
- Because the operator can see stored data, the registration page must say so in plain words.
- Deleting an account removes everything belonging to it at once. There is no soft delete.
- Password reset is not included. With a few users, the operator resets passwords by hand.

### UC-2: Inside "Run analysis"

```mermaid
flowchart LR
    user["👤 Signed-in user"]
    dns["🖥 Authoritative DNS"]
    stun["🖥 STUN server"]
    site["🖥 Target site"]

    subgraph sonde["Run analysis"]
        direction LR
        run(["Run analysis"])
        pretest(["Pre-test bandwidth"])
        reach(["Test reachability"])
        censor(["Check DNS and SNI interference"])
        leak(["Check for leaks"])
        verdict(["Show verdict and signals"])
        warn(["Warn about low bandwidth"])
        speed(["Measure download and upload"])
        cpb(["Report control plane unreachable"])
    end

    user --- run
    run -. "include" .-> pretest
    run -. "include" .-> reach
    run -. "include" .-> censor
    run -. "include" .-> leak
    run -. "include" .-> verdict
    warn -. "extend" .-> pretest
    speed -. "extend" .-> run
    cpb -. "extend" .-> run
    reach --- site
    censor --- dns
    leak --- dns
    leak --- stun
```

**What it shows.** The parts of a run. An `include` arrow points to something that always happens. An `extend` arrow starts at something that happens only under a condition.

**Details and rules**

| Extension | Condition |
|---|---|
| Warn about low bandwidth | The pre-test falls below the threshold |
| Measure download and upload | The user has ticked "include speed test" (off for runs started by opening the tab) |
| Report control plane unreachable | The backend does not answer |

"Test reachability" covers both the port and transport matrix (FR-1) and the user's own targets.

---

## 2. Class diagrams

### CD-1: Domain model

```mermaid
classDiagram
    direction TB

    class User {
        +int id
        +str email
        +str password_hash
        +datetime created_at
    }
    class Session {
        +str token_hash
        +datetime expires_at
    }
    class NetworkPath {
        +int id
        +str name
        +PathKind kind
    }
    class Target {
        +int id
        +str url
        +bool enabled
    }
    class Run {
        +str id
        +RunStatus status
        +RunTrigger trigger
        +datetime started_at
        +int config_version
        +Verdict verdict
        +float latency_ms
        +str exit_ip
        +int exit_asn
        +str exit_country
    }
    class SignalResult {
        +int id
        +SignalKind kind
        +str subject
        +Outcome outcome
        +float latency_ms
        +dict detail
    }
    class SpeedResult {
        +float download_mbps
        +float upload_mbps
    }
    class Observation {
        +str token
        +ObservationKind kind
        +str source_ip
        +datetime seen_at
    }

    class PathKind {
        <<enumeration>>
        direct
        proxy
    }
    class RunStatus {
        <<enumeration>>
        open
        completed
        expired
    }
    class Verdict {
        <<enumeration>>
        healthy
        degraded
        blocked
        leaking
    }
    class Outcome {
        <<enumeration>>
        ok
        failed
        suspected
        leak
        inconclusive
        not_testable
    }
    class SignalKind {
        <<enumeration>>
        matrix_cell
        target
        dns_integrity
        sni_ab
        exit_identity
        dns_leak
        webrtc
        ipv6
    }

    User "1" *-- "0..*" Session
    User "1" *-- "0..*" NetworkPath
    User "1" *-- "0..10" Target
    NetworkPath "1" *-- "0..*" Run
    Run "1" *-- "0..*" SignalResult
    Run "1" *-- "0..1" SpeedResult
    Run "1" *-- "0..*" Observation : temporary

    NetworkPath ..> PathKind
    Run ..> RunStatus
    Run ..> Verdict
    SignalResult ..> Outcome
    SignalResult ..> SignalKind
```

**What it shows.** The stored entities and who owns what. A filled diamond means the part is deleted with its owner, so deleting a user removes every row beneath it.

**Details and rules**

- `Run.verdict` and the exit fields are empty until the run is `completed`.
- `Observation` rows hold raw addresses and are deleted when the run is evaluated or expires. Resolver and WebRTC addresses survive only as ASN and country in `SignalResult.detail`.
- `Target.url` must be `https://`. The browser's certificate check is what proves a response came from the real server rather than a man in the middle. Localhost and private addresses are rejected.
- `SignalResult.subject` names what was tested, for example `wss:8443` or a target URL. It is copied into the result, so later edits to a target do not rewrite history.
- `RunTrigger` is `tab_open` or `manual`. `ObservationKind` is `dns`, `echo_v4` or `echo_v6`.

**How the existing schema carries over**

| Existing table | MVP equivalent | Change |
|---|---|---|
| `proxies` | `network_paths` | Holds a label and kind, not a proxy URL, since the browser cannot open a given proxy |
| `latency_checkpoints` | `targets` | Drops `method`, `timeout` and `proxy_id`; adds an owner |
| `latency_probes` | `signal_results` | Same idea, widened to all signal kinds and grouped by run |
| `speed_tests`, `speed_test_runs` | `speed_results` | One row per run; gains upload |
| `speed_test_configs`, `speed_test_urls` | Probe configuration file | No longer user data |

### CD-2: Backend services

```mermaid
classDiagram
    direction TB

    class AuthService {
        +register(email, password) User
        +sign_in(email, password) SessionToken
        +sign_out(token)
        +delete_account(user)
    }
    class RunService {
        +open_run(user, path_id, trigger) RunPlan
        +submit(user, run_id, report) RunDetail
        +history(user, path_id, start, end) HistoryPoint[]
        +delete_run(user, run_id)
    }
    class ObservationService {
        +record_echo(token, source_ip, family)
        +record_dns(token, resolver_ip)
        +wait_for(run_id, timeout) Observation[]
    }
    class SignalAnalyzer {
        +analyze(evidence) SignalResult[]
    }
    class VerdictEvaluator {
        +evaluate(signals) Verdict
    }
    class RunEvidence {
        +ProbeReport report
        +Observation[] observations
        +PathKind path_kind
        +NetworkIdentity exit
        +NetworkIdentity home
    }
    class NetworkIdentity {
        +int asn
        +str country
    }
    class GeoIpLookup {
        +identify(ip) NetworkIdentity
    }
    class ProbeConfigStore {
        +current() ProbeConfig
    }
    class Repository {
        +transaction()
        +users, paths, targets
        +runs, observations
    }

    RunService --> ProbeConfigStore
    RunService --> ObservationService
    RunService --> GeoIpLookup
    RunService --> SignalAnalyzer
    RunService --> VerdictEvaluator
    RunService --> Repository
    RunService ..> RunEvidence : builds
    SignalAnalyzer ..> RunEvidence : reads
    RunEvidence o-- NetworkIdentity
    GeoIpLookup ..> NetworkIdentity : returns
    AuthService --> Repository
    ObservationService --> Repository
```

**What it shows.** The backend's main classes and their dependencies. `RunService` coordinates a run. `SignalAnalyzer` and `VerdictEvaluator` hold all the judgement and have no dependencies on storage or the network.

**Details and rules**

- `RunEvidence.home` is the identity of the user's most recent completed `direct` run, or empty if there is none. It is what lets Sonde recognise the user's own ISP in a leak (AD-3).
- Every `RunService` method takes the user and checks ownership. Another user's run is reported as "not found".
- `Repository` keeps the conventions of the current `storage` module: explicit transactions, timezone-aware UTC timestamps, one connection per thread.
- `GeoIpLookup` reads a local database file. User addresses are never sent to a third-party lookup service.
- Passwords are hashed with Argon2id. Session tokens are random and stored only as hashes.

### CD-3: Client run engine

```mermaid
classDiagram
    direction TB

    class RunController {
        +RunState state
        +start(path, trigger, includeSpeed)
        +cancel()
    }
    class Probe {
        <<interface>>
        +name string
        +run(plan, signal) ProbeReading[]
    }
    class ProbeReading {
        +kind string
        +subject string
        +succeeded boolean
        +elapsedMs number
        +failure FailureClass
    }
    class FailureClass {
        <<enumeration>>
        timeout
        network_error
        not_testable
    }
    class MatrixProbe
    class TargetProbe
    class DnsTokenProbe
    class SniProbe
    class ExitProbe
    class WebRtcProbe
    class LatencyProbe
    class BandwidthTester {
        +pretest() number
        +measure(plan, signal) SpeedReading
    }
    class ApiClient {
        +health() boolean
        +openRun(pathId, trigger) RunPlan
        +submit(runId, report) RunDetail
        +history(pathId, range) HistoryPoint[]
    }
    class ConnectivityMonitor {
        +check() ConnectivityState
    }
    class HistoryCache {
        +save(points)
        +load() HistoryPoint[]
        +clear()
    }

    RunController --> ApiClient
    RunController --> ConnectivityMonitor
    RunController --> BandwidthTester
    RunController o-- "7" Probe
    Probe <|.. MatrixProbe
    Probe <|.. TargetProbe
    Probe <|.. DnsTokenProbe
    Probe <|.. SniProbe
    Probe <|.. ExitProbe
    Probe <|.. WebRtcProbe
    Probe <|.. LatencyProbe
    Probe ..> ProbeReading : returns
    ProbeReading ..> FailureClass
    ConnectivityMonitor --> ApiClient
    ApiClient --> HistoryCache : saves last history
```

**What it shows.** The TypeScript side of a run. Each probe is one implementation of the `Probe` interface, and `RunController` treats them all the same way.

**Details and rules**

- Probes return *readings*, never conclusions. "The request failed after 5 s" is a reading; "SNI blocking suspected" is a server-side signal.
- `run` takes an `AbortSignal`, so cancelling a run stops every request in progress.
- A browser does not reveal why a cross-origin request failed. `FailureClass` therefore has only the values a browser can honestly report.

**How each probe works in Chrome**

| Probe | Mechanism | Caveat |
|---|---|---|
| Matrix | `fetch`, `WebSocket` and `WebTransport` against control hosts | Restricted ports are reported as `not_testable`. The WebTransport cell, which shows whether HTTP/3 over UDP works, appears only if such an endpoint is configured |
| Target | `fetch` with `mode: "no-cors"`, no credentials, no referrer | The HTTP status is hidden. A site sending `Cross-Origin-Resource-Policy` may look unreachable when it is not |
| DNS token | `fetch` to a hostname that has never existed before | The browser cannot see the resolved address |
| SNI | Alternating `fetch` to two hostnames, twice each | See the edge rules in DP-1 |
| Exit | `fetch` to an IPv4-only and an IPv6-only host | No IPv6 answer is a normal result |
| WebRTC | ICE gathering against our STUN server | Local addresses are masked by Chrome, so only the public address is useful |
| Latency | Five small requests on a warm connection | Runs first, before other traffic distorts it |

---

## 3. Sequence diagrams

### SD-1: Complete analysis run

```mermaid
sequenceDiagram
    actor U as User
    participant C as Client
    participant A as API
    participant P as Probe endpoints
    participant T as Target sites
    participant D as SQLite

    U->>C: Open tab or press Run
    C->>P: Pre-test, 64 KiB download
    P-->>C: Data
    opt Below bandwidth threshold
        C->>U: Warn and offer choices
        U-->>C: Run all, skip speed test, or cancel
    end

    C->>A: POST /api/runs (path, trigger)
    A->>D: Insert run as open
    A-->>C: Run plan: config, tokens, targets

    C->>P: Latency samples
    P-->>C: Replies
    par Matrix, DNS, SNI, exit and WebRTC
        C->>P: Probe requests carrying tokens
        P->>D: Store observations
        P-->>C: Replies or failures
    and User targets
        C->>T: HTTPS requests
        T-->>C: Opaque responses or failures
    end

    opt Speed test included
        C->>P: Download, then upload
        P-->>C: Transfer finished
    end

    C->>A: POST /api/runs/{id}/report
    A->>D: Read observations and home identity
    A->>A: Analyze signals, evaluate verdict
    A->>D: Store results, delete observations
    A-->>C: Verdict and signals
    C-->>U: Show result with path label
```

**What it shows.** A successful run from start to finish. The API and the probe endpoints are separate participants because they use different hostnames, although one backend process serves both.

**Details and rules**

- The speed test runs last and alone, because it would distort every other measurement.
- One failed probe never stops the run. The failure becomes a reading.
- The result page always names the path label and states that Sonde tested *the browser's current path* (FR-9). It never says that a particular proxy was verified.
- If submitting fails, the client keeps the report in memory and offers a retry while the tab is open.
- Submitting twice is safe: a completed run returns its stored result.

### SD-2: DNS integrity and resolver discovery

```mermaid
sequenceDiagram
    participant C as Client
    participant R as User's resolver
    participant N as Our authoritative DNS
    participant P as Probe endpoint
    participant A as API

    Note over C: Token k7f3 came with the run plan
    C->>R: Resolve k7f3.t.probe.example
    R->>N: Query k7f3.t.probe.example
    N->>A: Report token and resolver address
    N-->>R: Address of the probe endpoint
    R-->>C: Address (genuine or forged)

    alt Address is genuine
        C->>P: GET /echo, TLS name k7f3.t.probe.example
        P->>A: Record echo for the token
        P-->>C: 200
    else Address is forged
        C-xP: Certificate check fails or request times out
    end

    C->>A: Submit report
    A->>A: Compare DNS and echo observations
```

**What it shows.** How a single token answers two questions: was the DNS answer tampered with (FR-2), and which resolver did the lookup (FR-7)?

**Details and rules**

- The token has never been used before, so no cache can answer for it. Every lookup must reach our DNS server.
- A forged address cannot pass as ours, because the forger has no valid certificate for the hostname.
- Our DNS server reports queries to an internal API route protected by a shared secret and not exposed publicly.
- DNS reports can arrive slightly late, so evaluation waits up to 2 seconds for them.
- The rules that turn these facts into a signal are in AD-2.

### SD-3: Leak check

```mermaid
sequenceDiagram
    participant C as Client
    participant P4 as IPv4-only host
    participant P6 as IPv6-only host
    participant S as STUN server
    participant A as API
    participant G as GeoIP file

    par IPv4 exit
        C->>P4: GET /echo with token
        P4->>A: Record source address
    and IPv6 exit
        C->>P6: GET /echo with token
        P6->>A: Record source address, if reached
    and WebRTC
        C->>S: STUN binding request over UDP
        S-->>C: Public address as STUN sees it
    end

    C->>A: Submit report with WebRTC addresses
    A->>G: Identify exit, IPv6, WebRTC and resolver addresses
    G-->>A: ASN and country for each
    A->>A: Compare with exit and home identity
    A-->>C: Leak signals
    Note over A: Only the exit IP is kept. Others are reduced to ASN and country
```

**What it shows.** Four routes by which a real identity can escape: the main exit, IPv6, WebRTC and DNS (covered in SD-2). Each address is identified and compared with the main exit.

**Details and rules**

- **Example of a leak.** A proxy exits in Germany, but STUN sees an address belonging to the user's home ISP. WebRTC traffic is bypassing the proxy.
- Different addresses alone do not prove a leak. A proxy provider may use several addresses in one network, so the comparison uses ASN and country.
- On a `direct` path there is nothing to hide, so addresses are displayed but no leak is reported.

### SD-4: Start-up when the control plane is unreachable

```mermaid
sequenceDiagram
    actor U as User
    participant W as Service worker
    participant C as Client
    participant A as API
    participant H as Reference hosts
    participant I as Local cache

    U->>W: Open Sonde
    W-->>C: Serve cached app files
    C->>A: GET /api/health
    A--xC: No answer
    C->>A: Retry once
    A--xC: No answer

    alt Browser reports it is offline
        C-->>U: You are offline
    else Browser reports it is online
        C->>H: HTTPS requests to neutral hosts
        alt At least one answers
            C-->>U: Your connection works, but Sonde is blocked or down
        else None answers
            C-->>U: No working connection found
        end
    end

    C->>I: Load last history
    I-->>C: Cached points
    C-->>U: Show history as read-only
```

**What it shows.** How the client meets FR-13: it tells the user clearly, separates this failure from others where it can, and keeps earlier history viewable.

**Details and rules**

- From inside the browser, a blocked server looks the same as one that is down. The message must name both possibilities.
- This works only after a successful first visit, because the service worker must already hold the app files. A first-time visitor who is blocked sees the browser's own error page.
- Reference hosts come from the last cached configuration.
- No run is created in this situation, and Sonde makes no attempt to get around the block.
- Signing out clears the local cache.

### SD-5: Sign-in, history and account deletion

```mermaid
sequenceDiagram
    actor U as User
    participant C as Client
    participant A as API
    participant D as SQLite

    U->>C: Enter email and password
    C->>A: POST /api/session
    A->>D: Load user by email
    A->>A: Verify password hash
    alt Credentials are valid
        A->>D: Store session token hash
        A-->>C: 204 and session cookie
    else Credentials are invalid
        A-->>C: 401 with a generic message
    end

    U->>C: Open history, choose path and range
    C->>A: GET /api/history
    A->>D: Select completed runs of this user
    A-->>C: Time, verdict, latency, download, upload
    C->>C: Draw graphs and update local cache

    U->>C: Delete account
    C->>U: Ask for password
    U-->>C: Password
    C->>A: DELETE /api/account
    A->>A: Verify password hash
    A->>D: Delete user, cascading to all data
    A-->>C: 204 and expired cookie
    C->>C: Clear local cache
```

**What it shows.** The account lifecycle around the runs, and the read path behind the history graphs.

**Details and rules**

- The session cookie is `HttpOnly`, `Secure` and `SameSite=Lax`, so page scripts cannot read it. It is never sent to probe hosts.
- The 401 message is the same for an unknown email and a wrong password.
- Graphs plot raw points per path. Runs on different paths are never joined into one line.
- Speed gaps are expected, because most runs do not include a speed test.

---

## 4. Activity diagrams

### AD-1: Client run workflow

```mermaid
flowchart TD
    start((●)) --> health{"Backend<br/>answers?"}
    health -- No --> cpb["Show control plane message<br/>and cached history"] --> stop1(((●)))
    health -- Yes --> path{"Path label<br/>selected?"}
    path -- No --> ask["Ask the user to<br/>label the current path"] --> pre
    path -- Yes --> pre["Pre-test bandwidth"]
    pre --> low{"Below<br/>threshold?"}
    low -- No --> open
    low -- "Pre-test failed" --> nospeed
    low -- Yes --> warn{"User's choice"}
    warn -- Cancel --> stop2(((●)))
    warn -- "Skip speed test" --> nospeed["Turn speed test off"] --> open
    warn -- "Run all" --> open["Open run, receive plan"]
    open --> lat["Measure latency"]
    lat --> fork["━━━ fork ━━━"]
    fork --> m["Matrix"]
    fork --> t["Targets"]
    fork --> d["DNS token"]
    fork --> s["SNI A/B"]
    fork --> l["Exit, IPv6, WebRTC"]
    m --> join["━━━ join ━━━"]
    t --> join
    d --> join
    s --> join
    l --> join
    join --> inc{"Speed test<br/>on?"}
    inc -- Yes --> speed["Download, then upload"] --> submit
    inc -- No --> submit["Submit report"]
    submit --> show["Show verdict and signals"] --> stop3(((●)))
```

**What it shows.** The decisions the client makes during a run. Activities between *fork* and *join* run at the same time, and the join waits for all of them to finish or time out.

**Details and rules**

- A run started by opening the tab uses the last selected path and leaves the speed test off, so opening Sonde never uses much data.
- The label may be out of date if the user has switched proxies since the last run. The path is therefore shown prominently on the result, and a mislabelled run can be deleted.
- The low-bandwidth warning also appears for runs started by opening the tab. Nothing further is sent until the user answers.

### AD-2: Interference analysis (DNS and SNI)

```mermaid
flowchart TD
    start((●)) --> ctrl{"Control host on 443<br/>reachable?"}
    ctrl -- No --> inc1["DNS: inconclusive<br/>SNI: inconclusive"] --> fin(((●)))

    ctrl -- Yes --> echo{"Token host<br/>reached us?"}
    echo -- Yes --> seen1{"DNS query<br/>seen?"}
    seen1 -- Yes --> dok["DNS: ok"]
    seen1 -- No --> dinc["DNS: inconclusive"]
    echo -- No --> dsus["DNS: suspected<br/>tampering"]

    dok --> neutral
    dinc --> neutral
    dsus --> neutral{"Neutral name<br/>worked?"}
    neutral -- No --> sinc["SNI: inconclusive"] --> fin
    neutral -- Yes --> sens{"Sensitive name<br/>worked at least once?"}
    sens -- Yes --> sok["SNI: ok"] --> fin
    sens -- No --> ssus["SNI: suspected<br/>name-based blocking"] --> fin
```

**What it shows.** How `SignalAnalyzer` turns readings and observations into the DNS and SNI signals. The control host is checked first, because without a working baseline a failure proves nothing.

**Details and rules**

- The control, token, neutral and sensitive hosts share the same server address. If one name works and another fails, the *name* is the likely cause.
- When DNS is `suspected`, the detail records whether our DNS server saw the query. "Seen, but the host was never reached" suggests a forged answer. "Never seen" suggests the lookup was intercepted or dropped.
- The browser cannot fully separate SNI blocking from DNS tampering aimed at the sensitive name. The wording is therefore "name-based blocking", and the result never goes beyond `suspected`.

| Neutral name | Sensitive name | Signal |
|---|---|---|
| works | works | ok |
| works | fails both times | suspected |
| fails | works or fails | inconclusive |

### AD-3: Leak rules and overall verdict

```mermaid
flowchart TD
    start((●)) --> kind{"Path kind?"}
    kind -- direct --> info["Leak signals: ok<br/>addresses shown for information"]
    kind -- proxy --> each["For the exit and each IPv6,<br/>WebRTC and resolver address"]
    each --> home{"Same ASN as<br/>home network?"}
    home -- Yes --> leak["leak"]
    home -- "No, or home unknown" --> country{"Same country<br/>as exit?"}
    country -- Yes --> ok["ok"]
    country -- No --> susp["suspected"]
    country -- "Cannot identify" --> inc["inconclusive"]

    info --> v1
    leak --> v1
    ok --> v1
    susp --> v1
    inc --> v1{"Any leak signal is<br/>leak or suspected?"}
    v1 -- Yes --> vleak["Verdict: LEAKING"] --> fin(((●)))
    v1 -- No --> v2{"All testable matrix cells failed,<br/>or 2+ targets and none answered?"}
    v2 -- Yes --> vblock["Verdict: BLOCKED"] --> fin
    v2 -- No --> v3{"Any signal failed<br/>or suspected?"}
    v3 -- Yes --> vdeg["Verdict: DEGRADED"] --> fin
    v3 -- No --> vok["Verdict: HEALTHY"] --> fin
```

**What it shows.** The upper half judges each address. The lower half combines all signals into one verdict, checking the most serious condition first.

**Details and rules**

- **Order of severity:** leaking, blocked, degraded, healthy. A run that is both leaking and partly blocked is reported as leaking, because that is the more dangerous problem.
- A *suspected* leak is enough for a `leaking` verdict. For this audience a missed leak costs more than a false alarm. The signal is still labelled "suspected".
- If the exit itself is on the home network, the proxy is probably not in use at all. This is the main answer to "is my proxy working right now?"
- Home is known only after the user has completed a run on a `direct` path. The UI should suggest doing this first. It can be out of date if the user has changed networks.
- `healthy` means "no problem found", not "proven safe". Inconclusive and untestable signals are always listed beside the verdict (NFR-3).

| Path | Exit | WebRTC | Resolver | Matrix | Verdict |
|---|---|---|---|---|---|
| proxy | Germany, hosting ASN | home ISP ASN | Germany | all ok | leaking |
| proxy | home ISP ASN | home ISP ASN | home ISP ASN | all ok | leaking (proxy not in use) |
| proxy | Germany, hosting ASN | none seen | Germany | 8443 fails | degraded |
| direct | home ISP ASN | home ISP ASN | home ISP ASN | all ok | healthy |

---

## 5. State machine diagrams

### ST-1: Run in the client

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Pretesting: start
    Pretesting --> AwaitingChoice: low bandwidth
    Pretesting --> Opening: bandwidth ok, or pre-test failed
    AwaitingChoice --> Opening: continue
    AwaitingChoice --> Idle: cancel
    Opening --> Probing: plan received
    Probing --> SpeedTesting: probes done, speed test on
    Probing --> Submitting: probes done, speed test off
    SpeedTesting --> Submitting: finished or time cap reached
    Submitting --> Finished: result received
    Submitting --> SubmitFailed: no answer
    SubmitFailed --> Submitting: retry
    SubmitFailed --> Idle: discard
    Probing --> Idle: cancel
    SpeedTesting --> Idle: cancel
    Opening --> Unreachable: no answer
    Unreachable --> Idle: dismiss
    Finished --> Idle: new run
```

**What it shows.** The states of `RunController`. The run screen displays exactly one of these at a time.

**Details and rules**

- A failed pre-test does not end the run, because probe hosts may be blocked while the API still works. That is exactly the case a `blocked` verdict must report. The run continues with the speed test off.
- Only `Idle` accepts *start*, so two runs can never overlap in one tab.
- There is no "failed" state for probes. Failed probes are results, and the run continues.
- Closing the tab in any state simply drops the client's state. The server handles the abandoned run (ST-2).

### ST-2: Run on the server

```mermaid
stateDiagram-v2
    [*] --> Open: POST /api/runs
    Open --> Completed: report accepted and evaluated
    Open --> Expired: 5 minutes without a report
    Completed --> [*]: deleted by user
    Expired --> [*]: removed

    note right of Open
        Tokens are valid.
        Observations are accepted.
    end note
    note right of Completed
        Verdict is set and never changes.
        Observations are deleted.
    end note
```

**What it shows.** The lifecycle of a stored `Run`. Tokens and observations are usable only while the run is open.

**Details and rules**

- The wait for late DNS reports happens *before* the write transaction starts. Waiting inside it would lock the database and block the very reports being waited for.
- Results, verdict and status are then written in one transaction. If it fails, the run stays `Open` and the client can retry.
- Expiry needs no background job. Each time a run is opened, runs past the limit are expired and removed with their observations. The same cleanup happens at server start.
- History contains only `Completed` runs.
- A verdict is not recalculated when the rules change. `config_version` records which probe configuration produced it.

### ST-3: Connectivity to the control plane

```mermaid
stateDiagram-v2
    [*] --> Checking
    Checking --> Online: backend answers
    Checking --> Offline: browser is offline
    Checking --> ControlPlaneUnreachable: only reference hosts answer
    Checking --> NoConnection: nothing answers
    Online --> Checking: API request gets no answer
    Offline --> Checking: browser back online or retry
    ControlPlaneUnreachable --> Checking: retry
    NoConnection --> Checking: retry
```

**What it shows.** The states of `ConnectivityMonitor`, which decide what the whole app may do.

**Details and rules**

| State | Message | Available |
|---|---|---|
| Online | none | Everything |
| Offline | "You are offline." | Cached history, read-only |
| ControlPlaneUnreachable | "Your connection works, but Sonde can't be reached. It may be blocked on your network, or our server may be down." | Cached history, read-only |
| NoConnection | "No working connection found." | Cached history, read-only |

An HTTP error such as 401 or 500 still counts as an answer. Only a timeout or network failure leads back to `Checking`.

---

## 6. Component diagram

### CO-1: System components

```mermaid
flowchart TB
    subgraph browser["Chrome"]
        ui["Web UI<br/>(React)"]
        engine["Run engine<br/>and probes"]
        sw["Service worker<br/>and local cache"]
    end

    subgraph backend["Backend (FastAPI process)"]
        api["Account, run and<br/>history API"]
        probeapi["Probe endpoints<br/>echo, ping, WebSocket, speed"]
        ingest["Internal DNS<br/>report route"]
        core["Run service<br/>and analysis"]
        store["Storage"]
    end

    subgraph support["Supporting infrastructure"]
        dns["Authoritative DNS"]
        stun["STUN server"]
    end

    db[("SQLite")]
    geo[("GeoIP file")]
    cfg[("Probe config file")]
    sites["Target sites and<br/>reference hosts"]

    ui --> engine
    ui --> sw
    ui -- "HTTPS/JSON" --> api
    engine -- "HTTPS/JSON" --> api
    engine -- "HTTPS, WSS" --> probeapi
    engine -- "UDP" --> stun
    engine -- "HTTPS, opaque" --> sites
    engine -. "lookups via the user's resolver" .-> dns
    dns -- "token, resolver IP" --> ingest

    api --> core
    probeapi --> core
    ingest --> core
    core --> store
    store --> db
    core --> geo
    core --> cfg
```

**What it shows.** The runtime building blocks and how they communicate. Solid arrows point from caller to callee. The dotted arrow is indirect: the browser never contacts our DNS server itself.

**Details and rules**

- **Only `Storage` touches SQLite.** The DNS server reports through the API instead of writing to the database.
- The DNS and STUN servers are assumed to exist. Any DNS server that can report queries will do.
- Adding WebTransport to the matrix needs a separate HTTP/3 endpoint, since the FastAPI process does not serve it. It would be added beside the STUN server.

**API surface**

| Method and route | Purpose |
|---|---|
| `GET /api/health` | Reachability check; no sign-in needed |
| `POST /api/account`, `DELETE /api/account` | Register, delete account and data |
| `POST /api/session`, `DELETE /api/session` | Sign in, sign out |
| `GET, POST /api/paths`, `PATCH, DELETE /api/paths/{id}` | Manage path labels |
| `GET, POST /api/targets`, `PATCH, DELETE /api/targets/{id}` | Manage targets |
| `POST /api/runs` | Open a run, receive its plan |
| `POST /api/runs/{id}/report` | Submit readings, receive the verdict |
| `GET /api/runs/{id}`, `DELETE /api/runs/{id}` | Read or delete one run |
| `GET /api/history?path_id&start&end` | Points for the graphs |
| `POST /internal/dns-observations` | DNS server only; shared secret |
| Probe hosts: `/echo`, `/ping`, `/ws`, `/down`, `/up` | Probe traffic |

---

## 7. Package/module diagram

### PK-1: Source layout and allowed dependencies

```mermaid
flowchart TB
    subgraph web["web/src (TypeScript)"]
        direction TB
        pages["pages<br/>run, history, targets, account"]
        run["run<br/>RunController, connectivity"]
        probes["probes<br/>one file per probe"]
        client["api<br/>ApiClient, types"]
        cache["cache<br/>history, service worker"]
        strings["strings<br/>English UI text"]
        pages --> run
        pages --> client
        pages --> strings
        run --> probes
        run --> client
        client --> cache
    end

    subgraph server["server/sonde (Python)"]
        direction TB
        routes["api<br/>routers, schemas, auth guard"]
        services["services<br/>auth, runs, observations"]
        analysis["analysis<br/>signals, verdict"]
        storage["storage<br/>database, repositories"]
        geo["geo<br/>GeoIpLookup"]
        config["config<br/>settings, probe config"]
        domain["domain<br/>dataclasses, enums"]
        routes --> services
        services --> analysis
        services --> storage
        services --> geo
        services --> config
        analysis --> domain
        storage --> domain
        geo --> domain
    end

    client -. "HTTPS/JSON" .-> routes
```

**What it shows.** The source packages and the direction of imports. An arrow means "may import". Anything not drawn is not allowed.

**Details and rules**

- `analysis` imports only `domain`. This keeps the rules in AD-2 and AD-3 testable with plain data.
- `domain` imports nothing from Sonde. Every package may use it; only the most important arrows are drawn.
- The server's `api` package contains no business logic. It validates input, calls one service and shapes the response.
- UI text lives in `strings`, so other languages can be added later (NFR-6).
- All scripts, fonts and the charting library are bundled. Nothing loads from a CDN (NFR-1).

**What happens to the current code**

| Current module | In the MVP |
|---|---|
| `storage` | Kept as the basis; schema adapted as in CD-1 |
| `config` | Replaced by server settings and the probe configuration |
| `network` | Retired: these probes would measure the server's network, not the user's. The speed test's median and partial-failure logic is worth porting to TypeScript |
| `monitor` | Retired: nothing runs on a schedule |

---

## 8. Deployment diagram

### DP-1: Single-server deployment

```mermaid
flowchart LR
    subgraph device["User's device"]
        chrome["Chrome<br/>Sonde web app"]
    end

    subgraph network["User's network path"]
        path["ISP, or proxy / VPN"]
        resolver["DNS resolver"]
    end

    subgraph vm["Linux server"]
        edge["Reverse proxy<br/>TLS, static files"]
        app["FastAPI<br/>one Uvicorn worker"]
        dns["Authoritative DNS"]
        stun["STUN server"]
        disk[("Disk<br/>SQLite, GeoIP, config")]
    end

    sites["Target sites and<br/>reference hosts"]

    chrome --> path
    chrome --> resolver
    path -- "TCP 443, 8443, ..." --> edge
    path -- "UDP 3478" --> stun
    path -- "TCP 443" --> sites
    resolver -- "UDP/TCP 53" --> dns
    edge -- "localhost HTTP, WS" --> app
    dns -- "localhost HTTP" --> app
    app --> disk
```

**What it shows.** Where each part runs. Everything we operate fits on one server, which is enough for a few users. Hosting location and domains are still undecided (GAP-5), so this is a reference layout.

**Hostnames** (`example` names are placeholders)

| Hostname | Purpose |
|---|---|
| `app.sonde.example` | Web app and API |
| `control.probe.example` | Matrix, latency and speed |
| `*.t.probe.example` | DNS tokens |
| `v4.probe.example`, `v6.probe.example` | Exit address per IP version |
| `neutral-name.example`, `sensitive-looking-name.example` | SNI A/B pair |

**Rules the probes depend on.** Breaking any of these gives wrong results without an error.

1. **Use HTTP/1.1 only on probe hostnames.** With HTTP/2, Chrome may reuse one connection for several names that share an address and certificate. The second name would then never be sent, and the SNI test could pass even though the name is blocked.
2. **Give the neutral and sensitive names separate certificates**, for the same reason.
3. **Do not publish Encrypted Client Hello settings for probe domains.** That would hide the very name the SNI test needs to expose.
4. **Point the control, token, neutral and sensitive names at the same address.** AD-2 relies on it.
5. **Only the reverse proxy may set the client address header.** The app must ignore that header from anyone else, or exit IPs can be faked.
6. **Allow the app's origin on probe hosts** (`Access-Control-Allow-Origin`), so the client can read replies.
7. **Run a single Uvicorn worker** with SQLite in WAL mode and foreign keys switched on for every connection.

**Operational notes**

- Turn off or shorten access logs at the reverse proxy, since they would otherwise keep raw addresses outside the database.
- Rate-limit sign-in, registration, run creation and the speed endpoints at the reverse proxy.
- If the database is backed up, set a short retention period. Deleted accounts remain in backups until those expire.
