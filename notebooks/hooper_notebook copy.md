# Design Notebook: Clare Hooper

**Project:** Smart Closet Mirror
**Team:** Bull Riders (Rehman Khalid, Jace Schubert, Clare Hooper, Arya Garg)
**Faculty advisor:** Dr. Hrishikesh Bhide
**Course:** Senior Design CS 5001, University of Cincinnati, Fall 2026
**My areas:** L6 Decision (owner), L8 Presentation (lead), Notifications glue (owner); risk R01 (WebView 44); brain PC host; presentation timekeeper



| Week | Dates (2026) | Main deliverable | Hours |
| --- | --- | --- | --- |
| 1 | Aug 31 – Sep 6 | Professional biography | 3 |
| 2 | Sep 7 – Sep 13 | Team formation, project description | 4 |
| 3 | Sep 14 – Sep 20 | Constraints essay, project pivot | 4 |
| 4 | Sep 21 – Sep 27 | User stories and use cases | 4 |
| 5 | Sep 28 – Oct 4 | D0 high-level design | 5 |
| 6 | Oct 5 – Oct 11 | D1 detailed design | 5 |
| 7 | Oct 12 – Oct 18 | D2 detailed design, peer review | 6 |
| 8 | Oct 19 – Oct 25 | Project plan, ethics statement | 4 |
| 9 | Oct 26 – Nov 1 | Requirements and technical specification | 4 |
| 10 | Nov 2 – Nov 8 | Test plan | 3 |
| 11 | Nov 9 – Nov 15 | Design files committed, presentation draft | 6 |
| 12 | Nov 16 – Nov 22 | Advisor review, rehearsals, final deck | 7 |
| 13 | Nov 23 – Nov 29 | Peer reviews, Thanksgiving week | 2 |
| 14 | Nov 30 – Dec 6 | Final design report, notebook, assessment | 5 |
| | | **Total** | **62** |

---

## Week 1 (Aug 31 – Sep 6): Professional biography 

- **Worked on:** Wrote my professional biography (Assignment 1) covering my Lubrizol co-ops (SAP S/4HANA transformation, Business Process Excellence, SAP/ERP analyst) and my skills in Python, C++, JavaScript/TypeScript, React, SQL and Power BI. Committed as `Clare_Hooper_Bio.md` on Sep 9.
- **Decisions:** I listed a fin-tech project on the demystification of personal finances as the project I was looking for, because that matched my analytics and dashboard work.
- **Hours:** 3
- **Blocking:** Nothing; teams were not formed yet.

## Week 2 (Sep 7 – Sep 13): Team formation and project description 

- **Worked on:** Formed the Bull Riders team with Rehman Khalid and Jace Schubert. Created `Project-Description.md` and edited it four times on Sep 9 together with Rehman.
- **Decisions:** The first topic was infrastructure for optimizing trading algorithms for trading firms.
- **Hours:** 4
- **Blocking:** The topic was broad, and none of us had access to trading data or a firm to work with, so the scope was hard to pin down.

## Week 3 (Sep 14 – Sep 20): Constraints essay and project pivot

- **Worked on:** Helped write the constraints essay (economic, security, legal). Took part in the discussions that moved the project from trading infrastructure to a smart mirror personal stylist built on a secondhand Gen 1 Mirror.
- **Decisions:**
  - Pivoted to the mirror project, which gave us real hardware, a clear user and a demo we could show at the Expo.
  - Hardware budget capped at $200 of personal funds; reuse one secondhand Mirror instead of building one.
  - Privacy over cost: process images in the home and send no photos to the cloud.
  - Replace the Mirror's main board rather than circumvent its firmware, to stay clear of DMCA §1201.
  - Test only on team members until IRB approval.
- **Hours:** 4
- **Blocking:** We owned only one Mirror, so any irreversible hardware change needed a recovery image first. `Project-Description.md` still describes the old topic and needs updating.

## Week 4 (Sep 21 – Sep 27): User stories and use cases 

