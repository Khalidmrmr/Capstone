# Senior Design Notebook (CS 5001)

**Student Name:** Rehman Khalid  
**Project:** Smart Closet Mirror  
**Team:** Bull Riders (Rehman Khalid, Jace Schubert, Clare Hooper, Arya Garg)  
**Faculty Advisor:** Dr. Hrishikesh Bhide  
**Subsystem Ownership:** Project lead, hardware integration, L1 Capture and shared infrastructure

---

## Weekly Engineering Logs

*All entries were reconstructed on December 2, 2026, from previous assignments, project discussions and repository records. The team design context is included where individual work is not documented. Hours are provisional retrospective estimates allocated from my recollection of spending about 3–5 hours per week, with more time assigned to major deliverables. Individual weekly amounts are not independently verified and should be reviewed before submission.*

### Week 1: August 24 – August 30, 2026
- **What I worked on:** Course kickoff and team formation period. Individual activities for this week are not separately recorded.
- **Decisions made:** Project selection was still open.
- **Blockers / Challenges:** Project scope and available resources needed to be established.
- **Hours spent:** 3 hours (retrospective estimate).

### Week 2: August 31 – September 6, 2026
- **What I worked on:** Early team organization and project planning period. The team contract provides background for this stage, but my specific activities are not recorded.
- **Decisions made:** No separate individual decision recorded.
- **Blockers / Challenges:** Team responsibilities and initial scope needed clarification.
- **Hours spent:** 3 hours (retrospective estimate).

