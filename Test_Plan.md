# Test Plan — Smart Closet Mirror

**Team:** Bull Riders — Rehman Khalid, Jace Schubert, Clare Hooper, Arya Garg  
**Course:** Senior Design (CS 5001), University of Cincinnati  
**Faculty advisor:** Dr. Hrishikesh Bhide  
**Document:** `/Test_Plan.md` · **Version:** 1.0 (written 2026-12-02 for the final design report; no case has been run) · **Drafted by:** Arya Garg; every case is open to team review  
**Traces to:** [`Requirements_Document.md`](Requirements_Document.md) and the traceability matrix in [`Technical_Specification.md`](Technical_Specification.md) §5 and [`README.md`](README.md) §3.4. Every REQ, NFR, CON and TC ID below refers to those documents.

**ID scheme.** `TC-NN` is the case ID used in the traceability matrix, one per requirement. Where a requirement needs more than one case, the extra cases are `TC-NNa`, `TC-NNb`, `TC-NNc`. The matrix is unchanged by this document.

---

## 1. Scope

### 1.1 In scope

| Requirement ID | Component | Notes |
| --- | --- | --- |
| REQ-01, REQ-02, REQ-03 | L6 Decision, L7 Connectors | Recommendation, missing-category notice, weather fallback |
| REQ-04, REQ-05 | L4 Wardrobe | Garment create / update / delete over the phone API |
| REQ-06, NFR-06 | Ops, Health, Watchdog (`scmctl`), L1 Capture | Rollback, USB disconnect recovery |
| REQ-07, REQ-08, NFR-03 | L1 Capture, L8 Presentation | Consent gate, revocation, memory-only frames |
| REQ-09, NFR-04 | Glue: Auth, L8 Presentation | Profile isolation, PIN keypad, lockout |
| REQ-10 | L6 Decision | Buy / skip verdict |
| REQ-11 | L5 Try-on, L2 Perception | Could-have; demonstration only |
| NFR-01, NFR-02 | L1, L2, L5, Media3, L6, L8 | Latency and frame rate |
| NFR-05 | L8 Presentation | Contrast on WebView 44 |
| NFR-07 | L7 Connectors | 24 h cache, stale flag |
| CON-01 to CON-06 | Whole system / process | Checked by inspection and audit |

### 1.2 Out of scope

| Item (Won't / Could / limitation / third-party) | Requirement ID or component | Reason for exclusion |
| --- | --- | --- |
| Cloud vision, face-recognition login, background presence sensing, motorized retrieval, multi-camera meshing, in-mirror checkout | Requirements §7 Won't Have | Excluded by CON-01 and CON-03 |
| Accuracy of Open-Meteo forecasts and Google Calendar content | L7 external providers | Third-party; we test only how L7 behaves when they fail |
| Kinect depth accuracy as a sensor property | Kinect 360 | Hardware limit; we test measurement error only through the L2 pipeline |
| Testing with anyone outside the team | CON-06 | Needs UC IRB approval first; all trials use the four team members |
| Fall-semester execution of any case | All | The system is not yet built (implementation starts 2027-01-11); every case below is planned |

## 2. Verification and validation strategy

**Verification** (does the build match the spec) is run by the team against the Requirements and Technical Specification. Each requirement's method is the one stated in the Requirements Document (Test, Inspection, Demonstration). **Validation** (does it meet the user's need) is run with the four team members as users, plus the advisor at the Senior Design II demo, because CON-06 bars outside participants.

Hardware, sensor and ML cases state the variable, the metric, the tolerance and the number of trials in the case itself. Timing cases use at least 30 trials and report the 95th percentile, not the mean. Perception cases use a fixed set of recorded team-member sessions so results can be repeated.

| Layer | Approximate count | Coverage focus |
| --- | --- | --- |
| Unit | 14 | Wardrobe validation, PIN lockout counter, cache TTL, verdict rationale cap, consent token check |
| Integration | 17 | REST to SQLite, Redis request/reply between layers, `shm` ring buffer, L7 failure paths |
| System | 12 | Consent to capture to glass, latency and fps, USB pull, rollback |
| Acceptance | 5 | One walkthrough per user story US-01 to US-05 |

## 3. Success criteria

