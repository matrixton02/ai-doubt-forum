# Experiment 1: Analysis and Identification of a Suitable Process Model

**Course:** BCSE301P Software Engineering Lab  
**Faculty:** Prof. Anil Kumar K, SCOPE, VIT Vellore  
**Submission  Date:** 16/12/2026

## 1. Project title, team members and roles

**Project 12: AI-assisted Course Doubt Forum**

| Role | Name | Reg. No. |
|---|---|---|
| Product owner | Yashasvi Kumar Tiwari | 24BCE0345 |

## 2. Project description

The AI-assisted Course Doubt Forum is a web application where VIT students ask course-related doubts in a chat interface. A pretrained language model answers the asked questions using retrieval-augmented generation (RAG): it first retrieves relevant passages from the course syllabus and from faculty notes and slides which are permitted to use, then answers from those material and cites it. Every AI reply is moderated before the student sees it. Automated checks test whether the question is in course scope and whether the answer is supported by the retrieved passages. Replies that fail these checks are held for a teaching assistant or faculty member to review. Later prototypes may add file upload and follow-up questions on a selected part of an answer.

### Actors and their roles

| Actor | What they do |
|---|---|
| Student | Asks doubts, reads answers and sources, asks follow-ups, rates answers, escalates to a human |
| Teaching assistant | Reviews held replies; approves, edits or rejects them; answers escalated doubts |
| Faculty | Uploads and approves course material, sets the course scope, oversees answer quality |
| AI service (external system) | Generates a draft answer from the question and retrieved passages |

**System flow:** question → scope check → retrieve passages → generate draft → grounding check → show to student, or hold for TA review.

## 3. Project characteristics

| Factor | Rating (1–5) | Reason |
|---|---|---|
| Requirement clarity | 2 | The core idea is clear, but moderation rules and answer style are not yet defined |
| Expected requirement change | 4 | Student and faculty feedback will change features and rules |
| Technical risk | 4 | Retrieval quality and wrong AI answers can only be judged by experiment |
| Need for early delivery | 3 | An early demo helps, but there is no external launch date |
| Availability of users for feedback | 5 | Classmates are direct users and easy to reach |
| Formal documentation or compliance | 2 | No regulator, though material permissions and student privacy matter |

## 4. Models considered

- **Waterfall:** phases run once in a sequence. It needs fixed requirements.
- **Incremental:** planned increments each add features. It suits known core requirements.
- **Spiral:** repeated cycles which are driven by risk analysis. It can handle AI risk well.
- **Prototyping:** a quick version is tried by users and then refined or discarded. It suits unclear requirements and UI.
- **Scrum:** fixed-length sprints deliver working increments from a backlog. It suits changing requirements.


## 5. Weighted decision matrix

| Criterion | Weight | Waterfall | Incremental | Spiral | Prototyping | Scrum |
|---|---|---|---|---|---|---|
| Clarifies unclear requirements and UI | 25 | 1 | 2 | 3 | 5 | 4 |
| Frequent user feedback | 20 | 1 | 3 | 3 | 5 | 5 |
| Early experiments on AI risk | 20 | 1 | 3 | 5 | 4 | 3 |
| Handles changing requirements | 15 | 1 | 3 | 4 | 4 | 5 |
| Early working version | 10 | 1 | 4 | 2 | 5 | 4 |
| Documentation and traceability | 10 | 5 | 3 | 4 | 2 | 2 |
| **Weighted score (out of 5)** | **100** | **1.40** | **2.85** | **3.55** | **4.35** | **3.95** |

Calculation: weighted score = Σ (weight × score) ÷ 100.  
Prototyping = (25×5 + 20×5 + 20×4 + 15×4 + 10×5 + 10×2) ÷ 100 = **4.35**

## 6. Selected model and justification

We select **evolutionary prototyping**.

1. **Requirements are unclear at the start.** Students and faculty can judge answer style and moderation better after trying them.
2. **The main risk is answer quality.** A prototype on one course can show/verify whether retrieval and grounding checks work or not.
3. **Users are easy to reach.** Classmates can test each version and give feedback.

Scrum scored second (3.95), so we borrow its short iterations, backlog and review meetings.

## 7. Tailoring

**Iteration length:** 2 weeks.

| Iteration | Goal |
|---|---|
| 0 | Throwaway UI mock-up of chat and TA review screens |
| 1 | Basic chat with RAG over one course |
| 2 | Scope check, grounding check and TA review queue |
| 3 | Improvements from student and faculty feedback |
| 4 | File upload and ask-about-selection, if time permits; final testing |

No AI reply is shown to real students before moderation is in place. Iteration 1 is tested by the team only.

**Meetings:** iteration planning, two short check-ins per week, end-of-iteration demo with users, retrospective.

**Artefacts (Experiments 2–10):** WBS and Gantt chart, ERD, DFD, state and activity diagrams, use case and class diagrams, interaction diagrams, architecture design, test cases and results, UI design.

**Tools:** Git and GitHub, GitHub Projects, Excel.

**Technology:** a pretrained open-weight or hosted language model with RAG. We will not train a model from scratch, rather fine-tuning open weight models is considered at first.

## 8. Risks of the chosen model and mitigation

| Risk | Mitigation |
|---|---|
| Prototype is mistaken for the finished product | Label versions as prototypes, define exit tests for the final release |
| Scope keeps growing | Product owner fixes each iteration's backlog |
| Weak documentation | Update UML models at the end of every iteration |
| Quick code becomes hard to maintain | Discard the UI mock-up, review code through pull requests |
| Wrong AI answers during testing | Grounding check, TA review, visible source citations |
| Course material used without permission | Use only the syllabus and faculty-approved files |