- **Worked on:** Reviewed the stakeholder map, user stories US-01 to US-05, and use cases. Focused on US-01 (weather- and occasion-aware outfit recommendation) and UC-01, which later became my L6 algorithm A4.
- **Decisions:** UC-01 needs at least three available items including a top and a bottom, and weather no older than 60 minutes. I kept these as testable preconditions because they became the "No complete outfit available" and "Weather unavailable" paths in A4.
- **Hours:** 4
- **Blocking:** Stakeholder interviews were planned but not completed, so the stories are provisional.

## Week 5 (Sep 28 – Oct 4): D0 high-level design *

- **Worked on:** Drafted the D0 block diagram and data-flow diagram, splitting the system into eight layers (L1 Capture through L8 Presentation) with interfaces I1 to I17. Built the diagrams in draw.io and exported them to SVG.
- **Decisions:**
  - One Ubuntu "brain" PC in the home does all processing; the Mirror is only a thin display.
  - Only L7 Connectors may reach the internet, through an allowlist.
- **Hours:** 5
- **Blocking:** We did not yet know which machine would be the brain PC or whether it had an NVIDIA GPU (open item G5).

## Week 6 (Oct 5 – Oct 11): D1 detailed design 

- **Worked on:** D1 data model (Garment, Outfit, OutfitItem, WearEvent and related tables) and the D1 report with the core algorithms A1 (fit evaluation) and A2 (live garment warp).
- **Decisions:** Closed G5: the brain PC is my Ubuntu desktop with an NVIDIA GPU, so A2 and NVENC encoding run on it. A libx264 software fallback at 20 fps stays in the design in case the NVIDIA driver fails.
- **Hours:** 5
- **Blocking:** Relying on my personal desktop means the system depends on one machine; we have no spare.

## Week 7 (Oct 12 – Oct 18): D2 detailed design and peer review 

- **Worked on:** Wrote the L6 Decision, L8 Presentation and Notifications sections of D2: algorithms A4 (outfit recommendation) and A5 (buy-or-skip), the consent flow on the glass, voice command matching, and the error-path figures D2-3 (buy or skip) and D2-6 (recommend an outfit). Received peer review from Austin Heiss and owned three of its action items.
- **Decisions:**
  - **Rule-based decisions, not machine learning,** for A4 and A5: we have no training data, every card must explain itself, and rules are fast at household scale (at most 10⁴ combinations, under 50 ms).
  - Each verdict shows at most 3 reasons.
  - **PR-01:** named myself L8 lead so one person is accountable for the screen every layer feeds.
  - **PR-02:** moved A7 (look from a photo) to stretch scope, to be built only if the core is done by Week 11.
  - **PR-04:** added a 3.5 s deadline on the weather call (I14d); after it, A4 continues as "Weather unavailable" so the outfit card still arrives within 5 s.
  - **PR-07:** kept in-app notifications only, because web push sends data off the home network.
- **Hours:** 6
- **Blocking:** A5 depends on the fit report from L5, which depends on the untested ±2 cm body-measurement accuracy (PR-06, owned by Arya).

## Week 8 (Oct 19 – Oct 25): Project plan and ethics statement 

- **Worked on:** Reviewed the Assignment 8 plan Jace assembled and confirmed my tasks: T16 (outfit scoring engine), T17 (buy-or-skip and gap analyzer), T18 (WebView UI deck and cards), T19 (notifications and presence), T20 (end-to-end validation of L6 and L8). Took ownership of risk R01 (Android 6 WebView 44 incompatibility). Signed the ethics and responsible-use statement (signed Nov 11).
- **Decisions:**
  - R01 mitigation: strict ES5 transpile with Babel, a limited CSS subset, and daily tests in a Chromium 44 sandbox before deploying to the glass.
  - Fallback: if WebView 44 work runs long, Jace takes about 10 hours of T18 card-template binding.
  - AI use: I declared using a generative AI assistant for draft notes and routine script help, checked against the team plan.
- **Hours:** 4
- **Blocking:** No access to the Mirror in the lab yet, so WebView 44 behaviour was unverified.

## Week 9 (Oct 26 – Nov 1): Requirements and technical specification 

- **Worked on:** Reviewed the requirements document and technical specification, especially the L6 and L8 sections and the traceability matrix. Owned open question Q-02.
- **Decisions:** Q-02 asks whether WebView 44 can hold a WebSocket open under the 2 Hz state broadcast without leaking memory. The plan is heartbeats with auto-reconnect, with an answer due Dec 11.
- **Hours:** 4
- **Blocking:** Q-02 cannot be closed without the physical Mirror.

