# CampusEats: final presentation guide

**Deck:** `implementation/presentation/campus_final.pptx` (23 slides)
**Slot:** 20 minutes: slides, live demo, test results and questions.
**Team:** Labiba Ahmad (2024260), Maimoona Saboor (2024270), Qurat Ulain Ahmed (2024526)

What this guide covers:
1. Fix these before you present
2. Timing: the plan is over time
3. Slide by slide: what to say, what to point at, what they'll ask
4. Demo runbook
5. Question bank with model answers
6. Delivery: how to present and how to answer
7. Checklists: night before, one hour before, at the podium

---

## 1. Fix these before you present

| # | Where | Problem | Fix |
|---|---|---|---|
| 1 | Whole deck | The speaker-note timings add up to about **20 min 20 s** with **no time left for questions** (see section 2). | Use the shorter timings in section 2. |
| 2 | Slide 23 notes | Still says "**FILL IN** what each member built". Each of you is marked on your own technical defence. | Agree who owns which module (suggestion in section 5.10), and have each person rehearse opening their own file. |
| 3 | Slide 7 notes | Still says "Team: confirm this matches what you actually did". | Confirm it. `docs/EXPLANATION.md` §2 and `Incremental_Plan.docx` both say incremental, so it matches. Delete the reminder. |
| 4 | Slide 19 notes | Says "delete any row that is not implemented". | All 8 rows are implemented and each has a test (see section 5.7), so nothing needs deleting. Delete the reminder. |
| 5 | Slide 14 text | Says "THREE DECISIONS", but the corrected Figure 8 now has five: fulfilment, accept, rider available, **rider accepts**, **student reached**. | Change it to "Five decisions", or say "the three vendor-side decisions" out loud. |
| 6 | Slides 13 & 14 vs the submitted SRS | The deck shows the **corrected** Fig 5 and Fig 8. `Submission/SRS_Group4.pdf` now has them too, but the earlier upload had the older versions, and Figs 6, 7 and 9 are still the originals. | Prepare the answer in Q-UML-9. Don't hide it; it's a strength. |
| 7 | `docs/PRESENTATION_PREP.md` | Says 5 min of questions; the slide 1 notes say 4. It also uses an older slide numbering (13–14 for the demo). | Use this guide, or bring the two into line. |

### 1b. Where the submitted SRS disagrees with what you'll say

Examiners will probably have the **submitted** SRS PDF (`Submission/SRS_Group4.pdf`) open. In these six places it says something different from the slides, the app or this guide. Know each one so a mismatch doesn't catch you out.

| # | Topic | Submitted SRS says | What you'll say / the app does | One-line answer if challenged |
|---|---|---|---|---|
| 1 | **BR-03** | The §6.1 table row for BR-03 **repeats the cancellation rule** (the same as BR-04). The 30-minute scheduling rule appears only in TBD-04 ("Scheduled-order limits (BR-03): at least 30 minutes ahead, same day only"). | BR-03 = scheduling at least 30 min ahead, same day. | "The BR-03 row was duplicated by mistake. TBD-04 records the intended rule, and the corrected SRS fixes the row." |
| 2 | **NFR-SEC-02** | The fit criterion says every restricted access returns **HTTP 403**. | Another student's order returns **404** (slide 6 notes, Q-SEC-4). | "We tightened it: 404 doesn't confirm the order exists. The corrected SRS says so." |
| 3 | **FR-ADM-01** | The **administrator** adds an outlet *with its delivery charge*. | Only the **vendor** sets the delivery charge, and the admin can't change it (there's a test for this). | "Vendors asked to control their own charge (TBD-01 / BR-05), so we moved it to the vendor (new FR-VEN-20 in the corrected SRS)." |
| 4 | **Figures 5–9** | The earlier upload has the old Figures 5–9, and its §7.6.1 says "Delivery Staff". The updated `Submission/SRS_Group4.pdf` has the corrected Fig 5 and Fig 8 and their text; Figs 6, 7 and 9 are still the old ones. | The slides show the corrected diagrams. | See Q-UML-9. Useful: the SRS's own text for Fig 7 (§7.5.3) already says "Before each status change, the OrderService checks if the transition is allowed". The fixes make the diagram match the SRS text. |
| 5 | **Objective O5** | "Pass 90% of the tests and collect feedback from at least 10 pilot users." | The tests are at 100%, but the pilot is at 3 of 10. | "O5 is half met: the testing part is done; the pilot is still running, 3 of 10." Don't claim O5 is complete. |
| 6 | **Section numbers** | The traceability matrix is **Section 8**. Appendix C is the TBD list. | Cite them correctly. | Section 8 is the matrix; Appendix C is the TBDs; Appendix A is the survey; Appendix D is the interviews. |

**Confirmed against the SRS:**
- the counts: 79 functional requirements, 47 Must / 23 Should / 8 Could / 1 Won't, 24 NFRs, 14 business rules, 17 use cases, 12 TBDs;
- the fully dressed use cases UC-03, 11, 13 and 15;
- the three «extend» links and the "no «include»" reason (§7.2);
- the survey numbers (Q2: 14 of 15 order by phone; Q3: 9 for availability; Q4: 11 sometimes + 1 frequently = 12);
- the §2.5 priority rule;
- cash only from FEAS 3.2.

---

## 2. Timing: the plan is over time

These are the times written in the speaker notes:

| Slides | Speaker | Notes say |
|---|---|---|
| 1 Title | Labiba | 0:20 |
| 3 Problem | Labiba | 1:00 |
| 4 Scope | Labiba | 0:45 |
| 5 Functional reqs | Labiba | 1:00 |
| 6 NFRs | Maimoona | 1:00 |
| 7 SDLC model | Maimoona | 1:15 |
| 9 Use cases | Maimoona | 1:00 |
| 11 ERD | Qurat Ulain | 1:15 |
| 12 Architecture | Qurat Ulain | 1:15 |
| 13 Sequence | Qurat Ulain | 0:45 |
| 14 Activity | Qurat Ulain | 0:45 |
| 15 State machine | Qurat Ulain | 0:45 |
| 17 How it's built | Labiba | 1:00 |
| 18–19 Demo + edge cases | keyboard | 6:45 |
| 21 Test results | Maimoona | 1:00 |
| 22 Limitations | Labiba | 0:30 |
| **Total** | | **≈ 20:20, so 0 min of questions** |

The dividers (2, 8, 16, 20) also take a few seconds each. Slide 10 is a backup slide.

**Suggested timing: about 16 minutes of presenting, 4 minutes of questions.**

| Slides | Speaker | Target | How to save time |
|---|---|---|---|
| 1 | Labiba | 0:15 | Names plus one sentence. |
| 3 | Labiba | 0:45 | Say the three numbers, then the closing line. |
| 4 | Labiba | 0:30 | The four roles, then "cash only". |
| 5 | Labiba | 0:30 | One sentence only: "47 Musts are exactly one order end-to-end." |
| 6 | Maimoona | 0:45 | Explain two rows only. |
| 7 | Maimoona | 1:00 | This one is marked directly, so keep the full minute. |
| 9 | Maimoona | 0:45 | Trace the order path once. |
| 11 | Qurat Ulain | 0:45 | Orders → items, history, deliveries. |
| 12 | Qurat Ulain | 0:45 | One request, top to bottom. |
| 13–15 | Qurat Ulain | 1:30 | 30 s each; slide 15 leads straight into the demo. |
| 17 | Labiba | 0:45 | The "one function checks every status move" line. |
| 18–19 | keyboard | 6:00 | Run the edge cases inside the demo, not as a separate slide. |
| 21 | Maimoona | 0:45 | 78/78, 115/117, 1.7 s. |
| 22 | Labiba | 0:20 | "Choices, not bugs." |
| **Total** | | **≈ 15:30**, plus a few seconds for the 4 dividers | Leaves about 4 minutes for questions. |

**Rule for the room:** if the demo runs late, cut slide 22 to one sentence. Never cut slide 7 (SDLC) or slide 21 (results), because those are marked.

**Handovers:** end your last slide with the next person's name: "…and Qurat Ulain will show how that's designed." It sounds rehearsed and saves a few seconds.

---

## 3. Slide by slide

For each slide: **Say** is the one message to land, **Point at** is what to show, **Expect** is the question it invites.

### Section 01: Requirements

**Slide 1: Title** (Labiba)
- **Say:** "CampusEats puts every GIKI food outlet in one web app. Students order, vendors process, riders deliver, admins settle problems."
- Give the plan in one line: slides, live demo, results, questions.

**Slide 3: The problem** (Labiba)
- **Say:**
  - 14 of 15 order by phone;
  - 9 of 15 can't tell what's available;
  - 12 of 15 had missing items, wrong orders or payment disputes.
- Outlets miss calls at rush hour, and riders get details by word of mouth.
- **Closing line:** "There is no shared record of an order. CampusEats is that record."
- **Expect:** "15 is a small sample." → Q-REQ-1.

**Slide 4: Scope** (Labiba)
- **Say:** four roles, each seeing only its own pages. Also in scope: Sick Food, scheduled orders, refund credit.
- Left out on purpose: online payment, GIKI sign-in, the mess, a native app.
- Note: "Delivery staff" on this slide and "Rider" in the diagrams are the same role.
- **Expect:** "Why no online payment?" → Q-REQ-3.

**Slide 5: 79 functional requirements** (Labiba)
- **Say:** "The 47 Musts are exactly what one order needs, from placing it to completing it."
- Every requirement has a source (survey, interview or objective) and a test case in the traceability matrix.
- The one Won't is FR-ORD-20, online payment.
- **Don't** read the table.
- **Expect:** "What is MoSCoW?" or "What is traceability?" → Q-REQ-4 and Q-REQ-5.

**Slide 6: Measurable NFRs** (Maimoona)
- **Say:** "Each one has a fit criterion, so it can pass or fail."
- Explain two rows:
  - PERF-01: 95% of loads within 3 s; measured 1.7 s.
  - SEC-02: the wrong role or outlet gets 403. Another student's order gets **404**, so the app doesn't even confirm it exists.
- Be upfront: USE-04 is at 3 of 10 students.
- **Expect:** "Why 404 and not 403?" → Q-SEC-4. "What's a fit criterion?" → Q-REQ-6.

**Slide 7: SDLC: incremental** (Maimoona). **This slide is marked directly.**
- **Say:**
  - Step 0 was the SRS baseline.
  - Then four increments, each built and tested:
    1. ordering;
    2. the order lifecycle;
    3. complaints, refunds and admin;
    4. extras and hosting.
  - Why not waterfall: if time ran out we'd have many parts and no complete order.
  - Why not Scrum: it needs a customer every sprint; we had one round of interviews.
  - Live updates were the riskiest part, so we prototyped them first (TBD-11).