| Metric | Target threshold | How it is measured | Requirement ID |
| --- | --- | --- | --- |
| Recommendation time | ≤ 5.0 s, p95 over 30 runs | Request timestamp to payload timestamp in test harness | REQ-01, NFR-02 |
| Complete outfit | top, bottom and shoes present in every successful run | Payload check | REQ-01 |
| Invented garments | 0 in any run | Compare output IDs to inventory IDs | REQ-02 |
| Stale-weather behaviour | label shown and occasion-only rules used when data > 60 min old or unavailable | Network-isolation run | REQ-03 |
| Garment API success | 201 for valid upload; 400 for invalid category or warmth outside 1–3 | API integration suite | REQ-04, REQ-05 |
| Rollback time | ≤ 10.0 s | `scmctl` timer during fault injection | REQ-06 |
| Camera default | powered down and banner "Camera Off" until consent | Bus inspection and banner capture | REQ-07 |
| Revocation time | ≤ 500 ms to stream stop, handle close and buffers zeroed | Event log timestamps | REQ-08 |
| Isolation | 0 cross-profile rows returned | Query audit across two profiles | REQ-09 |
| Verdict rationale | ≤ 3 statements | Harness count | REQ-10 |
| Motion-to-glass | ≤ 250 ms at ≥ 28 fps | High-speed camera, timestamp delta | NFR-01 |
| Raw frames on disk or network | 0 | Filesystem diff and packet capture | NFR-03 |
| PIN lockout | 120 s after 5 consecutive failures | Brute-force script | NFR-04 |
| Contrast | ≥ 4.5:1 on `#000000` | Colorimeter and DOM style check | NFR-05 |
| USB loss detection | ≤ 2.0 s; retry every 5.0 s | Physical unplug | NFR-06 |
| Cache | 24 h TTL; `stale = true` on 429 or 5xx | Mock gateway | NFR-07 |

## 4. Test cases

Every Must requirement has three cases; each group includes at least one edge or failure case. Status is **Not Run** for all cases (see §1.2).

### 4.1 Recommendation (REQ-01, REQ-02, REQ-03, NFR-02, NFR-07)

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-01 | REQ-01 normal recommendation | Seed a 12-item closet and one calendar event with weather available; request an outfit 30 times | Each reply has top, bottom and shoes matching event category and weather; p95 ≤ 5.0 s | Not Run |
| TC-01a | REQ-01 event category drives choice | Run with a "formal" event, then a "gym" event, same closet | Selected items differ and match each category's formality | Not Run |
| TC-01b | REQ-01 edge: no events today | Clear the calendar; request an outfit | Outfit returned using weather only; no error | Not Run |
| TC-01c | REQ-01 failure: L6 to L5 fit check times out | Delay the `FitReport` reply past 1.5 s (I12) | Recommendation still shown without fit report, within 5.0 s | Not Run |
| TC-02 | REQ-02 missing category named | Remove all shoes from the closet; request an outfit | Reply names "shoes" as missing; no outfit with an invented shoe | Not Run |
| TC-02a | REQ-02 edge: only unavailable items | Mark every top `available = false` | Reply names "top" as missing | Not Run |
| TC-02b | REQ-02 property: no invented IDs | Run 100 random closets; check every returned ID | Every returned garment ID exists in that closet | Not Run |
| TC-03 | REQ-03 weather down | Block the network to L7; request an outfit | Output labelled "Weather unavailable"; occasion-only rules used | Not Run |
| TC-03a | REQ-03 edge: weather exactly 60 min old vs 61 min | Set cache age to 60:00 then 61:00 | 61 min shows the label; 60 min does not | Not Run |
| TC-13 | NFR-02 decision card timing | 30 intents under normal LAN load; log server send to WebView receive | p95 ≤ 5.0 s | Not Run |
| TC-18 | NFR-07 cache and stale flag | Fill cache, then return HTTP 429 and 500 from a mock gateway | Queries answered from cache with `stale = true`; entry expires at 24 h | Not Run |
| TC-18a | NFR-07 edge: expired and gateway down | Age entry past 24 h with gateway down | No stale data older than 24 h is served; user sees weather-unavailable path | Not Run |

### 4.2 Wardrobe API (REQ-04, REQ-05)

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-04 | REQ-04 valid upload | `POST /api/v1/garments` with JPEG ≤ 8 MB, category, warmth 2, water_resistant true, valid token | `201` with `garment_id`; row in SQLite | Not Run |
| TC-04a | REQ-04 failure: invalid input | Send warmth 4, then an unknown category | `400` both times; nothing stored | Not Run |
| TC-04b | REQ-04 failure: no auth, duplicate | Send without token; then re-send an identical image | `401`; then `409` | Not Run |
| TC-05 | REQ-05 update and delete | `PATCH` availability to false, then `DELETE` | `200` then `204`; image file and row both gone | Not Run |
| TC-05a | REQ-05 edge: unknown ID | `PATCH` and `DELETE` a random UUID | `404` for both | Not Run |

