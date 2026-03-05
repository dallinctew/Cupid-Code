# Cupid Code - Final Project Report
**CS 3450 - Team 6**

---

## Final Project Documentation

This report contains documentation of all sprint activities and links to final project deliverables.

### Final Deliverables

- [Requirements Document](./requirements.md)
- [High-Level Design Document](./HighLevelDesign.md)
- [Low-Level Design Document](./LowLevelDesign.md)
- [Test Design Report](./TestDesignReport.md)
- [User Manual](./UserManual.md)
- [Presentation Slides](https://docs.google.com/presentation/d/1SCEZh5IeHkw3sXsOhJa9QbQl0KOX9aZonciJjKPoSnA/edit?slide=id.g39a1720fb56_0_886#slide=id.g39a1720fb56_0_886)

---

## Project Summary

### Total Hours by Team Member

The following table summarizes total hours contributed by each team member across all sprints (Sprints 0-6).

| Team Member | Sprint 0 | Sprint 1 (HLD) | Sprint 1 (LLD) | Sprint 2 | Sprint 3 | Sprint 4 | Sprint 5 | Sprint 6 | **Total** |
|-------------|----------|----------------|----------------|----------|----------|----------|----------|----------|-----------|
| **Zac** | 12-14 | 10 | 15 | 16 | 12 | 15 | 20 | 12 | **112-114** |
| **Carter** | 10 | 5 | 10 | 13 | 23 | 22 | 14 | 5 | **102** |
| **Kayden** | 4-5 | 10 | 13 | 13 | 8-9 | 21 | 12 | 6.5 | **87.5-90.5** |
| **Dallin** | ~3 | 5 | 20 | 20-25 | 17 | 28 | 12 | 5 | **110-115** |
| **Greg** | 2-3 | 3 | 10 | 4 | 7 | 10 | 10 | 7 | **53-54** |


---

## Sprint 0 - Requirements Specification Document
**Team Lead:** Zac Cunningham  
**Dates:** September 4 - September 15

### Sprint Activities

This sprint focused on establishing the project foundation through requirements documentation. The team restructured the repository, created a comprehensive Requirements Specification Document (RSD), and defined project scope using MoSCoW prioritization.

**Key Deliverables:**
- Repository reorganization and RSD skeleton
- Functional, Nonfunctional, Business, and User Requirements with user stories
- Two use case diagrams: "Dater Interactions" and "Accounts, Security & Compliance"
- Overall MoSCoW prioritization with deduplication across requirement categories
- Problem and Solution statements

### Task Assignments

| Team Member | Role | Responsibilities | Hours |
|-------------|------|------------------|------:|
| Zac | Lead/Integrator | Repo restructure, RSD skeleton, guidance documentation, Problem/Solution drafts, use case diagrams, consolidation, gap-filling | 12-14 |
| Carter | User Requirements | User stories, User Requirements section, MoSCoW prioritization | 10 |
| Kayden | Nonfunctional Requirements | NFR stories, measurable NFRs (Performance/Security/Usability/Rebranding), MoSCoW, repo permissions | 4-5 |
| Dallin | Business Requirements | Business value, compliance, reporting, stakeholders, MoSCoW (submitted during class while sick) | ~3 |
| Greg | Functional Requirements | Functional requirements list, MoSCoW (limited progress due to setup delays) | 2-3 |

### Weekly Reflection

The sprint successfully established clear documentation structure with per-section MoSCoW keys plus a deduplicated overall prioritization. Two diagrams were grounded in the requirements. The main challenge was Greg's local environment setup issues which slowed functional requirements progress. The team agreed to pair earlier in future sprints and proceed with documentation-first approaches when tooling blocks arise. Despite Dallin being sick since mid-week, he contributed his sections during class, demonstrating strong commitment.

---

## Sprint 1 - High-Level and Low-Level Design
**Team Lead:** Kayden  
**Dates:** September 16 - October 6

### Sprint Activities

This sprint produced comprehensive High-Level Design (HLD) and Low-Level Design (LLD) documents. The team was encouraged to leverage AI as a tool while maintaining oversight and verification. Weekly Sunday review sessions identified inconsistencies and gaps in documentation.

**Key Deliverables:**
- Complete HLD with 12 sections including architecture diagrams, component design, UI wireframes, and security design
- Comprehensive LLD with detailed class diagrams, database design, and implementation blueprints
- Multiple UML diagrams across both documents

### High-Level Design Task Assignments

| Team Member | Sections | Hours |
|-------------|----------|------:|
| Kayden | Introduction, System Overview | 10 |
| Zac | Input/Output, User Interface Design | 10 |
| Carter | System Architecture, Security | 5 |
| Dallin | Major Components, External Interfaces | 5 |
| Greg | Risks/Mitigations, Data Design (Data Design completed by Kayden due to exam conflicts) | 3 |

### Low-Level Design Task Assignments

| Team Member | Sections | Hours |
|-------------|----------|------:|
| Dallin | Subsystems & Class Design (highest workload) | 20 |
| Zac | Introduction, System Architecture (Detailed View) | 15 |
| Kayden | Database Design | 13 |
| Carter | User Interface & Experience | 10 |
| Greg | Testing & Monitoring (assisted Dallin with subsystems) | 10 |

### Weekly Reflection

The sprint required significant documentation work. Sunday review sessions proved valuable for catching inconsistencies and ensuring quality. The team learned to effectively direct AI tools rather than simply use them, building skills in reducing hallucinations and guiding output. Dallin faced a heavy workload with subsystems and class diagrams but delivered exceptionally despite other class commitments. Greg received assistance from the team lead due to exam conflicts. The team demonstrated strong collaboration, particularly in helping Dallin complete the numerous UML diagrams required. Three sections (Deployment Plan, Performance Considerations, Technology Stack) were dropped or consolidated due to time constraints and delegation challenges.

---

## Sprint 2 - Initial Development
**Team Lead:** Dallin  
**Dates:** October 7 - October 20

### Sprint Activities

The first development sprint focused on establishing core Gig functionality and deploying to Azure cloud. The team divided into frontend (Zac, Greg) and backend (Carter, Kayden) pairs, with Dallin taking a DevOps role. The initial goal was implementing Gig creation and acceptance, working up to the point where AI chat and payments would be needed.

**Key Deliverables:**
- Gig creation and display functionality
- Cloud deployment via CI/CD pipeline
- HTTPS/SSL certificate setup
- Mobile-responsive UI for Dater pages
- Database debugging and authentication improvements

### Task Assignments

| Team Member | Role | Responsibilities | Hours |
|-------------|------|------------------|------:|
| Dallin | DevOps/Backend | CI/CD pipeline, Azure deployment, SSL certificates, debugging 500 errors, location-based filtering, backend fixes | 20-25 |
| Zac | Frontend | Desktop-to-mobile UI, Create Gigs button, Dater home page refactoring, Create Gigs page | 16 |
| Kayden | Backend | Code commenting/refactoring, debugging with Dallin, fixing 500 server errors | 13 |
| Carter | Backend | Codebase documentation (10 hrs), backend research, debugging with team | 13 |
| Greg | Frontend | Navigation bar, Cupid home page refactoring (partially completed) | 4 |

### Weekly Reflection

Week 1 saw minimal progress due to the team being off Friday and weekend plans. Zac was the only one to complete significant frontend work. The team acknowledged a pattern of weekend-heavy work and committed to spreading effort throughout the sprint.

Week 2 ramped up significantly. Dallin spent 8-10 hours on CI/CD and cloud deployment, achieving deployment by Wednesday morning. Frontend and backend collaborated Wednesday to complete basic functionality, deciding to use user input for location rather than Geolocation/Yelp APIs to reduce scope. Friday revealed critical 500 errors on login/signup in the cloud environment. Dallin, Carter, and Kayden spent 3 hours debugging in the library, then Dallin and Kayden continued troubleshooting remotely for several more hours. Saturday morning, Dallin discovered the root cause in helpers.py—calls to unimplemented API dependencies. After fixing this and location checks, the team also discovered missing authentication allowing URL bypass. Despite the intense debugging session, the team felt more familiar with the codebase and accomplished their goals before Monday.

---

## Sprint 3 - Authentication & AI Implementation
**Team Lead:** Greg  
**Dates:** October 21 - November 3

### Sprint Activities

This sprint strengthened authentication and implemented the AI chat feature using OpenAI API. The team combined the AI chat and listen pages into a unified interface with speech-to-text capability and addressed critical security vulnerabilities.

**Key Deliverables:**
- New sign-in page for Cupids and Daters
- Log out functionality
- Combined AI chat/listen page with speech-to-text
- AI chat agent implementation using OpenAI API
- Enhanced authentication preventing URL manipulation
- Updated Profile and Gigs pages
- VM functionality for presentation

### Task Assignments

| Team Member | Area | Responsibilities | Hours |
|-------------|------|------------------|------:|
| Carter | Backend | Authentication improvements, page access controls | 23 |
| Dallin | Frontend | AI page combination, UI updates | 17 |
| Zac | Frontend | AI page development, UI improvements | 12 |
| Kayden | Backend | Backend support, authentication | 8-9 |
| Greg | Coordination/Testing | Testing, coordination | 7 |

### Weekly Reflection

The team accomplished impressive work improving authentication and implementing AI features. Extra time and effort ensured the VM was functional for presentations. However, the sprint faced early scheduling challenges with meetings. Insufficient communication led to frustration and confusion throughout the two weeks, highlighting the need for better coordination and clearer communication channels.

---

## Sprint 4 - Feature Completion
**Team Lead:** Carter  
**Dates:** November 4 - November 17

### Sprint Activities

This sprint completed major feature implementations including on-site notifications, email notifications, payment integration, location services, and AI intervention. The team demonstrated strong collaboration and technical excellence.

**Key Deliverables:**
- On-site notification system
- Email notification integration
- PayPal payment API integration
- Location services implementation
- AI intervention feature
- Frontend styling and light/dark mode
- Git version control improvements

### Task Assignments

| Team Member | Features | Responsibilities | Hours |
|-------------|----------|------------------|------:|
| Dallin | Location, AI Intervention | Location services implementation, AI intervention feature, debugging support | 28 |
| Carter | Notifications, Emails | On-site notifications (with Zac), email integration | 22 |
| Kayden | Payment, Git Management | PayPal API integration, version control management, rebase conflict resolution | 21 |
| Zac | Frontend, Notifications | Frontend styling (with Greg), on-site notifications (with Carter) | 15 |
| Greg | Frontend Styling | Frontend formatting/styling, light/dark mode implementation | 10 |

### Weekly Reflection

Dallin emerged as the biggest team player, tackling two complete features independently and serving as a pivotal debugging resource. His dedication and late-night work sessions ensured robust, well-tested implementations.

Kayden leveraged his professional experience to maintain smooth version control and deliver a production-ready PayPal integration. His mentorship elevated the team's understanding of industry best practices.

Greg showed marked improvement in communication and code quality. His frontend work was error-free, and the light/dark mode implementation demonstrated thoughtful UI/UX design principles.

Zac took initiative on challenging backend work with on-site notifications. Despite encountering bugs, he consistently revisited and improved his code, demonstrating a strong growth mindset and excellent problem-solving skills.

---

## Sprint 5 - Debugging, Testing & Documentation
**Team Lead:** Zac Cunningham  
**Dates:** November 17 - December 1

### Sprint Activities

A polishing sprint focused on debugging, security improvements, Playwright test implementation, and user manual creation. The team worked to stabilize the application before Thanksgiving break.

**Key Deliverables:**
- Comprehensive debugging across login, signup, payments, and URL security
- NPM vulnerability mitigation
- Playwright testing framework setup and test suite
- Complete user manual with family testing
- Code cleanup (unused functions, variables, views)

### Task Assignments - Week 1 (Debugging)

| Task | Assigned To | Status |
|------|-------------|--------|
| Payment blank page bug | Kayden | Completed |
| Login & Signup bugs | Dallin | Completed |
| URL bypass bugs | Greg (with support available) | Completed by sprint end |
| Clean unused functions/variables | Carter | Completed |
| Delete unused views, fix heart issue | Zac | Completed |
| NPM vulnerabilities | Kayden, Carter, Dallin | Completed |

### Task Assignments - Week 2 (User Manual & Testing)

| Pages/Area | Assigned To | Status |
|------------|-------------|--------|
| Manager pages (Dashboard, Cupid Details, Dater Details) | Zac | Completed early (8 AM Friday) |
| Dater pages (Create Gig, Calendar, Profile) | Kayden | Completed before break |
| Dater pages (AI, Gigs, Home) | Dallin | Completed before break |
| Cupid + Dater Feedback, Completed Gigs | Carter | Completed before break |
| Cupid Home, Active Gigs, Cupid Profile | Greg | Late submission, required heavy revision |
| Playwright setup & training | Kayden | Completed Thursday |
| Writing tests for assigned pages | All except Greg | Completed before break |
| Family testing | Zac, Kayden, Carter | Completed |
| Family testing | Dallin, Greg | Not completed |

### Hours by Team Member

| Team Member | Hours | Notes |
|-------------|------:|-------|
| Zac | 20 | Sprint leadership, debugging, cleanup, manager pages manual, Playwright assistance, testing coordination |
| Carter | 14 | Vulnerabilities, cleanup, difficult payment popup fix, cupid/dater manual pages |
| Kayden | 12 | Playwright expertise/setup, vulnerability fixes, test troubleshooting, dater pages manual |
| Dallin | 12 | Login/signup debugging, vulnerabilities, AI/gigs/home manual; lighter load to balance previous overwork |
| Greg | 10 | Debugging, user manual sections |

### Weekly Reflection

The sprint achieved significant stabilization before Thanksgiving break. Kayden's professional Playwright experience accelerated testing implementation. Carter and Kayden solved the difficult payment popup issue during a collaborative Friday session. Most team members completed user manual sections and testing before the break.

Dallin was intentionally given a lighter workload this sprint after consistently overworking in previous sprints. He had regularly put in significantly more hours than expected and expressed uncertainty about "what to do" because he was accustomed to carrying more load. This sprint helped balance his contribution while still delivering meaningful work.

Some challenges arose with uneven completion of tasks. Most user manual sections required minor revisions for consistency, and not all team members completed Playwright tests or family testing before the Thanksgiving deadline. However, the essential work was completed, and the team successfully resolved critical bugs and vulnerabilities.

Major wins included resolving most bugs before break, successful code cleanup, vulnerability mitigation, and three team members completing family testing with helpful feedback.

---

## Sprint 6 - Document Revision & Presentation
**Team Lead:** Zac Cunningham  
**Dates:** December 1 - December 4

### Sprint Activities

The final sprint focused on revising all documentation to match final implementation and preparing for the final presentation. Each team member revised the same sections they originally authored in Sprints 0-1.

**Key Deliverables:**
- Updated Requirements, High-Level Design, Low-Level Design, Test Design Report, and User Manual
- Presentation slides and delivery preparation
- Presentation coaching and practice runs

### Task Assignments

| Team Member | Responsibilities | Hours |
|-------------|------------------|------:|
| Zac | Sprint coordination, document revision expectations, presentation coaching, practice facilitation, assigned section revisions | 12 |
| Greg | Assigned section revisions, presentation preparation | 7 |
| Kayden | Document updates, presentation refinement | 6.5 |
| Carter | Section revisions matching final implementation, presentation preparation | 5 |
| Dallin | Document edits, presentation practice | 5 |

### Weekly Reflection

The sprint centered on polishing written documentation rather than coding. Expectations were clearly communicated in writing on December 1 with a focus on updating documents to match real implementation. The rule was simple: revise only sections originally authored in Sprints 0-1, and verify all AI-generated content before pushing.

December 2's in-person presentation work session proved valuable. Zac provided presentation coaching to improve delivery, emphasizing speaking without reading directly from slides. The team completed a full practice run, building confidence in presentation flow.

All team members completed document revisions on time without requiring additional meetings beyond the two scheduled sessions. The entire team worked reliably, completing tasks promptly and contributing to a coordinated presentation effort.

December 3's presentation had strong flow and team delivery. However, the live demo failed when the AI ran out of tokens, negatively impacting the final impression despite thorough preparation. This disappointing technical failure overshadowed an otherwise well-executed presentation.

---


---
