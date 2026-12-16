# Fixed diagrams: what changed

Only **Fig 5** and **Fig 8** are used in the SRS (`SRS_Group4.docx`) and copied into the main folders (`Sequence_Diagrams/`, `Activity_Diag/`). Fig 6, Fig 7, Fig 9 and the ERD there are still the originals.

## Sequence diagrams (`Sequence_Diagrams/`, sources + PNGs)

**Fig 5: Student places an order**
- `payment` replaced by `scheduledFor, useCredit`. These are now passed all the way to `OrderService`, so `orders.scheduled_for` and `orders.credit_applied` can be filled (payment is cash-only in Release 1.0).
- Availability check now includes the scheduled time (BR-03) and "not paused".
- New `opt useCredit`: get credit balance, then `calcTotal(...)` before the Order is created.
- Error message is now a general `reason`, not always `unavailableItem`.

**Fig 6: Vendor accepts and assigns a rider**
- Section 2: `getOrder` is called before `isAllowed(o.status, status)`. The update and notify now sit inside `alt ok / else not ok`, so no notification is sent when the update fails.
- Switch to pickup: reads the order and recalculates `total` with delivery charge 0. It sends `notifyFulfilmentChanged(pickup)` instead of treating "pickup" as a status.
- **New section 4: rider accepts or declines** (FR-DEL-04/05, UC 2a). On decline the vendor is notified and repeats step 3. This adds `:DeliveryController` and the `Rider` actor.

**Fig 7: Rider delivers**
- Each step now calls `getOrder` and checks `d.isAssignedTo(riderId) and isAllowed(o.status, X)`. The hardcoded `isAllowed(Ready, ...)` is removed.
- Each step has `alt ok / else not ok`.
- Picked Up also marks the delivery accepted (FR-DEL-06).
- The failure reason is written to `deliveries.failure_reason`, matching the ERD.

**All three (Fig 5, 6, 7): activation bars**
- `:OrderService`'s activation bar now ends at its last reply (`return reference` / `return ok`). Before, it ran to the bottom of the `alt` box, so the service looked busy during notifications and UI replies it takes no part in.
- In each `else not ok` branch, a short bar covers only `return error(...)`.

## Activity diagrams (`Activity_Diag/`, StarUML `.mdj` only)

**Fig 8: Order flow**
- Lane renamed from "Delivery Staff" to **"Rider"**.
- New action **"Accept or decline delivery"** and decision **"accepts?"** between "Assign rider" and "Pickup order". `[declined - reassign]` loops back to "rider available?".
- Reject guard is now `[rejected, reason given]`.

**Fig 9: Complaint flow**
- New action **"Start review - status Under Review, inform student"** between "Open" and the review.
- "Review a Complaint order and Response" is renamed to **"Review complaint and vendor response (if any)"**. The vendor response is optional, so no join bar is needed.
- Refund guard is now `[refund approved, amount <= paid (BR-11)]`.

PNGs were exported from StarUML (File → Export Diagram As → PNG). StarUML's command-line export stamps "UNREGISTERED" across the image, so export from the app.

## ERD (`ERD/erd.dbml`)
- Note on `users.is_available`: it applies to riders only.
- Notes on `orders.credit_applied` and `orders.total` give the formula, and say the total is recalculated on switch to pickup.
- Note on `deliveries.failure_reason`: required when the order status is Failed Delivery (BR-09).
- Tables and relationships are unchanged, so the image only needs re-exporting from dbdiagram.io:
  1. Paste the new DBML.
  2. Drag `credit_balances` / `reviews` apart until the plain line between them disappears. It is a routing artifact, not a real relationship.
  3. Export the PNG.

## SRS text (`SRS_Group4.docx`)
- **7.5.1 (Fig 5):** scheduled time and credit instead of payment details; the BR-02/BR-03 checks; the optional credit step and total; errors show the reason.
- **7.6.1 (Fig 8):** third swimlane is Rider; adds rejection with a reason and the rider accepting or declining.
