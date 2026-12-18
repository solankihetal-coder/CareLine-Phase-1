# Task 02 — Sitemap and Task Flows

**CareLine Phase 1 · Week 03 · Sanjeevani Family Clinics**

[Screen map in FigJam](https://www.figma.com/board/lJcueuapzKKWnxcyILb0nw/CareLine-Phase-1?node-id=60-560) · [Task flows in FigJam](https://www.figma.com/board/lJcueuapzKKWnxcyILb0nw/CareLine-Phase-1?node-id=60-564) · [Research synthesis](./Task-01-Research-Synthesis.md)

## Screen map

The patient starts at **H Home**. A reminder can open a specific visit directly. Staff start at **D1 Doctor’s day list**. The codes below match FigJam. Recovery messages appear within the listed screens.

| Area | Screens |
| --- | --- |
| Book | **B1** Clinic, doctor & time · **B2** Patient & contact · **B3** Review booking · **B4** Booking confirmed |
| Reschedule | **S1** Choose a new time · **S2** Review change · **S3** New time confirmed |
| Cancel | **C1** Review cancellation · **C2** Cancellation confirmed |
| Arrive | **A1** Check in · **A2** Join as walk-in · **A3** Queue & wait |
| Reception | **D1** Doctor’s day list · **D2** Phone booking · **D3** Arrival & walk-in · **D4** Delay update |
| Shared access and recovery | **H** Home · **M** Appointment details · **X** Check request status · **F** Find appointment · **T** Contact clinic |

## Four patient journeys

### 1. Book

Choose a visit for yourself or a family member. Check the time again before confirming.

**H** Home → **B1** Clinic, doctor & time → **B2** Patient & contact → **B3** Review booking → **B4** Booking confirmed

| At | What happens | Where the patient goes |
| --- | --- | --- |
| B1 | No slots | B1 · Change day or doctor |
| B2 | Wrong number | B2 · Correct and verify |
| B3 | Slot taken or wrong time | B1 · Pick another time |

### 2. Reschedule

Open Change from the reminder to go straight to S1. Keep the original slot until the new one is confirmed.

**H** Home → **M** Appointment details → **S1** Choose a new time → **S2** Review change → **S3** New time confirmed

| At | What happens | Where the patient goes |
| --- | --- | --- |
| M | Wrong appointment | F · Find the right one |
| S1 | No alternative | M · Keep original time |
| S2 | New slot taken | S1 · Choose again |

### 3. Cancel

Open Cancel from the reminder to review the exact visit. Only the final confirmation releases the slot.

**H** Home → **M** Appointment details → **C1** Review cancellation → **C2** Cancellation confirmed

| At | What happens | Where the patient goes |
| --- | --- | --- |
| M | Already cancelled | C2 · Show existing status |
| C1 | Wrong visit or keep it | M · Leave unchanged |

### 4. Arrive

Reception marks arrival in one action. Walk-ins join the same queue while the doctor is in.

**H** Home → **M** Appointment details → **A1** Check in → **A3** Queue & wait

| At | What happens | Where the patient goes |
| --- | --- | --- |
| M | No booking found | F · Retry or ask reception |
| A1 | Over 15 minutes late | A2 · Join as walk-in → A3 |
| A3 | Doctor delayed | A3 · Refresh wait estimate |

## Decisions at each step

- **B1** shows clinic, doctor and time together. Offer up to 14 days ahead using the clinic’s actual sessions. Monday to Saturday hours are 8 am–1 pm and 5–9 pm. Only show Sunday mornings for confirmed locations. Use 10 minutes for a general physician and 15 for paediatrics or gynaecology.
- **B2** identifies who will attend and the contact number. A caregiver can book for a relative. Remind families that children under 12 must be accompanied. Do not ask for a reason for the visit.
- **B3** shows the selected patient, clinic, doctor, date and time before submission. Identify free follow-ups within seven days of a paid visit to the same doctor. If a booking already exists, open **M** to review it. If another patient took the slot, return to **B1** without losing entered details.
- **B4** shows a reference, visit details and how to check in. Propose a reminder 24 hours before the visit, or use the confirmation for shorter notice. Offer direct Change and Cancel actions. A reminder opens **S1** or **C1** in one tap. Test SMS or WhatsApp according to patient preference.
- **S2** compares the current and proposed times. Only release the original slot after the replacement succeeds. **S3** shows which time is active and replaces the earlier reminder.
- **C1** identifies the visit before cancellation. **C2** confirms the slot was released and future reminders stopped. A repeated request shows the existing result.
- **A1** matches the booking at reception. **D3** marks arrival or adds a walk-in in one action. A patient exactly 15 minutes late retains the slot. More than 15 minutes late means **A2**, with an explanation before joining as a walk-in. Accept walk-ins while the doctor is in.
- **A3** shows the token, people ahead, estimated wait range and last update. Proposed rule for testing: call the earliest due checked-in booking first. Otherwise call the earliest waiting walk-in. Explain that due bookings can change the estimate. Ask the client how to prevent long waits for walk-ins when booked slots run continuously.

## Shared recovery

| Situation | Response | Destination |
| --- | --- | --- |
| Incorrect contact number or visit reference | Retry without exposing another patient’s details. If still unmatched, offer reception help. | F → M or T |
| Network lost before submission | Preserve entries, reconnect and review before submitting. | B3, S2, C1 or A1 |
| Network lost after submission | Check the request once connected. Show the confirmed outcome, retry only after a confirmed failure, or contact the clinic if unresolved. | X → B4, S3, C2, A3 or T |
| Duplicate check-in | Show the existing token without creating another queue entry. | A3 |
| Doctor delayed | Staff update the delay once. Refresh the queue for waiting patients and notify patients on the way with revised timing. | D4 → A3 or M |

## Reception day list

**D1** groups visits by doctor with Booked, Arrived, Being seen, Done and Not come states. Keep cancellations separate. Staff can book by phone through **D2**, mark arrivals or add walk-ins through **D3**, and update delays through **D4**. Each action returns to the same doctor’s list. Keep core actions usable with one hand.

## Proposed enhancement — Optional booking help

**[Q16](../Week-01/02-client-clarifications.md#q16--optional-ai-assisted-booking) · Client approval pending.** The current sitemap, flows and prototype remain unchanged. [Interview evidence and test plan](./Task-01-Research-Synthesis.md#research-opportunity--guided-booking)

If approved, test a dismissible **Help me book** option on Home and B1–B3 using fictional data.

- Offer one step at a time in Hindi or English. Let patients exit without losing their selections or switch to phone support through T.
- Use verified clinic information. Refer uncertain availability to reception and give no medical advice.
- Keep names and phone numbers in the booking form and out of the conversation. Only the patient can confirm a booking, change or cancellation.
- Keep all four tasks available without AI. Check that patients can exit assistance and identify their confirmed visit on B4.

An AI-first service across the full appointment journey remains a separate option for future evaluation.

## Research and review

| Evidence | Design response to test |
| --- | --- |
| [P02-Q02](../Week-02/Task-03-Interview-Notes.md#p02) and [P03-Q09](../Week-02/Task-03-Interview-Notes.md#p03) | Show availability before asking for patient details. Keep phone help available. |
| [P04-Q04](../Week-02/Task-03-Interview-Notes.md#p04) | Let people move a visit without cancelling first. |
| [P04-Q06](../Week-02/Task-03-Interview-Notes.md#p04), [R01-Q09](../Week-02/Task-03-Interview-Notes.md#r01) and [R02-Q11](../Week-02/Task-03-Interview-Notes.md#r02) | Pair a visible token with an estimated range. Ask patients to explain their place and wait in their own words. |

**Client decisions pending** · Confirm the queue order, wait display, follow-up placement, account requirement and no-show policy. Phone-based access without a mandatory account is a proposal. No penalty is assumed.

**Wireframe handoff** · Use Hindi and English, one-handed mobile controls, 44-point minimum touch targets, at least 4.5:1 text contrast and text labels alongside colour. Use synthetic examples only.

**Requirements covered** · BRD v1.0 §§7.3–7.6, 10–11, 15 and A.4. These flows are proposed designs awaiting usability testing.
