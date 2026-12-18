# Task 01 — Research Synthesis

**CareLine Phase 1 · Week 03 · Sanjeevani Family Clinics**

Patients described two different needs when choosing a time. [P02-Q02](../Week-02/Task-03-Interview-Notes.md#p02) valued checking slots independently. [P03-Q09](../Week-02/Task-03-Interview-Notes.md#p03) found it difficult to choose among online options. Once patients arrive, a visible token could help them judge their wait and reduce repeated questions at reception ([P04-Q06](../Week-02/Task-03-Interview-Notes.md#p04) · [R01-Q08](../Week-02/Task-03-Interview-Notes.md#r01) · [R02-Q14](../Week-02/Task-03-Interview-Notes.md#r02)).

**Working problem statement**  
How can patients choose and change a confirmed appointment, then understand their place in a shared queue when the doctor is delayed?

## Affinity map

[Open the editable affinity map](https://www.figma.com/board/lJcueuapzKKWnxcyILb0nw/CareLine-Phase-1?node-id=57-320)

Each observation summarises one response from the [six interviews](../Week-02/Task-03-Interview-Notes.md). Select a code to open the participant’s note. Q identifies the original question. The interviews took place before the client documents arrived.

| Theme | Evidence from the interviews |
| --- | --- |
| Choosing a slot | [P01-Q02](../Week-02/Task-03-Interview-Notes.md#p01) A phone booking can take longer.<br>[P02-Q02](../Week-02/Task-03-Interview-Notes.md#p02) Online slots avoid waiting for a call to be answered.<br>[P03-Q09](../Week-02/Task-03-Interview-Notes.md#p03) Too many online options make the next step unclear. |
| Confirmation | [P04-Q02](../Week-02/Task-03-Interview-Notes.md#p04) Doctor availability and time can be unclear.<br>[P01-Q10](../Week-02/Task-03-Interview-Notes.md#p01) Keep confirmation and reminders together.<br>[P03-Q08](../Week-02/Task-03-Interview-Notes.md#p03) Make booking easy to understand. |
| Changing plans | [P02-Q09](../Week-02/Task-03-Interview-Notes.md#p02) A changed time can disrupt work.<br>[P03-Q05](../Week-02/Task-03-Interview-Notes.md#p03) Unexpected work can prevent a visit.<br>[P04-Q04](../Week-02/Task-03-Interview-Notes.md#p04) A date change can mean cancelling and rebooking. |
| Queue visibility | [P04-Q06](../Week-02/Task-03-Interview-Notes.md#p04) A token display helped estimate the wait.<br>[R01-Q09](../Week-02/Task-03-Interview-Notes.md#r01) Some patients fear missing their turn.<br>[R01-Q08](../Week-02/Task-03-Interview-Notes.md#r01) Repeated queue questions interrupt other duties. |
| Doctor delays | [R02-Q11](../Week-02/Task-03-Interview-Notes.md#r02) Consultations make wait estimates uncertain.<br>[R02-Q12](../Week-02/Task-03-Interview-Notes.md#r02) Calls and registrations overlap during delays.<br>[R02-Q14](../Week-02/Task-03-Interview-Notes.md#r02) Let patients check their token and wait independently. |

## Register context

The [four-week totals](../Week-01/03-WEEK_DATA/Week_data.md#1-main-counts) cover 19 October to 14 November 2026, rows 2–9,249. Of 9,248 entries, 5,259 were bookings and 3,989 were walk-ins. Both groups need a place in the queue design. The register records 1,156 no-shows and 197 cancellations. The [337 blank statuses](../Week-02/register_study/Register_Study.md#5-findings-from-raw-data) remain unclassified. These counts do not explain individual reasons for missing visits.

## Personas

Each profile follows one participant’s account. Other perspectives remain visible in the affinity map. The design questions below are proposals for testing.

### Patient — Booking around work

[Open the P02 persona page](https://www.figma.com/board/lJcueuapzKKWnxcyILb0nw/CareLine-Phase-1?node-id=57-388) · [P02 interview](../Week-02/Task-03-Interview-Notes.md#p02)

| Aspect | Interview evidence | Source |
| --- | --- | --- |
| Goal | Check available times without waiting for reception to answer. | [P02-Q02](../Week-02/Task-03-Interview-Notes.md#p02) |
| Usual approach | Usually calls the hospital to book, even though viewing slots online saves time. | [P02-Q01](../Week-02/Task-03-Interview-Notes.md#p02) · [P02-Q02](../Week-02/Task-03-Interview-Notes.md#p02) |
| Constraint | Changes to appointment times can mean rearranging work or other plans. | [P02-Q09](../Week-02/Task-03-Interview-Notes.md#p02) |
| When plans change | Calls the hospital to let staff know about a cancellation. | [P02-Q05](../Week-02/Task-03-Interview-Notes.md#p02) |

**Test question** — Can the patient change a time and tell which booking is still active?

### Receptionist — Keeping the queue moving

[Open the R02 persona page](https://www.figma.com/board/lJcueuapzKKWnxcyILb0nw/CareLine-Phase-1?node-id=57-401) · [R02 interview](../Week-02/Task-03-Interview-Notes.md#r02)

| Aspect | Interview evidence | Source |
| --- | --- | --- |
| Goal | Give patients a way to check their token and estimated wait independently. | [R02-Q14](../Week-02/Task-03-Interview-Notes.md#r02) |
| Usual approach | Checks the current token and asks the doctor’s assistant before estimating a wait. | [R02-Q11](../Week-02/Task-03-Interview-Notes.md#r02) |
| Constraint | Consultation lengths and emergencies make exact times difficult to predict. | [R02-Q11](../Week-02/Task-03-Interview-Notes.md#r02) |
| During delays | Handles registrations, phone calls and patient questions at the same time. | [R02-Q12](../Week-02/Task-03-Interview-Notes.md#r02) |

**Test question** — Can staff update a delay once and see what waiting patients will be told?

## Patient journey

[Open the journey map](https://www.figma.com/board/lJcueuapzKKWnxcyILb0nw/CareLine-Phase-1?node-id=57-414)

This map combines experiences across participants. Changing plans is an optional step. The final column contains ideas to test with first-time users.

| Stage | Patient action | Friction and evidence | Interview source | Idea to test |
| --- | --- | --- | --- | --- |
| Find a time | Compare available slots. | Online choices can be confusing, even when self-service saves time. | [P03-Q09](../Week-02/Task-03-Interview-Notes.md#p03) · [P02-Q02](../Week-02/Task-03-Interview-Notes.md#p02) | Show the next available times and offer phone help. |
| Confirm | Check the doctor and time. | A patient may still be unsure whether the doctor is available. | [P04-Q02](../Week-02/Task-03-Interview-Notes.md#p04) | Show the doctor, date, time and booking status together. |
| Change plans | Move or cancel a visit. | Work can interrupt a visit. Changing dates can require cancelling and starting again. | [P03-Q05](../Week-02/Task-03-Interview-Notes.md#p03) · [P04-Q04](../Week-02/Task-03-Interview-Notes.md#p04) | Offer a date change that preserves the original slot until confirmed. |
| Arrive | Find a place in the queue. | Patients ask who is ahead. A visible token helped one patient estimate the wait. | [R01-Q08](../Week-02/Task-03-Interview-Notes.md#r01) · [P04-Q06](../Week-02/Task-03-Interview-Notes.md#p04) | Explain how booked arrivals and walk-ins enter the shared queue. |
| Wait | Check progress during delays. | Patients fear missing their turn. Staff cannot always predict an exact time. | [R01-Q09](../Week-02/Task-03-Interview-Notes.md#r01) · [R02-Q11](../Week-02/Task-03-Interview-Notes.md#r02) | Show the current token, a wait range and when it was updated. |

## Research opportunity — Guided booking

P03 suggested an AI assistant that asks for booking details one step at a time (P03-Q08). The same participant found phone booking easier because reception staff guided the conversation, while too many online options made the next step unclear (P03-Q09).

One suggestion gives us a reason to test guidance. It cannot establish wider demand for AI or explain the low adoption of the 2024 app.

If the client approves [Q16](../Week-01/02-client-clarifications.md#q16--optional-ai-assisted-booking), compare plain instructions with optional AI guidance on the same booking task using sample data. Record completion without staff help, errors, requests for help and whether participants can explain which visit they booked.

## Decisions still open

- Ask the client how booked patients and walk-ins should be ordered when they arrive together. Confirm what reception should tell patients when the doctor is late.
- Test whether a first-time visitor can explain who goes next and estimate the wait after seeing the queue once.
- Ask for feedback or usage data from the 2024 app. The interviews suggest possible barriers, but use of that app was never established for these participants.