- **Expect:** the whole Q-SDLC section.

### Section 02: System design

**Slide 9: Use cases** (Maimoona)
- **Say:** 4 actors and 17 use cases. Trace Place Order → Process Order → Assign Rider → Deliver Order with the pointer.
- There are three «extend» links:
  - Schedule Order extends Place Order;
  - Apply Refund Credit extends Place Order;
  - Report Failed Delivery extends Deliver Order.
- **Expect:** "Why no «include»?" → Q-UML-2.

**Slide 10: Class diagram** (backup; show only if asked)
- **Say:** 16 classes with the same multiplicities as the ERD. An order owns its items and status changes. Each order has at most one complaint and one review; each complaint has at most one refund.
- **Expect:** "The class diagram has User subclasses but the ERD has one users table. Why?" → Q-UML-5.

**Slide 11: ERD** (Qurat Ulain)
- **Say:** 12 tables. Follow `orders` to `order_items`, `order_status_history` and `deliveries`.
- `order_items` copies the name and price at order time, so later menu changes don't alter old orders.
- `order_status_history` has one row per change: a full audit trail.
- **Expect:**
  - "Why one users table?" → Q-DB-1.
  - "Why is complaints.order_id unique?" → Q-DB-2.
  - "Why a composite key on credit_balances?" → Q-DB-3.

**Slide 12: Architecture** (Qurat Ulain)
- **Say:** three tiers. Follow one request: browser → Flask route → **service layer** → model → PostgreSQL, then a push notification back.
- The key design decision is the service layer: every role's action passes through the same checks.
- Live updates use SocketIO push plus a 10-second polling fallback.
- **Expect:**
  - "Why a service layer and not logic in the routes?" → Q-ARC-1.
  - "What if SocketIO fails?" → Q-ARC-3.

**Slide 13: Sequence diagram, Fig 5** (Qurat Ulain)
- **Say:** boundary → control → entity. Only `OrderService` touches the database.
- The alt box is the happy path versus "item unavailable or outlet closed".
- In code this is `place_order` in `app/services/orders.py`.
- **Expect:** "What's the difference between OrderController and OrderService?" → Q-ARC-2. "What does the async arrow mean?" → Q-UML-7.

**Slide 14: Activity diagram, Fig 8** (Qurat Ulain)
- **Say:** three swimlanes. Point at the decisions:
  - pickup or delivery;
  - accept or reject;
  - is a rider free (if not, switch to pickup);
  - does the rider accept (if not, reassign);
  - was the student reached.
- "Each action is a button in the app, and each decision is a rule in OrderService."
- **Expect:** "Activity versus sequence diagram?" → Q-UML-8.

**Slide 15: Order state machine, Fig 10** (Qurat Ulain)
- **Say:** 12 statuses and 5 final ones: Rejected, Cancelled, Completed, Delivered, Failed Delivery.
- Out for Delivery and Arrived are optional.
- **Bridge to the demo:** "This is exactly the path you're about to see."
- **Expect:** "How does the code enforce this?" → Q-CODE-1, the `TRANSITIONS` table.

### Section 03: Implementation and demo

**Slide 17: How it's built** (Labiba)
- **Say:**
  - 8 blueprints, one per feature F1–F8.
  - One service layer with one table of allowed status moves.
  - No double orders: a checkout token plus row locks.
  - Security: salted hashes, CSRF, role checks, sign-in lockout.
  - 78 tests, rerun on GitHub after every push.
- **Closing line:** "Every status change goes through one function that checks the role and the move."

**Slides 18–19: Demo and edge cases**: see section 4.

### Section 04: Testing and wrap-up

**Slide 21: Results** (Maimoona)
- **Say:** 78/78 automated tests pass. 115 of 117 SRS checklist items are done; the 2 open ones wait on the usability trial. 95% of page loads in 1.7 s against a 3 s limit.
- The TC IDs match the traceability matrix in SRS §8.
- **Expect:** "Did anything fail?" → Q-TEST-5. "Unit or integration tests?" → Q-TEST-2.

**Slide 22: Limitations** (Labiba)
- **Say:** "These are scope choices and planned work, not bugs."
  - Cash only, because online payment is a Won't.
  - Web only.
  - The usability pilot is at 3 of 10.
  - Next: AI menu suggestions, live rider GPS, a no-show flag, online payment.
- **Expect:** "How would you do the AI suggestions?" → Q-LIM-2.

**Slide 23: Questions**
- Everyone stands. See section 6 for who answers what.

---

## 4. Demo runbook (≈ 6 min)

### Setup (night before and 15 min before)
0. **Make sure the app is using PostgreSQL, not the SQLite file.** If `DATABASE_URL` isn't set, the app silently saves to `implementation/instance/campus_food.db`, and pgAdmin shows nothing. In the same PowerShell window that starts the app:
   ```powershell
   $env:DATABASE_URL = "postgresql://postgres:YOUR_PASSWORD@localhost:5432/campus_food"
   ```
   Then run `init-db` and `reset-demo` and start the app **from that window**. Check it worked: place one order, then run `select count(*) from orders;` in pgAdmin. It must not be 0.
