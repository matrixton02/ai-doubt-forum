## 1. Project title, team members and roles

**Project 12: AI-assisted Course Doubt Forum**

| Role | Name | Reg. No. |
|---|---|---|
| Product owner | Yashasvi Kumar Tiwari | 24BCE0345 |

## 2. Project description
The AI-assisted Course Doubt Forum is a web application where VIT students ask course-related doubts in a chat interface. A pretrained language model answers the asked questions using retrieval-augmented generation (RAG): it first retrieves relevant passages from the course syllabus and from faculty notes and slides which are permitted to use, then answers from those material and cites it. Every AI reply is moderated before the student sees it. Automated checks test whether the question is in course scope and whether the answer is supported by the retrieved passages. Replies that fail these checks are held for a teaching assistant or faculty member to review. Later prototypes may add file upload and follow-up questions on a selected part of an answer.

## Main deliverables
### Work breakdown structure (WBS)
WBS splits the complete project into smaller peices, level by level, until each piece is a woring package.A good work package has one owner and takes about 8 to 80 hours to complete.
The 100% rule is that the children of a node together cover all of that node's work. Each peice gets a number (1, 1.1, 1.2) so that it can be referred to.
A WBS dictionary describes each work package: ID, description, deliverable, owner and acceptance criterion.

### The four views (how the top level is organised)
Process-based: organised by (requirements, design, build, test, deploy). This suits plan-driven teams.
Product-based: System's components. Suits most software projects because it matches the architecture.
Geographic: Where the work happens. Suits distributed teams.
Role-based: Who is responsible. It has clear responsibilyt and accountability distribution.
The same work appear differently in each view.

| # | Deliverable | Backlog stories | WBS module | Covered in WBS? |
|---|---|---|---|---|
| D1 | Chat interface with role-based login | 1, 5 | 1 Interface module | Yes |
| D2 | Course knowledge base and RAG pipeline | 2, 8 | 2 Data retrieval module | Partly: no package for faculty upload screen |
| D3 | AI answer service with scope and grounding checks | 1, 2, 9 | 4 AI module | Yes |
| D4 | Review queue for held replies (TA and faculty) | 6, 7 | 5 Review module | Yes |
| D5 | Escalate a doubt to a TA | 3 | 5 Review module | No package yet |
| D6 | Answer rating and feedback | 4 | 7 Feedback and complaint | Yes |
| D7 | Course scope settings for faculty | 9 | 3 Database / security module | No package yet |
| D8 | Common-doubts report for faculty | 10 | none | No package yet |
| D9 | Database, API endpoints and access rules | all | 3 Database / security module | Yes |
| D10 | Testing, deployment and monitoring | all | 6 Test and deploy, 8 Monitoring | Yes |

## Product-based WBS

![Product-based WBS](product-wbs.png)

## Process-based WBS

![Process-based WBS](process-wbs.png)

## Geographic-based WBS

![Geographic-based WBS](geographic.png)

## Role-based WBS

![Role-based WBS](rolebased.png)

### Basic COCOMO (organic mode)

This estimates the effort, duration and staff from the size of the project in terms of thousands of lines of code (KLOC).
Effort: E = a × KLOC^b (person-months).
Duration: D = c × E^d (months). Staff = E ÷ D.

| Module | Size (KLOC) |
|---|---|
| 1 Interface module | 1.5 |
| 2 Data retrieval module | 1.0 |
| 3 Database management / security module | 0.8 |
| 4 AI module | 1.2 |
| 5 Review module | 1.5 |
| 6 Test and deploy module | 0.5 |
| 7 Feedback and complaint | 0.6 |
| 8 Monitoring and security | 0.4 |
| **Total** | **7.5** |

Assumed size for our project: **7.5 KLOC**

$$E = 2.4 \times (\text{KLOC})^{1.05} = 2.4 \times 7.5^{1.05} \approx 19.9 \text{ person-months}$$

$$D = 2.5 \times E^{0.38} = 2.5 \times 19.9^{0.38} \approx 7.8 \text{ months}$$

$$\text{Staff} = \frac{E}{D} = \frac{19.9}{7.8} \approx 2.6 \text{ people}$$

