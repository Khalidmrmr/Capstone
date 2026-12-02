# Senior Design Notebook (CS 5001)

**Student Name:** Arya Garg  
**Email:** garga3@mail.uc.edu  
**Project:** Smart Closet Mirror  
**Team:** Bull Riders (Arya Garg, Clare Hooper, Rehman Khalid, Jace Schubert)  
**Faculty Advisor:** Dr. Hrishikesh Bhide  
**Subsystem Ownership:** UI/UX design and user flows; L2 Perception and body sizing  
**Repository:** `/notebooks/garg_notebook.md`

> **How this notebook was written.** I did not keep a running hour log. Every entry below was **reconstructed on 2026-12-02** from the repository history, Canvas submission dates, the team meeting invite and my own recollection of the work. All 14 entries are therefore labeled *reconstructed*, and every hours figure is my estimate, not a timer reading. The estimates use the same per-week scale as the team's other committed notebook, with extra time in Week 13 for the advisor review, the Kinect prototype and the peer review. The evidence listed in each entry shows what the time went on, not every hour. Dated evidence I can point to is named in each entry; where there is none, the entry says so. Week 1 starts 2026-08-24.

---

## Weekly Engineering Logs

### Week 1: August 24 – August 30, 2026 *(reconstructed)*
- **What I worked on:** Wrote my Professional Biography (Assignment 1). Started thinking about what a senior design project could be.
- **Decisions made:** None as a team yet.
- **Blockers / Challenges:** No team and no topic.
- **Hours spent:** 3.0 hours (estimate)
- **Evidence:** Canvas, Assignment 1 graded 100.

### Week 2: August 31 – September 6, 2026 *(reconstructed)*
- **What I worked on:** Finished and submitted the biography. Looked at possible topics with the people who became the team.
- **Decisions made:** None recorded.
- **Blockers / Challenges:** The first meetings were murky: nobody had a project yet.
- **Hours spent:** 3.5 hours (estimate)
- **Evidence:** Canvas due date 2026-09-03; no meeting record.

### Week 3: September 7 – September 13, 2026 *(reconstructed)*
- **What I worked on:** Team formation and the first Project Description (Assignment 2). The team's bios were committed to the repo.
- **Decisions made:** The first stated topic was infrastructure for trading algorithms.
- **Blockers / Challenges:** The topic was a placeholder; we were still deciding what to build.
- **Hours spent:** 3.5 hours (estimate)
- **Evidence:** Repo commits 2026-09-09 (`Create Project-Description.md`, bios).

### Week 4: September 14 – September 20, 2026 *(reconstructed)*
- **What I worked on:** Team meetings on project options. The team found the Lululemon Mirror. Rehman worked out the firmware situation and the parts we would need; Clare and Rehman worked out the logistics for the character-AI and clothing-model side.
- **Decisions made:** Drop the trading topic and build around the mirror.
- **Blockers / Challenges:** Whether we could use the mirror's software at all, which Rehman resolved.
- **Hours spent:** 4.0 hours (estimate)
- **Evidence:** The project moved from trading to the mirror between the 2026-09-09 description and the 2026-10-07 team-contract email. I have no exact date.

### Week 5: September 21 – September 27, 2026 *(reconstructed)*
- **What I worked on:** Researched how a MediaPipe-based AR engine could stay low latency, since a try-on that lags the user's motion is unusable.
- **Decisions made:** Treat motion-to-glass latency as the main performance risk (later NFR-01, 250 ms at 28 fps).
- **Blockers / Challenges:** No hardware yet to measure on.
- **Hours spent:** 4.5 hours (estimate)
- **Evidence:** Technical Specification §4.1 (MediaPipe Pose, shared-memory transport) and NFR-01.

### Week 6: September 28 – October 4, 2026 *(reconstructed)*
- **What I worked on:** A deep dive into the parallax problem: on a mirror, a garment drawn on the glass only lines up with your reflection from one eye position. Contributed to the D0 high-level design (Assignment 5).
- **Decisions made:** Parallax makes true AR overlay hard on a mirror, so we questioned the AR approach.
- **Blockers / Challenges:** Working out the geometry between the user's eye, the sensor and the glass.
- **Hours spent:** 4.5 hours (estimate)
- **Evidence:** `Design_Diagrams/D0_High_Level_Design.pdf`; Assignment 5 due 2026-10-03. Per-person authorship is not recorded in the files.

### Week 7: October 5 – October 11, 2026 *(reconstructed)*
- **What I worked on:** Detailed design D1 (Assignment 6). The team moved from AR to an avatar-based try-on, a face-emoji style figure that avoids the parallax problem. Worked through a backlog of design deliverables.
- **Decisions made:** Use an avatar instead of AR overlay. Live pose-driven overlay stays as a Could-have (REQ-11).
- **Blockers / Challenges:** Falling behind on written deliverables.
- **Hours spent:** 4.5 hours (estimate)
- **Evidence:** `Design_Diagrams/D1_Detailed_Design.pdf`; REQ-11 is MoSCoW "Could" in `Requirements_Document.md`; L3 Body Representation is the avatar in the Technical Specification.