1. `flask reset-demo` (locally, or in the Codespace) the night before. Run it again 15 minutes before if anyone has touched the data.
2. Run `python -m pytest -q` and keep the terminal showing `78 passed`.
3. Open **four private/incognito windows**, each already signed in, so the sessions don't mix:

   | Window | Role | Where it goes |
   |---|---|---|
   | 1 | Student | left half of the screen |
   | 2 | Vendor | right half |
   | 3 | Rider | second tab, right side |
   | 4 | Admin | second tab, left side |

4. The outlet you'll use is **Open, not paused**, and has an **Available rider from the same outlet** (BR-07).
5. Have pgAdmin or `psql` open on `campus_food`, with this query ready:
   ```sql
   select status, changed_at, changed_by from order_status_history
   where order_id = (select max(order_id) from orders) order by changed_at;
   ```
6. **Fallback:** if the Wi-Fi or the hosted link fails, switch to `localhost:5000` on the laptop. Say "We'll run it locally", don't apologise for long, and carry on.
7. Increase the browser zoom to 125–150% so the back row can read it.

### Script

| # | Window | Do | Say |
|---|---|---|---|
| 1 | Student | Marketplace → **Sick Food** → an outlet → add two dishes → checkout, delivery | "Delivery charge shown separately (BR-05); cash only." |
| 2 | Student | Point at subtotal, delivery charge, credit, total → **Place order** | "Order reference, status Pending." |
| 3 | Vendor | The new order appears **without reloading** → Accept with a prep time → Preparing → Ready | "That arrived over SocketIO." |
| 4 | Student | Show the status changing live | "No refresh: the student sees every change." |
| 5 | Vendor | Assign rider | "Only available riders from this outlet are listed." |
| 6 | Rider | Accept → Picked up → On my way → Handed over and paid | "Out for Delivery and Arrived are optional." |
| 7 | Student | Rate the outlet → file a complaint (missing item) | "One complaint per order, within 24 hours (BR-10)." |
| 8 | Admin | Approve the refund **as outlet credit** → show the dashboard | "Never more than was paid (BR-11)." |
| 9 | Database | Run the history query | "One row per status change: the audit trail from the ERD." |

### Edge cases to show live (choose 2–3, 45 s total)
- **Press Place order three times quickly:** only one order appears (REL-02).
- **Add an item from a second outlet:** the student is told to empty the cart first (BR-01).
- **Refund above the amount paid:** an error is shown and nothing is recorded (BR-11).
- **Schedule an order 10 minutes ahead:** refused, because it must be at least 30 minutes ahead (BR-03; in the submitted SRS this rule is in TBD-04, see section 1b).

### If something goes wrong live
- **A page doesn't update:** "The 10-second polling fallback will pick it up." Wait or press refresh, then carry on. This is the backup working, so say so.
- **An error page appears:** don't debug in front of the examiners. "That's the error handler; we'll show it from the next step." Go back and continue.
- **Signed out:** the 60-minute idle timeout (SEC-05). Sign in again. That shows a security rule working.

---

## 5. Question bank

The answers are short on purpose. Say the first sentence, give the evidence (a rule ID, a file or a test), then stop. If they want more, they'll ask.

### 5.1 Requirements (Q-REQ)

**Q-REQ-1. 15 students is a tiny sample. How can you base requirements on it?**
We agree it doesn't represent the whole campus, and the SRS says so. We used it to find problems, not to measure them. We also cross-checked against a second source: interviews with vendors and riders. When students, outlets and riders all report the same problem (missed phone orders), we treat it as real.

**Q-REQ-2. How did you gather requirements?**
- A 16-question student survey (15 responses).
- Interviews with vendors and riders (records in `Gathered_Data/`).
- The Project Scope Document's eight features F1–F8.

Every requirement names its source, for example "Survey Q13" or "R5" (rider interview 5).

**Q-REQ-3. Why no online payment when students want it?**
The feasibility study ruled out a payment gateway for this release: it needs university approval, a merchant account, and handling of card data. So FR-ORD-20 is a Won't, and payment is cash: to the rider for delivery, at the counter for pickup (BR-06). Online payment is the first item of future work.

**Q-REQ-4. What is MoSCoW?**
Must, Should, Could, Won't. The 47 Musts are the minimum for one complete order. Our rule (SRS §2.5): Should and Could are built only after every Must passes testing, and Could is dropped first if time runs short.

**Q-REQ-5. What is traceability and where is yours?**
It links each requirement forward to a use case, a module and a test case, and back to its source. Ours is the matrix in SRS Section 8. It shows that every requirement is justified and that every requirement is tested.

**Q-REQ-6. What's a fit criterion? Give one.**
It's the measurable test that decides pass or fail. For example, NFR-PERF-01: with 20 users, 95% of page loads finish in 3 s or less. We measured 1.7 s.

**Q-REQ-7. Functional vs non-functional, with an example of each.**
A functional requirement is *what* the system does: "allow a student to cancel while Pending" (FR-ORD). A non-functional requirement is *how well* it does it: "passwords stored only as salted hashes" (SEC-03).

**Q-REQ-8. What's a business rule versus a requirement?**
A business rule is a policy of the domain that holds whatever the software does. For example, BR-04: a student can cancel only while the order is Pending. Requirements then implement the rules.

**Q-REQ-9. What are the TBDs?**
Open questions with an owner and a target date, listed in Appendix C. For example: TBD-01, delivery charges from the outlet owners; TBD-11, whether live updates would work (we prototyped it); TBD-12, outlet permission.