$$\text{Cost} = E \times \text{rate} = 19.9 \times 60{,}000 \approx ₹11.9 \text{ lakh}$$

Assumed rate: ₹60,000 per person-month.

### Three-point (PERT) estimates

Each task gets an optimistic (O), most likely (M) and pessimistic (P) duration in which they can completed showcasing best case, average case and worst case scenario.
\(O\) (Optimistic): Best-case duration (everything goes smoothly). 
\(M\) (Most Likely): Normal duration under realistic conditions. 
\(P\) (Pessimistic): Worst-case duration (major roadblocks occur).
Expected time Te = (O + 4M + P) ÷ 6. The most likely value gets weight 4 because it is the most probable outcome..
Standard deviation σ = (P − O) ÷ 6, since the O-to-P range is treated as about six standard deviations. A bigger gap between O and P means there are changes of huge delays due to some reason which in turn increases the uncertainity of the overall project.

$$T_e = \frac{O + 4M + P}{6}, \qquad \sigma = \frac{P - O}{6}$$

| ID | Work package | O | M | P | Te (days) | σ |
|---|---|---|---|---|---|---|
| 1.1 | Student login | 1 | 2 | 4 | 2.2 | 0.5 |
| 1.2 | Faculty login | 1 | 2 | 3 | 2.0 | 0.3 |
| 1.3 | UI / frontend | 6 | 10 | 18 | 10.7 | 2.0 |
| 2.1 | Retrieving modules and syllabus | 3 | 5 | 10 | 5.5 | 1.2 |
| 2.2 | RAG embedding pipeline | 4 | 7 | 14 | 7.7 | 1.7 |
| 3.1 | Data-retrieval API endpoints | 2 | 4 | 8 | 4.3 | 1.0 |
| 3.2 | Access management rules | 2 | 3 | 6 | 3.3 | 0.7 |
| 4.1 | Open-weight model | 3 | 5 | 12 | 5.8 | 1.5 |
| 4.2 | Guard-railing AI outputs | 5 | 8 | 16 | 8.8 | 1.8 |
| 4.3 | API for RAG interaction | 2 | 4 | 8 | 4.3 | 1.0 |
| 5.1 | Faculty review panel | 3 | 5 | 9 | 5.3 | 1.0 |
| 5.2 | Admin / developer reviewing panel | 2 | 4 | 7 | 4.2 | 0.8 |
| 5.3 | Feedback review panel | 2 | 3 | 6 | 3.3 | 0.7 |
| 5.4 | Complaint review / solution panel | 2 | 4 | 7 | 4.2 | 0.8 |
| 6.1 | UI testing | 2 | 3 | 6 | 3.3 | 0.7 |
| 6.2 | AI output testing | 3 | 5 | 10 | 5.5 | 1.2 |
| 6.3 | Security testing | 2 | 3 | 6 | 3.3 | 0.7 |
| 6.4 | Deploy pipeline | 2 | 4 | 8 | 4.3 | 1.0 |
| 6.5 | Version control | 1 | 1 | 2 | 1.2 | 0.2 |
| 7.1 | Student feedback endpoint | 1 | 2 | 4 | 2.2 | 0.5 |
| 7.2 | Faculty feedback endpoint | 1 | 2 | 4 | 2.2 | 0.5 |
| 7.3 | Complaint endpoint | 1 | 2 | 4 | 2.2 | 0.5 |
| 8.1 | Server monitoring | 1 | 3 | 5 | 3.0 | 0.7 |
| 8.2 | Database monitoring | 1 | 2 | 4 | 2.2 | 0.5 |
| | **Total** | | | | **101.0** | |

Total Te = 101 task-days ≈ 5.1 person-months at 20 working days per month, against 19.9 person-months from COCOMO.

Why They Differ (Even When Comparing Effort to Effort)

| **Factor** | **COCOMO** | **PERT** |
| :--- | :--- | :--- |
| **Basis of Estimate** | **Code size (KLOC)** and historical regression formulas. | **Task breakdown** using Optimistic (O), Most Likely (M), and Pessimistic (P) times. |
| **Granularity** | Macro-level (looks at the whole system at once). | Micro-level (sums up individual tasks/modules). |
| **Overhead** | Automatically bakes in standard communication, testing, and management overhead. | Only includes overhead if you explicitly added tasks or buffers for it. |