### 4.3 Operations and recovery (REQ-06, NFR-06)

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-06 | REQ-06 inspect and roll back | Kill L6 and deploy a bad config; run `scmctl status`, then `scmctl rollback` | Status names the failed service; rollback restores last known-good in ≤ 10.0 s | Not Run |
| TC-06a | REQ-06 edge: no prior good config | Run rollback on a fresh install | Clear refusal message; system unchanged | Not Run |
| TC-06b | REQ-06 failure: repeated crash | Crash a layer 3 times | Watchdog restarts per I21 and `scmctl status` shows degraded then ok | Not Run |
| TC-17 | NFR-06 USB loss | Unplug Kinect during capture; log timestamps; leave unplugged 20 s; replug | Down state ≤ 2.0 s; ops alert; re-enumeration attempted every 5.0 s; capture resumes after replug | Not Run |
| TC-17a | NFR-06 edge: replug during a retry | Replug 1 s after an attempt | Next attempt succeeds; no duplicate device handles | Not Run |
| TC-17b | NFR-06 failure: stall without unplug | Stall the stream via test shim | Detected as disconnect within 2.0 s (I1) | Not Run |

### 4.4 Camera consent and privacy (REQ-07, REQ-08, NFR-03)

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-07 | REQ-07 default off | Boot the system; inspect USB bus and screen | Kinect not initialised; "Camera Off" banner visible | Not Run |
| TC-07a | REQ-07 consent enables capture | Tap consent on glass | `capture.enable` accepted; device opens; banner changes | Not Run |
| TC-07b | REQ-07 failure: no consent token | Send `capture.enable` with an invalid `consent_id` (I27) | `NO_CONSENT`; device stays closed | Not Run |
| TC-08 | REQ-08 revocation | Grant consent, stream, then revoke; read event log | Stream stops, handle closes, buffers zeroed ≤ 500 ms | Not Run |
| TC-08a | REQ-08 prompt timeout | Show prompt and wait 15 s | Treated as revoked; camera stays off | Not Run |
| TC-08b | REQ-08 edge: revoke during a frame write | Revoke mid-frame | Consumer discards the frame (I7 generation counter); zeroed ≤ 500 ms | Not Run |
| TC-14 | NFR-03 memory-only frames | Run a 10-minute session with filesystem watch and packet capture | 0 image files written; 0 outbound frame traffic | Not Run |
| TC-14a | NFR-03 edge: crash during session | Kill L2 mid-session | No frame left on disk after restart | Not Run |
| TC-14b | NFR-03 failure: shm unavailable | Remove shared-memory access | Capture refuses to start rather than spilling to disk | Not Run |
| TC-21 | CON-03 audit | Inspect outbound connections during full run | Only weather and calendar hosts contacted; no image payloads | Not Run |

### 4.5 Profiles and PIN (REQ-09, NFR-04)

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-09 | REQ-09 isolation | Create profiles A and B with different closets; unlock A; query wardrobe and history | Only A's rows returned | Not Run |
| TC-09a | REQ-09 keypad shuffled | Open keypad 20 times | Digit layout differs across opens | Not Run |
| TC-09b | REQ-09 edge: session expiry | Wait past `expires_at` | Queries rejected until unlock | Not Run |
| TC-15 | NFR-04 lockout | Enter 5 wrong PINs; then try correct PIN at 60 s and 121 s | Locked for 120 s; all wardrobe queries rejected; correct PIN accepted after 120 s | Not Run |
| TC-15a | NFR-04 edge: 4 wrong then correct | Enter 4 wrong, then correct | Unlock succeeds; counter resets | Not Run |

### 4.6 Buy / skip and try-on (REQ-10, REQ-11)

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-10 | REQ-10 verdict | Evaluate one listing that fills a gap and one that duplicates an owned item | "Buy" then "Skip", each with ≤ 3 rationale statements | Not Run |
| TC-10a | REQ-10 edge: no wardrobe gaps | Closet complete; evaluate a listing | Verdict returned with ≤ 3 statements | Not Run |
| TC-11 | REQ-11 try-on overlay (demonstration) | Consent on; team member stands in view with one garment selected | Garment follows pose on the reflection | Not Run |
| TC-11a | REQ-11 edge: person lost > 0.5 s | Step out of view | Garment hidden (I10); returns when person returns | Not Run |

### 4.7 Performance, display and constraints (NFR-01, NFR-05, CON-01 to CON-06)