### 5.2 SDLC (Q-SDLC)

**Q-SDLC-1. Why incremental?**
Four reasons:
1. The requirements were stable once the SRS was agreed.
2. The features split cleanly into modules (one blueprint each).
3. Every increment gave us something working and tested, which suits a fixed deadline.
4. The feasibility report itself said to build modules, prototype early and test integrations regularly.

**Q-SDLC-2. Why not waterfall?**
Waterfall shows nothing working until the end. If time ran out we'd have many half-built parts and no complete order. With increments, after increment 2 we already had an order going from Pending to Delivered.

**Q-SDLC-3. Why not Scrum/agile?**
Scrum needs a customer available every sprint to review and re-prioritise. Our customers (outlets and students) were reachable through one round of interviews and one survey. Our requirements also weren't changing, so agile's constant re-planning would have added overhead without benefit.

**Q-SDLC-4. Isn't incremental the same as agile?**
No. Agile is iterative and changes requirements as it goes. Our increments delivered a fixed, agreed set of requirements in order of priority. We planned it all upfront and delivered it in slices.

**Q-SDLC-5. Where does prototyping come in?**
Only for the riskiest part, live status updates with Flask-SocketIO (TBD-11). We built a small prototype first to prove it worked. Because it was risky, we also added 10-second polling as a fallback.

**Q-SDLC-6. How did testing fit in if final testing was in week 15?**
Each increment was tested as it was built: build, test, then the next increment. Week 15 was for the whole system and for acceptance tests. GitHub CI also reran all 78 tests after every push, so later increments couldn't break earlier ones without us knowing (regression testing).

**Q-SDLC-7. What would you do differently?**
Start the usability pilot earlier. It's the one item still open (3 of 10 students). We'd also fix the diagram review earlier, since we corrected Figures 5–9 after submitting.

### 5.3 UML (Q-UML)

**Q-UML-1. What does a use case diagram show, and what doesn't it show?**
It shows who uses the system for which goals, and the system boundary. It doesn't show order, timing or how anything works; that's what the sequence and activity diagrams are for.

**Q-UML-2. «include» vs «extend»? Why no include?**
- «include» is a step that the base use case always does, shared by several use cases.
- «extend» is optional behaviour that the base use case is complete without.

Schedule Order is optional, so it extends Place Order. The only step shared by many use cases is signing in, and that's a precondition rather than a step, so we have no «include».

**Q-UML-3. What's an actor? Is the database an actor?**
An actor is an external role that interacts with the system. Our four actors are student, vendor, rider and admin. The database is part of our system, so it's not an actor.

**Q-UML-4. What's a fully dressed use case?**
A detailed use case with preconditions, a main success scenario, alternative and exception flows, and postconditions. Ours are UC-03, UC-11, UC-13 and UC-15. For example, UC-11 4b: the student cancels before the vendor acts.

**Q-UML-5. Your class diagram has User subclasses, but the ERD has one users table. Is that inconsistent?**
No, it's the standard mapping called **single-table inheritance**. Student, Vendor and Rider share all the sign-in fields, so they're one table with a `role` column. CHECK constraints make the subclass fields required when they apply: `reg_no` for students, `outlet_id` for vendors and riders. The class diagram shows the concepts; the ERD shows how they're stored.

**Q-UML-6. What are boundary, control and entity in your sequence diagrams?**
- **Boundary:** the UI pages, where actors interact.
- **Control:** the controllers and OrderService, which coordinate and apply the rules.
- **Entity:** the stored data: Database, Order, Delivery.

This is the robustness / ECB pattern. It mirrors our MVC-plus-service architecture.

**Q-UML-7. What do the different arrows mean?**
- Solid line with a filled head: a synchronous call; the caller waits.
- Dashed line: a return.
- Open arrowhead: an asynchronous message. Notifier pushes like `new_order` are asynchronous because the request doesn't wait for the browser.
- `alt` is if/else, `opt` is if, and `loop` repeats.

**Q-UML-8. Activity diagram vs sequence diagram vs state machine?**
- **Activity:** the workflow across roles (swimlanes), meaning who does what next.
- **Sequence:** the messages between objects over time for one scenario.
- **State machine:** the life of one object, meaning which statuses an order can be in and which events move it.

They are three views of the same order process.

**Q-UML-9. The diagrams on your slides don't match the SRS you submitted.**
Yes, and that's deliberate. During review we found gaps:
- The sequence diagrams checked a status without reading the order first.
- They sent notifications even when a check failed.
- They never verified that the rider was assigned to the order.
- They were missing the rider accept/decline branch, even though FR-DEL-04/05 require it.

We corrected the diagrams to match the requirements and the code. The originals and the fixes are both in the repo, with a change log (`Fixed_Diagrams/CHANGES.md`).

**Q-UML-10. What's a swimlane? A fork/join? A guard?**
- **Swimlane:** groups the actions done by one role.
- **Fork/join:** splits the flow into parallel branches and waits for them. Figure 9 forks so the vendor and the admin both receive the complaint at once.
- **Guard:** the condition in [brackets] on a flow, for example `[no rider]`.

**Q-UML-11. Component vs deployment diagram?**
- **Component (Fig 13):** the software parts and their interfaces: feature modules, auth, notification service, data access.
- **Deployment (Fig 14):** where those parts run. A team laptop runs Flask on port 5000 and PostgreSQL `campus_food` on port 5432, and browsers connect over campus Wi-Fi.