## Gantt Chart
(I included the XML file since i couldn't get the .pod file)
![Product-based WBS](Ganttchart.png)

## Repository

**Link:** https://github.com/matrixton02/ai-doubt-forum

**Tag:** docs/exp2/exp2-project-wbs.md

## AI-use declaration

**Tool:** Claude (Anthropic).  
**Asked:** Descriptions,help with PERT, GanttChart.  
**Accepted:** Descriptions, PERT,GanttChart (few points)  
**Corrected:** Re-wrote/choose sepcific descriptions and points to be used.

# Viva Preparation: Experiments 2

### 1. State the 100% rule. Why does it matter?
 
**Short answer:** The child elements of every WBS node must together cover 100% of that node's work, with nothing missing and nothing extra.
 
- It prevents forgotten work, which leads to underestimated cost and time.
- It prevents duplicated or out-of-scope work, which leads to wasted effort and scope creep.
- It makes the estimates add up, since the parent's effort is the sum of its children's.
 
### 2. What makes a good work package?
 
- It has a clear deliverable and a measurable acceptance criterion.
- It has one owner.
- It is small enough to estimate and track, about 8 to 80 hours.
- It has few and clear dependencies, and does not overlap with other packages.
- It sits at the lowest level of the WBS and has an outline number (such as 4.2).
 
### 3. When would a geographic WBS be more useful than a product WBS?
 
**Short answer:** When the work is split across locations and the main management problem is coordinating the teams there.
 
- Distributed or offshore teams in different cities or time zones.
- Responsibility, cost, local regulations or vendors differ by site.
- *Example:* a Vellore team on backend and AI and a Chennai team on interface and testing, plus the cloud for deployment.
- A product WBS is better when the work is organised around system components and the team is in one place.
 
### 4. What are the three modes of COCOMO and how do they differ?
 
| Mode | Project type | a | b | c | d |
|---|---|---|---|---|---|
| Organic | Small team, familiar problem, flexible requirements | 2.4 | 1.05 | 2.5 | 0.38 |
| Semi-detached | Medium size, mixed experience | 3.0 | 1.12 | 2.5 | 0.35 |
| Embedded | Tight hardware, software or regulatory constraints | 3.6 | 1.20 | 2.5 | 0.32 |
 
- Effort E = a × KLOC^b, duration D = c × E^d, staff = E ÷ D.
- For the same size, embedded needs the most effort and organic the least.
- *Our project:* organic mode, since it is a small team building a familiar kind of web application.
 
### 5. Why does PERT weight the most likely value by 4?
 
**Short answer:** The most likely value is the most probable outcome, so it should count most, while the optimistic and pessimistic values still shift the estimate.
 
- Te = (O + 4M + P) ÷ 6. The weights 1, 4 and 1 add up to 6.
- It approximates the mean of a beta distribution, where the mode is the most likely value and the range is about six standard deviations.
- If P is much larger than M, the estimate rises above M, which builds in a buffer.
- *Example:* a risky package such as 4.2 Guard-railing AI outputs has a wide O to P gap, so its Te is pulled above its most likely value.
 
### 6. What is the critical path, and what happens if a task on it slips?
 
**Short answer:** The critical path is the longest chain of dependent tasks, and it sets the shortest possible project duration. If a task on it slips, the whole project finishes late by the same amount.
 
- Critical tasks have zero slack (float). Tasks off the path have some float.
- A slip on the path moves the finish date unless the team shortens later tasks, adds resources or overlaps tasks.
- A slip off the path only matters once it uses up the float.
- *Our project:* give the critical path from your ProjectLibre file, and explain what happens if one of its tasks, such as 4.2, takes longer.
 
### 7. What is the difference between effort and duration?
 
**Short answer:** Effort is how much work there is (person-hours or person-months), while duration is the calendar time from start to finish.
 
- Effort 20 person-months with 4 people does not simply mean 5 months, because of dependencies and communication overhead.
- Adding people can shorten duration only up to a point (Brooks's law: adding people to a late project can make it later).
- *Our project:* quote your COCOMO effort and duration, and the PERT total, and say why they differ.