## Week 10 (Nov 2 – Nov 8): Test plan 

- **Worked on:** Set up the test plan structure (scope, V&V strategy, success criteria, test cases, environment, pass/fail, schedule, definition of done) and linked it to the requirements and the traceability matrix.
- **Decisions:** Every test case uses the REQ, NFR and CON IDs from the requirements document so the traceability matrix has no orphans.
- **Hours:** 3
- **Blocking:** The test plan was committed as a skeleton (v0.1); the tables still need to be filled in and a test lead named.

## Week 11 (Nov 9 – Nov 15): Design files committed, presentation draft 

- **Worked on:** Committed all D0, D1 and D2 design files to the repository (27 files on Nov 10), then applied D2 corrections and updated the peer review notes (Nov 11). Built the first draft of the fall design presentation.
- **Decisions:** Kept every diagram's draw.io source next to its SVG and PDF so anyone on the team can edit it.
- **Hours:** 6
- **Blocking:** The design work reached the repository in one large batch weeks after it was done, so the commit history does not show how it developed.

## Week 12 (Nov 16 – Nov 22): Advisor review, rehearsals, final deck 

- **Worked on:**
  - Two timed full-team rehearsals (Nov 16 and Nov 17). I presented slides 1–4 (title, team, purpose and goal, abstract) and was timekeeper.
  - Advisor review with Dr. Bhide on Teams (Nov 18, 30 min); recorded the feedback in `Advisor_Feedback.md`.
  - Wrote the run sheet with speaking roles, hand-off lines and anticipated questions; I owned Q3 (why rule-based) and Q10 (how we used AI).
  - Committed the final presentation PDF, started the peer reviews file, and reorganized the repository into `Bios/`, `Other Docs/`, `Planning/` and `Presentation/`, updating the README document table.
- **Decisions:**
  - Accepted F2: verify the system on real hardware once we get lab access, before claiming end-of-semester targets.
  - Accepted F3: added "plan subject to change" to the Progress, Targets and Division of Work slides (AI-02, shared with Jace).
- **Hours:** 7
- **Blocking:** Lab access had still not been granted. Slide 3 was added after the timing table was drafted and had no planned time.

## Week 13 (Nov 23 – Nov 29): Peer reviews, Thanksgiving week 

- **Worked on:** Peer review of the Nibl team's recorded presentation, entered in the Senior Design team table, suggesting they name one or two features that set them apart from Beli.
- **Decisions:** None of note.
- **Hours:** 2
- **Blocking:** Thanksgiving break; two teammates' peer-review rows were still empty in the repository.

## Week 14 (Nov 30 – Dec 6): Final design report and individual deliverables 

- **Worked on:** Final design report (README sections, traceability matrix, links to every document), this design notebook, and my team and self assessment.
- **Decisions:** Rebuilt this notebook from the repository history rather than from memory alone, and labelled every entry as reconstructed.
- **Hours:** 5
- **Blocking:** The test plan tables and `Project-Description.md` still need updating before the report is complete; hardware verification (F2) is still open.

---

**Total hours (Weeks 1–14): 62**

## Summary

This semester I moved from a fin-tech project idea to co-designing the Smart Closet Mirror, a secondhand Gen 1 Mirror with a Kinect that runs everything on a home PC. My main design areas were the L6 Decision layer (outfit recommendation A4 and buy-or-skip A5), the L8 Presentation layer on the Mirror's Android 6 WebView 44, and the notifications service. I also drew and maintained the D0–D2 diagrams, hosted the brain PC, and coordinated the fall presentation as timekeeper and opening speaker. The decisions I'm most confident in are the explainable rule-based approach for L6 and the 3.5 s weather deadline that keeps the outfit card within its 5 s budget. The biggest open risks for next semester are the ones nobody can close without hardware: WebView 44 behaviour (R01, Q-02) and the body-measurement accuracy that my buy-or-skip verdict depends on. The main lesson about how I work is to keep a dated log and commit in small pieces as I go, instead of landing work in batches near deadlines.