### 5.4 Database / ERD (Q-DB)

**Q-DB-1. Why one users table for four roles?**
All roles share the same sign-in fields: email, password hash, phone, active flag. One table means one sign-in query and one place for security. Role-specific rules are CHECK constraints: `reg_no` is required for students, and `outlet_id` is required for vendors and riders.

**Q-DB-2. Why is complaints.order_id unique?**
BR-10 allows one complaint per order. Putting it in the database means the rule holds even if the app has a bug. The same reasoning applies to reviews (one per order, BR-14) and refunds (one per complaint).

**Q-DB-3. Why does credit_balances have a composite key?**
Refund credit can only be spent at the outlet that gave it (BR-11). So a balance belongs to a (student, outlet) pair, and that pair is the primary key.

**Q-DB-4. Why copy item_name and unit_price into order_items?**
So that changing or removing a menu item never alters past orders. It's a snapshot of what was bought, at what price.

**Q-DB-5. Why can there be many deliveries per order?**
A rider can decline, and then the vendor assigns another rider. Each attempt is a row, so we keep the history of who was asked.

**Q-DB-6. What normal form is it in?**
3NF. Every non-key column depends on the key, the whole key, and nothing but the key. The copied name and price in `order_items` are a deliberate historical snapshot, not redundancy, because they record a value at a point in time.

**Q-DB-7. How is the ERD enforced if some rules span tables?**
- Single-table rules are CHECK, UNIQUE and NOT NULL constraints in PostgreSQL.
- Cross-table rules are enforced in the service layer. For example: refund ≤ amount paid; a complaint within 24 hours of the final status; a rider from the same outlet.

**Q-DB-8. Does the code match the ERD?**
Yes. The same 12 tables are SQLAlchemy models in `app/models.py`. A few extra columns support features added later: dish photo, special price, checkout token, timestamps. They're listed in the corrected SRS.

### 5.5 Architecture (Q-ARC)

**Q-ARC-1. Why a service layer?**
So that every rule lives in **one** place. A vendor's button, a rider's button and an admin action all call the same functions in `app/services/orders.py`. A rule such as "only the assigned rider can mark Delivered" can't be bypassed by a different page. It also lets the tests exercise the rules directly.

**Q-ARC-2. Controller vs service?**
- The **controller** (a Flask route) handles the web request: reading the form, sign-in, which page to show.
- The **service** holds the business rules and talks to the database.

Keeping them apart gives high cohesion and low coupling.

**Q-ARC-3. What if SocketIO / the live connection fails?**
Two layers:
1. SocketIO pushes changes immediately.
2. `app.js` also asks the server every 10 seconds (`setInterval(check, 10000)`) whether anything changed.

So the worst case is a 10-second delay, still within PERF-03's 15-second polling limit. A failed push never breaks the request itself (`notify.py`).

**Q-ARC-4. Why Flask and not Django?**
Flask is small and explicit, so we chose our own structure (blueprints plus a service layer) and learned each part. Django's built-in admin and ORM are powerful but hide a lot. For a 3-person course project with a clear design, Flask let the code mirror our diagrams.

**Q-ARC-5. Why PostgreSQL?**
- Real transactions and row-level locking (`SELECT … FOR UPDATE`), which we rely on for concurrent orders.
- CHECK constraints.
- It's free and runs on the team laptop.

**Q-ARC-6. Why three tiers / MVC and not microservices?**
One small team, one campus, and low traffic. Microservices would add network calls, deployment and data-consistency problems with no benefit at this scale. A modular monolith (8 blueprints) gives us the separation without the cost.

**Q-ARC-7. How is it deployed?**
For the course: `python run.py` on the team laptop. There's also a production-style Docker setup (Gunicorn + PostgreSQL, `docker-compose.yml`) and optional hosting through a Codespace or Render (`render.yaml`).

### 5.6 Code (Q-CODE): each person should be able to open these

**Q-CODE-1. Show me how a status change is controlled.**
Open `app/services/orders.py`. `TRANSITIONS` (line ~30) maps every allowed `(from, to)` move to the **one role** that may make it, for example `(PENDING, CANCELLED): "student"`. `_transition()` refuses any move not in the table, and any move by the wrong role. It also writes a row to `order_status_history`.

**Q-CODE-2. What stops two orders when "Place order" is pressed three times?**
Each checkout page carries a one-time **checkout token**. `place_order` first calls `order_for_token`: if this token already created an order, it returns that order instead of creating another. Saving is one transaction, so two parallel requests can't both win. The test is `test_repeat_place_order_creates_one_order` (REL-02).

**Q-CODE-3. What if the student cancels at the same moment the vendor accepts?**
Both `cancel_order` and `accept_order` start with `lock_order()`, which is `SELECT … FOR UPDATE` on the order row. The second request waits for the first to commit, then reloads the order and sees the new status. So:
- If the cancel wins, accept is refused with "The student cancelled this order before it was accepted".
- If the accept wins, the cancel is refused because Accepted → Cancelled isn't in `TRANSITIONS` (BR-04).

The test is `test_vendor_cannot_accept_cancelled_order`.