| ID | Description | Steps | Expected Result | Status |
| --- | --- | --- | --- | --- |
| TC-12 | NFR-01 motion-to-glass | High-speed camera on mirror; 30 runs of a hand wave | p95 ≤ 250 ms; sustained ≥ 28 fps | Not Run |
| TC-12a | NFR-01 failure: encoder overloaded | Add CPU load | Resolution falls back to 480p (I4) and latency stays ≤ 250 ms, or the miss is logged | Not Run |
| TC-12b | NFR-01 edge: cold start | Measure first 5 s after consent | Report separately; steady state meets target | Not Run |
| TC-16 | NFR-05 contrast | Colorimeter on every text style; DOM style scan on WebView 44 | Every ratio ≥ 4.5:1 against `#000000` | Not Run |
| TC-16a | NFR-05 edge: ES5 build | Load the Babel ES5 build on Chromium 44 | No script errors; text renders | Not Run |
| TC-16b | NFR-05 failure: dim state | Check text at lowest brightness setting (I18) | Ratio still ≥ 4.5:1 | Not Run |
| TC-19 | CON-01 budget | Sum receipts against $200 cap at each milestone | Total ≤ $200 | Not Run |
| TC-20 | CON-02 spare parts | Restore from recovery disk image on a clean disk | System boots and passes `scmctl status` | Not Run |
| TC-22 | CON-04 closed ports | Port scan the Brain PC from another LAN host | Only the HTTPS API port is open; no public exposure | Not Run |
| TC-23 | CON-05 open shell | Inspect the mirror for modified Lululemon binaries | None modified; display used only through WebView and Media3 | Not Run |
| TC-24 | CON-06 human subjects | Review participant list before each session | Only the four team members listed | Not Run |

## 5. Test environment

| Environment | Hardware and devices | OS / browser / software versions | Test data | Network and configuration |
| --- | --- | --- | --- | --- |
| Development | Ubuntu PC, Kinect 360, phone | Ubuntu 22.04, Python 3.10, Redis 7.0, SQLite 3.37 | Seeded closets, recorded team sessions, mock weather and calendar | Local only, no mirror attached |
| Staging | Brain PC plus Gen 1 Mirror, Kinect mounted | Android 6 shell, Chromium 44 WebView, Media3 | Team-member profiles with test PINs | Home Wi-Fi LAN, TLS with bearer tokens |
| Pilot | Complete assembled mirror | Same as Staging, release build | Team members only (CON-06) | Same as Staging, closed external ports |

## 6. Pass and fail criteria

A case **passes** when every expected result in its row is observed and the measured value meets its threshold in §3. A case **fails** if any expected result is missing, a threshold is missed, or a Must requirement shows an unexpected error. Timing and fps cases pass on p95 over at least 30 trials, not on a best run.

The plan passes when every case for a Must requirement passes and no failure for a Should is open without a logged decision. A privacy failure (REQ-07, REQ-08, NFR-03, CON-03) blocks release regardless of other results.

## 7. Schedule

| Milestone (Week 8 plan) | Test activity | Owner | Evidence |
| --- | --- | --- | --- |
| Implementation start, 2027-01-11 | Unit tests written alongside each subsystem | Subsystem lead per README §8 | Test files in repo |
| Mid-semester integration | Integration cases; TC-04, TC-05, TC-01–03, TC-18 | Jace Schubert (L4, L7) | Test run logs |
| Capture and perception working | TC-07, TC-08, TC-14, TC-17 | Rehman Khalid (L1) | Event logs, packet capture |
| Try-on and UI working | TC-11, TC-12, TC-16 | Clare Hooper (L5, L8), Arya Garg (L2) | High-speed camera clips, colorimeter readings |
| Before Expo, April 2027 | Full system run, all acceptance walkthroughs | Whole team | Filled Status column in this file |

## 8. Definition of done

### 8.1 Feature level

- [ ] Every case for the feature's requirement is run and passes
- [ ] Another team member has reviewed the pull request
- [ ] The spec, matrix and this plan still agree on IDs
- [ ] No open defect against the feature's requirement
- [ ] The subsystem lead signs off in the pull request

### 8.2 Project level

- [ ] All Must cases pass on the Pilot environment
- [ ] No Should case failure is left without a logged decision
- [ ] The traceability matrix has no orphan requirement and no orphan case
- [ ] Privacy cases TC-07, TC-08, TC-14 and TC-21 are re-run on the release build
- [ ] The report's "Not Run" statuses are replaced with results
