# Smart Closet Mirror — Final System Design Report

**Course:** Senior Design (CS 5001 / CS 5002), University of Cincinnati  
**Department:** College of Engineering and Applied Science  
**Academic Year:** 2026 – 2027  
**Git Release Tag:** `cs5001-final`  

---

## Table of Contents
1. [Team Names, Advisor, and Project Abstract](#1-team-names-advisor-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team Names, Advisor, and Project Abstract

### Team bullriders
* **Rehman Khalid** | Computer Science | khalidmr@mail.uc.edu
* **Jace Schubert** | Computer Science | schubejb@mail.uc.edu
* **Clare Hooper** | Computer Science | hoopercm@mail.uc.edu
* **Arya Garg** | Computer Science | garga3@mail.uc.edu

### Faculty Advisor
* **Dr. Hrishikesh Bhide** | Department of Computer Science, University of Cincinnati

### Project Abstract
The Smart Closet Mirror turns a secondhand Gen 1 Mirror into an interactive personal stylist. Using a Kinect 360 and local Ubuntu PC, it measures body dimensions, overlays owned and catalog garments onto an avatar, and generates weather- and event-aware outfit suggestions. All processing runs on-device to ensure privacy in personal living spaces, leaving zero raw imagery on disk or in the cloud.

*(Exact length: 398 ASCII characters; strictly within the course limit of &le; 400 ASCII characters).*

---

## 2. Project Description

The **Smart Closet Mirror** is an intelligent, privacy-preserving interactive wardrobe assistant and digital stylist built upon a repurposed secondhand Gen 1 Mirror. Modern consumers face daily decision fatigue when selecting outfits and experience high return rates when purchasing apparel online due to inaccurate fit predictions. While commercial smart mirrors and virtual try-on platforms exist, virtually all commercial solutions rely heavily on proprietary cloud infrastructure—introducing significant subscription fees and serious privacy vulnerabilities when cameras are installed in intimate living spaces like bedrooms and dressing rooms.

Our system solves both challenges by converting a secondhand fitness mirror into an autonomous, closed-loop personal styling kiosk powered entirely by a local home Ubuntu computer. Equipped with an Xbox 360 Kinect sensor, the mirror scans the user to capture accurate anthropometric measurements, visualizes both owned wardrobe items and online catalog garments directly on the user's digital avatar, and delivers context-aware outfit recommendations driven by real-time local weather forecasts and scheduled calendar events. By confining all sensor acquisition, computer vision inference, and image rendering to the local home network, the Smart Closet Mirror provides high-end styling intelligence without compromising personal privacy.

* **Primary Specification:** [`Project-Description.md`](Project-Description.md)
* **Team Governance & Standards:** [`Team_Contract.docx`](Team_Contract.docx)

---

## 3. User Stories and Design Diagrams

Section 3 consolidates our stakeholder requirements, architectural diagrams (D0, D1, D2), conventions, component definitions, and formal traceability.

### 3.1 Primary User Stories
* **US-01 (Weather- & Occasion-Aware Recommendations):** *As a person getting dressed for a scheduled activity, I want to receive outfit suggestions using clothing I own, the occasion, and current weather conditions, so that I can choose an appropriate outfit without searching through my entire wardrobe.*
* **US-02 (Wardrobe Inventory Management):** *As a wardrobe owner, I want to add, correct, and remove clothing items in my personal inventory, so that recommendations reflect the clothes I actually have available.*
* **US-03 (Prototype Fault Recovery):** *As a team member responsible for maintaining the mirror, I want to identify a failed recommendation service and restore the last working configuration, so that the mirror can be returned to a demonstrable state after a malfunction.*
* **US-04 (Camera Consent & Privacy Gate):** *As a person who may be in front of the mirror, I want to know whether the camera is active and be able to decline image capture, so that my image is not collected without my permission.*
* **US-05 (Multi-User Profile Separation):** *As a person sharing a mirror with someone else, I want to access only my own wardrobe and preferences, so that recommendations do not reveal or mix another person's clothing information.*

* **Complete Use Cases & Acceptance Criteria:** [`Other Docs/User_Stories.md`](Other%20Docs/User_Stories.md)

---

### 3.2 Architecture Diagrams & Visual Conventions
Our architectural design follows standard C4 and UML conventions:
* **Solid Rectangles:** Software daemons and physical processing units.
* **Cylinders:** Persistent databases and local data stores (SQLite / Redis).
* **Solid Directed Arrows:** Synchronous REST/POSIX calls and direct data pipelines.
* **Dashed Directed Arrows:** Asynchronous event messages, pub/sub notifications, and telemetry.
* **Green / Red Status Boxes:** Hardware states (Camera Consent Enabled vs. Terminated).

* **D0 High-Level Architecture:** [`Design_Diagrams/D0_High_Level_Design.pdf`](Design_Diagrams/D0_High_Level_Design.pdf) ([Block Diagram SVG](Design_Diagrams/D0_block_diagram.svg))
* **D1 Detailed Design (Part 1):** [`Design_Diagrams/D1_Detailed_Design.pdf`](Design_Diagrams/D1_Detailed_Design.pdf) ([Data Model SVG](Design_Diagrams/D1_data_model.svg))
* **D2 Detailed Design (Part 2):** [`Design_Diagrams/D2_Detailed_Design.pdf`](Design_Diagrams/D2_Detailed_Design.pdf) ([Session State Machine SVG](Design_Diagrams/D2_fig1_mirror_session.svg), [Consent Banner SVG](Design_Diagrams/D2_fig5_camera_consent.svg))
* **Peer Review Action Items:** [`Design_Diagrams/Peer_Review_Notes.md`](Design_Diagrams/Peer_Review_Notes.md)

---

### 3.3 Component Purpose Summary
1. **L1 Capture (`libfreenect` / C++20):** Acquires raw RGB-D streams from the Kinect 360 sensor, manages hardware power state, and copies synchronized frames into a volatile POSIX shared-memory ring buffer.
2. **L2 Perception (OpenCV / Python):** Processes depth and color frames to detect user skeleton joints, extract body measurements (chest, waist, inseam), and isolate foreground silhouettes.
3. **L3 Body Representation:** Converts extracted anthropometric measurements into a normalized 2D/3D parametric rigged avatar representation.
4. **L4 Wardrobe Service (FastAPI / SQLite):** Ingests, categorizes, and persists user clothing items and wear history via mobile REST APIs.
5. **L5 Try-on Renderer:** Warps clothing textures onto the user's avatar in real time and streams composite H.264 video to the mirror display.
6. **L6 Decision & Styling Engine:** Evaluates wardrobe combinations against weather conditions and event formality to produce ranked outfit recommendations and buy/skip verdicts.
7. **L7 External Connectors:** Fetches and caches external weather forecasts (Open-Meteo) and Google Calendar events with a strict 3.5s circuit-breaker fallback.
8. **L8 Presentation (Android 6 WebView & Media3):** Renders high-contrast user interface cards, PIN authorization keypads, and video streams on the physical glass.

* **Full Requirements Specification:** [`Requirements_Document.md`](Requirements_Document.md) ([PDF](Requirements_Document.pdf))
* **Full Technical Specification:** [`Technical_Specification.md`](Technical_Specification.md) ([PDF](Technical_Specification.pdf))
* **Verification & Test Plan:** [`Test_Plan.md`](Test_Plan.md)

---

### 3.4 Requirements Traceability Matrix
Every functional requirement (REQ), non-functional requirement (NFR), and constraint (CON) is strictly mapped to an architectural design component and verified by at least one planned test case, with zero orphan elements:

| Req ID | Requirement / Constraint Statement | Design Component | Status | Test Case |
| :--- | :--- | :--- | :---: | :---: |
| **REQ-01** | Outfit recommendation generated in &le; 5.0 s matching weather/events | L6 Decision, L7 Connectors (I13, I14, A4) | Designed | `TC-01` |
| **REQ-02** | Display missing category notification for incomplete wardrobe | L6 Decision (Fig D2-6, UserAction) | Designed | `TC-02` |
| **REQ-03** | Fall back to occasion-only when weather is stale (&gt; 60 min) or down | L7 Connectors, L6 Decision (I14d, A4) | Designed | `TC-03` |
| **REQ-04** | Ingest garment photo and metadata via phone HTTPS REST API | L4 Wardrobe (`POST /api/v1/garments`, I2) | Designed | `TC-04` |
| **REQ-05** | Update inventory status and delete garments via phone API | L4 Wardrobe (`PATCH / DELETE`, D1 Fig 1) | Designed | `TC-05` |
| **REQ-06** | Inspect status and rollback config via CLI (`scmctl`) in &le; 10 s | Planes: Ops, Health, Watchdog (`scmctl`, I21) | Designed | `TC-06` |
| **REQ-07** | Camera powered down by default; visual consent banner displayed | L1 Capture, L8 Presentation (I27, Fig D2-5) | Designed | `TC-07` |
| **REQ-08** | Optical capture terminated and buffers zeroed &le; 500 ms on revocation | L1 Capture, L8 Presentation (I27, `shm`) | Designed | `TC-08` |
| **REQ-09** | Wardrobe profile isolation with randomized glass PIN unlock keypad | Glue: Auth, L8 Presentation (I28, Fig D2-4) | Designed | `TC-09` |
| **REQ-10** | Calculate and render buy/skip verdict cards with &le; 3 rationale items | L6 Decision (I12, A5, Fig D2-3) | Designed | `TC-10` |
| **REQ-11** | Real-time live 2-D pose-driven garment try-on video overlay | L5 Try-on, L2 Perception (A2, I4, I10) | Planned | `TC-11` |
| **NFR-01** | Motion-to-glass latency &le; 250 ms at &ge; 28 fps | L1, L2, L5, Media3 (Flow A, I1, I4, I7) | Designed | `TC-12` |
| **NFR-02** | Decision cards delivered to WebView &le; 5.0 s under normal load | L6 Decision, L8 Presentation (Flow B, I6) | Designed | `TC-13` |
| **NFR-03** | Optical frames processed in volatile `shm`; zero disk/cloud image writes | L1 Capture, L2 Perception (I7, POSIX `shm`) | Designed | `TC-14` |
| **NFR-04** | Enforce 120 s lockout after 5 consecutive failed PIN attempts | Glue: Auth, L8 Presentation (I28, ProfileLock) | Designed | `TC-15` |
| **NFR-05** | UI text contrast &ge; 4.5:1 against black background on WebView 44 | L8 Presentation (CSS2/3 flexbox, Babel ES5) | Designed | `TC-16` |
| **NFR-06** | Detect USB disconnect in &le; 2 s; auto-re-enumeration every 5 s | L1 Capture, Ops Watchdog (I1, I21, `libusb`) | Designed | `TC-17` |
| **NFR-07** | Cache external API bundles (24h TTL) and answer queries with stale flag | L7 Connectors (I3, I14, CacheEntry) | Designed | `TC-18` |
| **CON-01** | Hardware budget capped at $200; reuse secondhand Mirror & student PC | System Deployment Model (PC Host + Mirror Thin) | Designed | `TC-19` |
| **CON-02** | Off-the-shelf replacement parts; recovery disk images maintained | L1 Capture, Physical Kinect 360 Mounting | Designed | `TC-20` |
| **CON-03** | Bedroom camera privacy; zero raw imagery leaves local LAN | L1, L2, Network Topology (Local LAN Only) | Designed | `TC-21` |
| **CON-04** | Android 6 unpatchable firmware; closed external listening ports | Glue: Auth, Brain PC Firewall Rules (`iptables`) | Designed | `TC-22` |
| **CON-05** | DMCA &sect;1201 compliance; display interface uses open web shell only | L8 Presentation, Mirror WebView 44 / Media3 | Designed | `TC-23` |
| **CON-06** | Human subjects compliance; testing restricted to team members | Project Execution Plan (Internal Test Protocol) | Designed | `TC-24` |

---

## 4. Project Tasks and Timeline

The implementation horizon spans January 11, 2027 through April 01, 2027, culminating in the Senior Design Expo in mid-April 2027.

* **Work Breakdown Structure:** [`Planning/Work_Breakdown_Structure.md`](Planning/Work_Breakdown_Structure.md)
* **Master Task List (T01–T20):** [`Other Docs/Tasklist.md`](Other%20Docs/Tasklist.md)
* **Milestones Schedule (M01–M16):** [`Planning/Milestones.md`](Planning/Milestones.md)
* **Gantt Chart & Timeline:** [`Planning/Timeline.md`](Planning/Timeline.md) ([CSV](Planning/Timeline.csv))
* **Workload Effort Matrix (PERT):** [`Planning/Effort_Matrix.md`](Planning/Effort_Matrix.md) ([CSV](Planning/Effort_Matrix.csv))
* **Project Risk Register:** [`Planning/Risk_Register.md`](Planning/Risk_Register.md) ([CSV](Planning/Risk_Register.csv))
* **Consolidated Planning Report (Assignment 8):** [`Planning/Assignment8_Task_List_Milestones_Timeline_Effort_Matrix.pdf`](Planning/Assignment8_Task_List_Milestones_Timeline_Effort_Matrix.pdf)

---

### 4.1 Readiness for Senior Design II

**Least certain design element: the motion-to-glass latency budget (NFR-01, 250 ms at 28 fps), and with it the live try-on path (REQ-11).** Nothing in the pipeline has been measured on the mirror hardware. The budget depends on the Kinect to shared memory to pose to video encode to Media3 chain on an Android 6 display, and we have had no lab access to test it. Parallax is a related risk: a garment drawn on the glass only lines up from one eye position, which is why the design uses an avatar and keeps live overlay as a Could-have.

**Plan to resolve it:**
1. In the first week of lab access (implementation horizon starts 2027-01-11), run TC-12 and TC-12b on the Staging environment with a stub renderer, before building the full try-on stream.
2. Check the result at M13 (2027-03-05, try-on stream alpha). The hard gate is M14 (2027-03-26, latency gate).
3. If p95 is over 250 ms, apply the fallbacks already in the specification in this order: drop to 480p (interface I4), then drop REQ-11. NFR-01 is a Must and REQ-11 is a Could, so we give up the Could rather than miss the Must.

Evidence that the geometry itself works: a head-only Kinect try-on prototype (13 commits dated 2026-11-18) anchored a garment to the user's eyes using the depth data.

---

## 5. ABET Concerns Essay

Our design explicitly evaluates economic feasibility, manufacturability, cybersecurity, regulatory compliance, and ethical data governance:
* **Economic Constraints:** Capping out-of-pocket development to $200 by repurposing a secondhand $995 Mirror and leveraging student computing hardware.
* **Security & Privacy:** Enforcing zero cloud image transmission; isolating all video streams within volatile shared memory buffers that zero out within 500 ms of consent revocation.
* **Legal & Regulatory Compliance:** Complying with Section 1201 of the Digital Millennium Copyright Act (DMCA) by bypassing proprietary Android firmware circumvention in favor of open web shells, and establishing UC IRB protocols prior to public testing.

* **Full Constraints Essay:** [`Constraints_Essay.md`](Constraints_Essay.md)
* **Ethics and Responsible-Use Statement:** [`Other Docs/Ethics and Responsible-Use Statement`](Other%20Docs/Ethics%20and%20Responsible-Use%20Statement)

---

## 6. PPT Slideshow

Our formal Fall Senior Design presentation was delivered and evaluated by our faculty advisor:
* **Final Presentation Slide Deck (PDF):** [`Presentation/Bullriders_presentation_final.pdf`](Presentation/Bullriders_presentation_final.pdf)
* **Presentation Source Slides (PPTX):** [`Presentation/Senior design presentation.pptx`](Presentation/Senior%20design%20presentation.pptx)
* **Presentation Script & Run Sheet:** [`Presentation/Run_Sheet.md`](Presentation/Run_Sheet.md)
* **Faculty Advisor Feedback Record:** [`Presentation/Advisor_Feedback.md`](Presentation/Advisor_Feedback.md)
* **Peer Reviews of Other Senior Design Teams:** [`Presentation/Peer_Reviews.md`](Presentation/Peer_Reviews.md)

---

## 7. Self-Assessment Essays

Each member wrote an individual Team and Self Assessment (Part A peer ratings, Part B how we divided work and made decisions, Part C personal growth). These are uploaded to Canvas as PDFs and are deliberately not committed here, because they contain peer ratings. The design notebooks are linked in [10.4](#104-evidence-of-course-effort--45-hours-per-member).

---

## 8. Professional Biographies

Comprehensive professional biographies highlighting education, previous co-op and internship experience, technical skillsets, and capstone project responsibilities:
* [**Jace Schubert**](Bios/Jace_Schubert_Bio.md) — *Subsystem Lead: L4 Wardrobe, L7 Connectors, Session Authentication / Glue*
* [**Rehman Khalid**](Bios/Rehman_Khalid_bio.md) — *Subsystem Lead: L1 Capture Daemon, Infrastructure & Message Bus*
* [**Arya Garg**](Bios/Arya_Garg_Bio.md) — *Subsystem Lead: L2 Perception & Anthropometric Body Sizing*
* [**Clare Hooper**](Bios/Clare_Hooper_Bio.md) — *Subsystem Lead: L3/L5 Try-on Rendering & L8 Presentation UI*

---

## 9. Budget

### 9.1 Expenses to Date
* **Total Direct Course Expenses (Fall 2026):** **$0.00**
* *Statement:* All design, modeling, algorithm specification, and testing during the fall semester utilized pre-existing computing hardware and open-source software libraries. Zero out-of-pocket project funds were spent.

### 9.2 Donated and Repurposed Hardware
| Item Description | Source | Original Retail Value | Estimated Current Market Value | Purpose in Project |
| :--- | :--- | :---: | :---: | :--- |
| **Gen 1 Lululemon Mirror** | Donated (Household) | $995.00 | $175.00 | Chassis, two-way mirror glass, vertical 1080p display, and basic Android shell. |
| **Microsoft Xbox 360 Kinect** | Donated / Repurposed | $149.00 | $25.00 | RGB-D optical sensor providing depth point clouds and skeleton tracking. |
| **Ubuntu Host Workstation** | Team Member Hardware | $650.00 | $400.00 | Dedicated brain PC hosting L1–L7 daemons, SQLite, Redis, and local inference. |
| **Total Hardware Contribution** | — | **$1,794.00** | **$600.00** | Complete physical system platform at zero upfront cost. |

* **Allocated Spring Implementation Budget:** **$200.00** (Personal funds reserved for replacement USB cables, power adapters, and custom chassis mounting brackets).

---

## 10. Appendix

### 10.1 Key External References & Frameworks
* **OpenKinect / `libfreenect`:** Open-source driver and userspace API for Xbox Kinect sensor hardware.
* **OpenCV (Open Source Computer Vision Library):** Real-time computer vision algorithms for silhouette extraction and affine garment warping.
* **Android Media3 / ExoPlayer:** Lightweight high-performance media framework for low-latency H.264 video playback on Android 6.
* **FastAPI & SQLite3:** Asynchronous web framework and embedded relational database for local REST wardrobe management.
* **Open-Meteo Weather API:** Open-access, non-commercial meteorological API providing hourly localized weather forecasts.

### 10.2 Repository Directory Structure
* `/Bios/`: Individual team member professional resumes and biographies.
* `/Design_Diagrams/`: D0, D1, D2 engineering diagrams, SVGs, and peer review records.
* `/Planning/`: WBS, Gantt schedule, effort matrix, milestones, and risk register.
* `/Presentation/`: Fall slide decks, presentation scripts, and peer reviews.
* `/Other Docs/`: User stories, ethics statements, task lists, and meeting logs.
* `/notebooks/`: Individual 14-week student design notebooks.

### 10.3 Meeting Notes & Governance Records
* **Team meetings:** Weekly, on Fridays (Teams invite from 2026-10-16), later moved to Thursdays, and sometimes right after class. We did not keep formal minutes. Meetings were used to decide who is doing what and who wants ownership of what; those ownership decisions are recorded in the [Team Contract](Team_Contract.docx) roles table and in README §8.
* **Advisor review:** Dr. Hrishikesh Bhide, formal review 2026-11-18, recorded in [`Presentation/Advisor_Feedback.md`](Presentation/Advisor_Feedback.md) and [`Technical_Specification.md`](Technical_Specification.md) §6.
* **Decisions and rationale:** The choice to move from AR overlay to an avatar is recorded in the [Requirements Document](Requirements_Document.md) (REQ-11 is a Could) and the [Technical Specification](Technical_Specification.md) (L3 Body Representation).

### 10.4 Evidence of Course Effort (&ge; 45 Hours per Member)
Each member keeps a 14-week design notebook (weekly work, decisions, hours, blockers, total). Notebooks written after the fact are labeled *reconstructed* in the entry; hours in those are estimates, cross-checkable against repository commits, Canvas dates and the meeting invite.
* **Jace Schubert:** [`notebooks/schubert_notebook.md`](notebooks/schubert_notebook.md)
* **Rehman Khalid:** [`notebooks/khalid_notebook.md`](notebooks/khalid_notebook.md)
* **Arya Garg:** [`notebooks/garg_notebook.md`](notebooks/garg_notebook.md) (58.0 h, reconstructed)
* **Clare Hooper:** [`notebooks/hooper_notebook.md`](notebooks/hooper_notebook.md)