**Q-CODE-4. What if an item sells out or the outlet pauses during checkout?**
`place_order` locks the outlet row, then re-checks that the outlet is Open and every item is still available before saving. If either check fails, nothing is saved and the student is told. The tests are `test_order_refused_if_item_became_unavailable` and `test_order_refused_if_outlet_paused`.

**Q-CODE-5. What if the vendor changes the delivery charge while I'm checking out?**
The checkout form carries the charge the student saw (`charge_seen`). If it differs from the current charge, the order is stopped and the new total is shown. The student is never billed an amount they didn't see.

**Q-CODE-6. How do you limit a rider to 5 deliveries?**
`MAX_ACTIVE_DELIVERIES = 5` (BR-08). It's checked in `respond_to_delivery` and `advance_delivery`. The test is `test_rider_limited_to_five_active_deliveries`.

**Q-CODE-7. How do you know the rider really waited 10 minutes and called twice (BR-09)?**
Be honest here: **the system can't verify a phone call.** `report_failure` refuses the report unless the rider confirms both steps and gives a reason. (BR-09 in full also says the outlet holds the food for 30 minutes for collection and no delivery charge applies; TBD-03.) That confirmation is stored with the order history, so there's an accountable record. Verifying calls automatically would need telephony integration, which is out of scope.

**Q-CODE-8. How does refund credit work?**
The admin approves a refund as credit, which goes into `credit_balances` for that (student, outlet). At the next checkout at that outlet the student can apply it, never more than the total. If that order is cancelled, the credit is returned (`_return_credit`).

### 5.7 Security (Q-SEC)

**Q-SEC-1. How are passwords stored?**
As salted hashes using Werkzeug's `generate_password_hash` (scrypt). The same password gives different hashes, and plain text is never stored (SEC-03). Sign-in locks after 5 failures in 15 minutes, per email and per IP (`throttle.py`).

**Q-SEC-2. How do you stop a vendor seeing another outlet's orders?**
Two checks:
1. `role_required("vendor")` on the page (`app/security.py`).
2. Every service function checks `order.outlet_id == vendor.outlet_id` (`_vendor_order`).

The result is HTTP 403. The test is `test_vendor_and_rider_limited_to_own_outlet`.

**Q-SEC-3. What is CSRF and how do you stop it?**
Cross-site request forgery is another website making your browser submit a form to our site while you're signed in. Every form carries a secret token that the other site can't know, and requests without it are rejected.

**Q-SEC-4. Why does another student's order give 404 rather than 403? Your SRS says 403.**
A 403 confirms the order exists, which leaks information. A 404 reveals nothing. Order references are short, so this stops anyone probing for them. The submitted SRS said 403 for everything; we tightened it during implementation and updated the corrected SRS.

**Q-SEC-5. What other protections are there?**
- A 60-minute idle timeout.
- HttpOnly and SameSite cookies.
- Security headers: CSP and X-Frame-Options DENY.
- Server-side validation of every form (`validation.py`).
- `safe_next` blocks redirects to other sites.
- Uploaded photos are re-encoded as fresh JPEGs with random names, size-limited and stripped of metadata.
- Errors are logged without passwords.

**Q-SEC-6. Can a student register as a vendor?**
No. BR-13: students self-register, but only an admin creates vendor and rider accounts, and the registration form has no role field. Registration also requires a `@giki.edu.pk` email.

### 5.8 Testing (Q-TEST)

**Q-TEST-1. How did you test?**
- **Automated:** 78 pytest tests, all passing, run on SQLite and on PostgreSQL 16 by GitHub CI after every push.
- **Measured:** PERF-01 at 1.7 s and PERF-02 at 0.07 s, with 20 sessions.
- **Manual:**
  - live update timing;
  - restart recovery;
  - setup from the README;
  - three browsers including iPhone Safari;
  - a second laptop.
- **Usability:** a 10-student trial, 3 done.

**Q-TEST-2. Unit, integration or system tests?**
Mostly **integration and system tests**: each test drives the app through its routes like a user would, against a fresh database, and checks the result. `conftest.py` builds a small world (two outlets, one account per role) for every test. The manual checks and the usability pilot are acceptance testing.

**Q-TEST-3. Black box or white box?**
Mostly black box. Tests are written from the SRS (what should happen), not from the code. Some, like the illegal-transitions test, are informed by the code structure, for example by walking the `TRANSITIONS` table.

**Q-TEST-4. Verification vs validation?**
- **Verification:** did we build it right? Our 78 tests check the app against the SRS.
- **Validation:** did we build the right thing? The survey, the interviews and the usability pilot with real students.

**Q-TEST-5. Did any tests fail? What did you change?**
Have one real example ready from your own increment, for instance a race or a rule you tightened after a failing test. A real failure you fixed is a stronger answer than "nothing failed". If you have none, say: "The edge-case tests were written first for the business rules, so failures showed up as we built each increment and were fixed before merging. CI blocks a push that breaks them."

**Q-TEST-6. Do passing tests mean there are no bugs?**
No. They show the app behaves as the SRS says in the cases we wrote. Our own test report says so. Also, the speed tests ran on one laptop with 20 users, not under real campus load.

**Q-TEST-7. How did you test performance?**
For PERF-01: 20 signed-in sessions made 200 page loads, and 95% finished within 1.7 s against a 3 s target. For PERF-02: 20 orders at once, all saved, the slowest reference in 0.07 s. Limitation: one laptop and the development server.

### 5.9 Limitations and future (Q-LIM)