## Initial product backlog

1. As a student, I want to ask a course doubt in chat so that I can get help quickly.
2. As a student, I want to see the sources of an answer so that I can verify it.
3. As a student, I want to escalate a doubt to a TA when the answer does not help.
4. As a student, I want to rate answers so that the system can be improved.
5. As a student, I want to ask a follow-up about a selected part of an answer.
6. As a TA, I want to see held replies so that I can review them.
7. As a TA, I want to approve, edit or reject a reply before the student sees it.
8. As faculty, I want to upload course material so that answers use it.
9. As faculty, I want to set the course scope so that unrelated questions are refused.
10. As faculty, I want to see common doubts so that I can address them in class.

## Repository

**Link:** https://github.com/matrixton02/ai-doubt-forum

**Tag:** docs/exp1/exp1-process-model.md

## AI-use declaration

**Tool:** Claude (Anthropic).  
**Asked:** Descriptions,project characteristic, backlog.  
**Accepted:** Descriptions, porejct characteristics, backlog (few points)  
**Corrected:** Re-wrote/choose sepcific descriptions and characteristics to be used.

# Viva Preparation: Experiments 1
 
> Study aid. The viva is individual, so read the answers, understand them and say them in your own words. Examples from the AI-assisted Course Doubt Forum use draft numbers, so replace them with your own results.
 
---
 
## Experiment 1: Process model selection
 
### 1. Why is the waterfall model a poor fit for most web applications today?
 
**Short answer:** Waterfall assumes the requirements are fixed and users see nothing until the end, but web applications change constantly and need early feedback.
 
- Requirements change as users try the product.
- A mistake in requirements is found only at testing or deployment, when fixing it is most expensive.
- Web products release often, even daily, and waterfall's single long cycle cannot support that.
- Going back to an earlier phase is hard and costly in waterfall.
- *Our project:* students and faculty can only judge answer style and moderation after trying them, so waiting until the end would be risky.
 
### 2. How does the V-Model link each development phase to a test level?
 
**Short answer:** Each design phase on the left of the V has a matching test level on the right, and the test plan for that level is written at the same time as the phase.
 
| Development phase (left side) | Matching test level (right side) |
|---|---|
| Requirements analysis | Acceptance testing |
| System design | System testing |
| Architecture (high-level) design | Integration testing |
| Module (low-level) design | Unit testing |
| Coding | (bottom of the V) |
 
- The left side is **verification** ("are we building it right?") and the right side is **validation** ("are we building the right thing?").
- This gives traceability, which is why it suits safety-critical and regulated systems.
 
### 3. What is the difference between incremental and iterative development?
 
**Short answer:** Incremental adds new parts of the system in each cycle; iterative repeats cycles to rework and improve parts that already exist.
 
- **Incremental:** the system grows in pieces, and each increment delivers new functionality. *Example:* chat first, then the review queue, then file upload.
- **Iterative:** each cycle revisits the same functionality and improves it based on feedback. *Example:* repeatedly tuning retrieval quality.
- Most real projects, including Scrum, do both at once.
 
### 4. Why is risk analysis central to the spiral model?
 
**Short answer:** Each loop starts by identifying the biggest risks and decides what to do next to reduce them before investing more, so risk drives the whole process.
 
- Each loop has four steps: set objectives, identify and resolve risks, develop and test, plan the next loop.
- Risky parts are tackled early with prototypes or simulations, which avoids expensive failures later.
- It works for large, high-risk projects, but needs risk-analysis skills and is heavy for small teams.
 
### 5. When should a prototype be thrown away rather than evolved?
 
**Short answer:** When it was built quickly only to learn something, and its code and structure would hold the final system back.
 
Throw it away when:
- it was built only to clarify requirements or the UI;
- it was built with shortcuts, no tests and poor structure;
- quality or security cannot easily be added later;
- rebuilding properly would cost less than cleaning it up;
- there is a risk that people mistake it for the finished product.
 
Evolve it when the architecture is sound and the code is maintainable.
*Our project:* the Iteration 0 UI mock-up is thrown away, while the RAG pipeline and moderation logic are evolved.
 
### 6. Name the three Scrum roles, the five events and the three artefacts.
 
- **Roles:** Product Owner, Scrum Master, Developers.
- **Events:** the Sprint (which contains the other four), Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective.
- **Artefacts:** Product Backlog, Sprint Backlog, Increment.
 
Each artefact has a commitment attached: Product Goal, Sprint Goal and Definition of Done.
 
### 7. Which XP practices support quality, and how?
 
| Practice | How it supports quality |
|---|---|
| Test-driven development (test first) | Every feature has an automated test, so defects are caught early |
| Pair programming | Code is reviewed as it is written |
| Continuous integration | Code is merged and tested often, so integration problems appear quickly |
| Refactoring | Keeps the design clean as the code grows |
| Small releases | Quick user feedback on small changes |
| Simple design | Less code means fewer places for bugs |
| Coding standards, collective ownership | Anyone can read and fix any code |
 
### 8. Can a team combine two process models? Give an example.
 
**Short answer:** Yes. Real teams usually tailor and mix models, and the lab manual itself suggests Scrum with a prototyping sprint.
 
- *Example from the manual:* Scrum with a prototyping sprint (Sprint 0) to settle the user-interface flow.
- *Our project:* evolutionary prototyping, borrowing Scrum's short iterations, backlog and review meetings.
- *Industry:* medical-device and aerospace firms add V-Model-style traceability to agile development to satisfy regulators.