### Week 3: September 7 – September 13, 2026
- **What I worked on:** Created my professional biography and updated the initial project description on GitHub on September 9. The original proposal focused on trading infrastructure before the team moved to the mirror project.
- **Decisions made:** Documented my technical experience and the initial project direction.
- **Blockers / Challenges:** The initial project scope was not yet final.
- **Hours spent:** 4 hours (retrospective estimate).
- **Evidence:** [Biography](https://github.com/Khalidmrmr/Capstone/commit/232c4cc), [Project description](https://github.com/Khalidmrmr/Capstone/commit/7b5cba5)

### Week 4: September 14 – September 20, 2026
- **What I worked on:** Project planning period between the initial proposal and the later mirror concept. Individual work for this week is not separately recorded.
- **Decisions made:** No separate individual decision recorded.
- **Blockers / Challenges:** Establishing a feasible project direction.
- **Hours spent:** 3 hours (retrospective estimate).

### Week 5: September 21 – September 27, 2026
- **What I worked on:** Early design period. Individual work for this week is not separately recorded.
- **Decisions made:** No separate individual decision recorded.
- **Blockers / Challenges:** Defining the design scope and hardware needs.
- **Hours spent:** 3 hours (retrospective estimate).

### Week 6: September 28 – October 4, 2026
- **What I worked on:** Explored repurposing a Lululemon Mirror as a personal stylist using wardrobe inventory, weather and calendar information. Worked on the project concept and looked into campus workspace for hardware development and group meetings.
- **Decisions made:** Explore using existing mirror hardware rather than building a display from scratch.
- **Blockers / Challenges:** Workspace access, funding and hardware integration were unresolved.
- **Hours spent:** 4 hours (retrospective estimate).

### Week 7: October 5 – October 11, 2026
- **What I worked on:** Researched the existing Lululemon Mirror hardware and identified the display panel model (LM40SAMFHD700AG25WV). Investigated how the display could be reused in the project.
- **Decisions made:** Investigate display compatibility before choosing a hardware modification approach.
- **Blockers / Challenges:** Display interfaces, firmware limitations and external computer compatibility.
- **Hours spent:** 4 hours (retrospective estimate).

### Week 8: October 12 – October 18, 2026
- **What I worked on:** Worked with the user stories and D0 design materials, uploaded project files on October 14 and merged Arya's biography pull request on October 16. My role focused on hardware, software integration and project leadership.
- **Decisions made:** The proposed architecture separates sensor capture, processing, wardrobe services and the mirror display.
- **Blockers / Challenges:** Hardware interfaces and stakeholder assumptions still needed validation.
- **Hours spent:** 5 hours (retrospective estimate).
- **Evidence:** [Upload 1](https://github.com/Khalidmrmr/Capstone/commit/aa9e33d), [Upload 2](https://github.com/Khalidmrmr/Capstone/commit/a729050), [Pull request merge](https://github.com/Khalidmrmr/Capstone/commit/4b84128)

### Week 9: October 19 – October 25, 2026
- **What I worked on:** Researched garment scanning using Kinect v1/v2, product information and phone photos. Defined an initial workflow using front, back and tag photographs to collect clothing attributes such as size, brand, material and color. Considered OCR for clothing tags and manual review of extracted information.
- **Decisions made:** Focus the initial workflow on physical clothing photos instead of requiring online scraping, Kinect scanning or avatar generation.
- **Blockers / Challenges:** Inconsistent lighting, missing tags and uncertain OCR accuracy. Clothing measurements cannot be reliably inferred from uncalibrated photos alone.
- **Hours spent:** 5 hours (retrospective estimate).

### Week 10: October 26 – November 1, 2026
- **What I worked on:** The team's October 28 requirements and technical specification identify my responsibilities for L1 Capture and shared infrastructure. Individual review or implementation activity for this week is not separately recorded.
- **Decisions made:** The team design specifies local camera capture, consent controls and shared-memory frame transfer.
- **Blockers / Challenges:** Camera throughput and hardware compatibility still needed physical testing.
- **Hours spent:** 4 hours (retrospective estimate).
- **Evidence:** [Requirements](https://github.com/Khalidmrmr/Capstone/blob/main/Requirements_Document.md), [Technical specification](https://github.com/Khalidmrmr/Capstone/blob/main/Technical_Specification.md)

### Week 11: November 2 – November 8, 2026
- **What I worked on:** Ethics and detailed-design preparation period. Individual activities for this week are not separately recorded.
- **Decisions made:** No separate individual decision recorded for this week.
- **Blockers / Challenges:** The project needed to address privacy and security risks associated with cameras in private spaces.
- **Hours spent:** 3 hours (retrospective estimate).

### Week 12: November 9 – November 15, 2026
- **What I worked on:** Drafted and committed the ethics and responsible-use statement on November 11. Documented the project's data collection, storage, camera consent, security, licensing and AI-use policies. The work breakdown structure identifies my five spring tasks covering Kinect capture, infrastructure, camera consent, monitoring and throughput verification.
- **Decisions made:** The documented design requires camera consent, local processing of raw camera frames and separate permission for optional saved data.
- **Blockers / Challenges:** The proposed privacy controls and throughput targets still needed to be verified on the actual hardware.
- **Hours spent:** 5 hours (retrospective estimate).
- **Evidence:** [Ethics statement commit](https://github.com/Khalidmrmr/Capstone/commit/9ba26d9), [Work breakdown structure](https://github.com/Khalidmrmr/Capstone/blob/main/Planning/Work_Breakdown_Structure.md)

### Week 13: November 16 – November 22, 2026
- **What I worked on:** Attended the November 18 advisor review and updated the peer-review document in GitHub. The advisor emphasized verifying the Brain PC, Kinect and mirror shell after lab access becomes available.
- **Decisions made:** Treat hardware performance targets as design goals until physically tested and keep the implementation schedule flexible.
- **Blockers / Challenges:** Lab access and full hardware integration remained unresolved.
- **Hours spent:** 5 hours (retrospective estimate). Includes the documented 30-minute advisor meeting.
- **Evidence:** [Advisor feedback](https://github.com/Khalidmrmr/Capstone/blob/main/Presentation/Advisor_Feedback.md), [Peer-review commit](https://github.com/Khalidmrmr/Capstone/commit/c2c2e6b)

### Week 14: November 23 – December 2, 2026
- **What I worked on:** Reviewed the final design report requirements and assembled my individual notebook using previous assignments and GitHub records. Identified the remaining test-plan and traceability work needed before the final submission.
- **Decisions made:** Keep requirement IDs consistent and distinguish proposed tests from completed testing.
- **Blockers / Challenges:** Final documentation reconciliation, confirmed effort logs and advisor assessment.
- **Hours spent:** 4 hours (retrospective estimate).

---

## Semester Effort Summary

- **Total estimated semester hours:** 55 hours (provisional reconstruction based on 3–5 hours per week).
- **Documented timed effort included in the estimate:** 0.5 hours (advisor meeting).

### Summary Reflection Paragraph

My documented contributions this semester covered the initial project documentation, hardware research, design materials, wardrobe scanning research, ethics statement and presentation review. My spring responsibilities focus on Kinect capture, infrastructure, privacy controls and integrating the hardware and software components. The next major milestone is to verify that the mirror, Kinect and host computer work together reliably. The design and test documentation provide a starting point for this integration, but the proposed performance targets still need to be tested on the physical system.

AI assistance was used to organize the reconstructed entries. The individual account, effort totals and reflection need my confirmation before submission.