### Week 8: October 12 – October 18, 2026 *(reconstructed)*
- **What I worked on:** Joined the team contract (my row was added to the live document on 2026-10-13: UI/UX design and user flows, backup ML). Detailed design D2 and peer review notes (Assignment 7). First weekly team meeting on the Friday invite.
- **Decisions made:** My ownership: UI/UX and user flows, plus perception and body sizing.
- **Blockers / Challenges:** Catching up on earlier assignments.
- **Hours spent:** 4.0 hours (estimate)
- **Evidence:** `Team_Contract.docx`; `Design_Diagrams/D2_Detailed_Design.pdf`, `Design_Diagrams/Peer_Review_Notes.md`; Teams invite for 2026-10-16.

### Week 9: October 19 – October 25, 2026 *(reconstructed)*
- **What I worked on:** Team meetings, held Fridays and sometimes right after class. They were "who is doing what and who wants ownership of what" rather than formal minutes. Planning inputs for Assignment 8.
- **Decisions made:** Subsystem ownership split (see README §8).
- **Blockers / Challenges:** No lab access.
- **Hours spent:** 3.5 hours (estimate)
- **Evidence:** Weekly Friday meeting invite.

### Week 10: October 26 – November 1, 2026 *(reconstructed)*
- **What I worked on:** Project plan baseline (Assignment 8): task list, work breakdown, milestones, timeline, effort matrix and risk register.
- **Decisions made:** Implementation horizon starts January 2027, after lab access.
- **Blockers / Challenges:** The mirror and lab were not available to us.
- **Hours spent:** 3.5 hours (estimate)
- **Evidence:** `Planning/` folder; Assignment 8 due 2026-10-28/29.

### Week 11: November 2 – November 8, 2026 *(reconstructed)*
- **What I worked on:** Final slideshow draft (Assignment 9) and UI flow material for the presentation.
- **Decisions made:** Lead the deck with the user flow, keep detailed diagrams as backup slides.
- **Blockers / Challenges:** Slides depended on design pieces still being reconciled.
- **Hours spent:** 3.5 hours (estimate)
- **Evidence:** `Presentation/Senior design presentation draft.pdf`.

### Week 12: November 9 – November 15, 2026 *(reconstructed)*
- **What I worked on:** The ethics and responsible-use statement and the logistics of physically moving the roughly 80-pound mirror into the lab.
- **Decisions made:** Document data handling per data item; plan lab access as the gating item for implementation.
- **Blockers / Challenges:** Moving the mirror and getting into the lab.
- **Hours spent:** 4.5 hours (estimate)
- **Evidence:** `Other Docs/Ethics and Responsible-Use Statement` dated 2026-11-11.

### Week 13: November 16 – November 22, 2026 *(reconstructed)*
- **What I worked on:** The advisor review of the presentation on 2026-11-18 and the final deck. A working Kinect try-on prototype in a separate repository on 2026-11-18, testing the parallax geometry with eyewear anchored to the user's eyes. Peer review of the On-Board Cats team (Assignment 13). Submitted the outstanding assignments through the team repo on 2026-11-19.
- **Decisions made:** Keep the prototype to head and glasses only, so it stays small enough for low-power hardware.
- **Blockers / Challenges:** Prototype is not the team's system; it is evidence that the parallax approach works on the sensor.
- **Hours spent:** 7.0 hours (estimate)
- **Evidence:** `Presentation/Advisor_Feedback.md`; 13 commits dated 2026-11-18 in `mirror-tryon`; Canvas submissions 2026-11-19.

### Week 14: November 23 – December 2, 2026 *(reconstructed)*
- **What I worked on:** Final design report reconciliation: Test Plan, README, notebook and assessment. Work on the physical system remained on hold for lack of lab access.
- **Decisions made:** Fix the report from the repo's own documents rather than rewrite them.
- **Blockers / Challenges:** Lab access; getting three teammates' notebooks and the advisor signature.
- **Hours spent:** 4.5 hours (estimate)
- **Evidence:** This pull request.

---

## Semester Effort Summary
- **Total Documented Hours:** **58.0 Hours** (estimate, reconstructed)

### Summary Reflection Paragraph
My work this semester was design and risk reduction rather than building, because the mirror and lab were not available. The decisions I can tie to evidence are the early focus on latency (NFR-01), the parallax analysis that led the team from AR overlay to an avatar, and the Kinect prototype that checked the parallax geometry. The weakest part of my record is the early weeks, where I have no dated artifacts and the hours are least certain, and the October backlog of written deliverables, which I cleared late through the team repository. The hour figures are estimates from my own recollection, not timer readings; the repository history, Canvas dates and the weekly meeting invite are the evidence behind them.