**Q-LIM-1. What's not done? Did you meet all your objectives?**
- O1–O4 are met. O5 is half met: tests pass at 100% against a 90% target, but the pilot is at 3 of the 10 users it requires.
- The usability pilot (3 of 10).
- Outlet and GIKI sign-off (TBD-12).

The rest are scope choices: cash only, web only, no live rider location.

**Q-LIM-2. How would AI suggestions work?**
Start simple and explainable: recommend from the student's own order history (most-ordered items at outlets that are open now), plus "popular today" from order counts. Collaborative filtering only once there's enough data. It needs no new personal data beyond what we store.

**Q-LIM-3. Would it scale to the whole campus?**
The design would; the current deployment wouldn't. We'd move PostgreSQL to a hosted server, run Gunicorn with several workers, and use a message queue so SocketIO works across workers. We'd also load-test properly, beyond the 20 users we tested on one laptop.

**Q-LIM-4. What happens to a student who never collects (a no-show)?**
Today the order ends as Failed Delivery with the reason recorded. Next, we'd add a no-show flag so vendors see a warning on that student's future orders.

### 5.10 Team (Q-TEAM)

**Q-TEAM-1. Who did what?** Fill this in and agree it before the presentation. Each person must be able to open their own files.

Suggested split, based on who presents what (change it to match reality):

| Member | Presents | Should own in the code |
|---|---|---|
| Labiba | Problem, scope, requirements, build, limitations | ? e.g. auth, ordering, `place_order` |
| Maimoona | NFRs, SDLC, use cases, testing | ? e.g. tests, security, complaints |
| Qurat Ulain | ERD, architecture, sequence/activity/state | ? e.g. models, vendor/rider services, notify |

**Q-TEAM-2. How did you work together?**
One GitHub repo, with CI running the tests on every push. Features were split by blueprint. The SRS traceability matrix was the shared checklist (`docs/SRS_CHECKLIST.md`).

---

## 6. Delivery

### How to present
- **Talk to the examiners, not the screen.** Glance at the slide, then turn back.
- **One message per slide.** Use the "Say" line from section 3. Never read a table aloud; say what it *means*.
- **Use the pointer.** On every diagram, trace one path ("Place Order → Process Order → Assign Rider → Deliver Order"). Moving your hand is what makes a diagram readable from the back row.
- **Use numbers and IDs.** "12 of 15", "1.7 seconds", "BR-04". They sound like evidence and let examiners check you.
- **Slow down on slide 7 and slide 21.** Those are marked directly.
- **Speak in short sentences.** If you lose your place, the "Say" line is your restart point.
- **When you're not speaking:** stand still, face the audience, and be ready to drive the demo or take a question in your area.

### How to answer questions
1. **Listen to the whole question.** Pause for a second; it looks thoughtful, not stuck.
2. **Answer in the first sentence.** "Yes. One table, because…", not a story that builds up to the point.
3. **Give one piece of evidence:** a rule ID, a file, a test or a measurement.
4. **Stop.** Don't volunteer weaknesses you weren't asked about.
5. **If you don't know:** "I'm not sure. What I do know is X." Or pass it on: "Qurat Ulain built that part, she'll answer." Never make something up; examiners can open the code.
6. **If they point out a mistake:** agree, explain, and say what you'd change. "You're right, that diagram didn't check the rider. We fixed it in the corrected Figure 7." Defending something wrong costs more than admitting it.
7. **If asked to show code:** open it yourself. Know the path and roughly the line (see Q-CODE). Zoom the editor to 150%.

**Who answers what by default:**

| Area | Lead |
|---|---|
| Problem, scope, requirements, limitations | Labiba |
| NFRs, SDLC, use cases, testing | Maimoona |
| ERD, architecture, sequence, activity, state | Qurat Ulain |
| Code questions | Whoever built that module |

### Rehearsal plan
1. **Full run with a timer.** Finish presenting by about 16:00. Cut until you do.
2. **Demo run three times**, including once with the Wi-Fi off (localhost fallback) and once where someone triple-clicks Place order.
3. **Q&A drill.** Each person picks 10 questions from section 5 that are *not* in their own area and fires them at the others. The answerer gets 20 seconds.
4. **Code tour.** Each person opens their own module and explains one function out loud in under a minute.

---

## 7. Checklists

### Night before
- [ ] `flask reset-demo`
- [ ] `python -m pytest -q` shows `78 passed`
- [ ] Slide 23 notes: who-built-what filled in
- [ ] Slide 7 and slide 19 reminder notes deleted
- [ ] Slide 14: "three decisions" fixed
- [ ] Laptop charged; charger and HDMI/USB-C adapter packed
- [ ] The deck also saved as PDF on a USB stick
- [ ] Full timed run done (≤ 16 min)

### One hour before
- [ ] App running; hosted link and `localhost:5000` both tested
- [ ] Four private windows signed in: student, vendor, rider, admin
- [ ] Outlet Open; an Available rider from the same outlet
- [ ] pgAdmin/psql open with the history query ready
- [ ] Browser zoom at 125–150%; notifications and chat apps closed
- [ ] VS Code open on `app/services/orders.py` at `TRANSITIONS`

### At the podium
- [ ] Presenter view on (notes visible to you only)
- [ ] Timer visible to one team member, who signals at 7:30 (you should be starting slide 17) and 14:15 (you should be starting slide 21)
