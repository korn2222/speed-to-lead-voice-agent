# Speed-to-lead AI voice agent

AI voice agents that phone a new lead within 5 seconds of a form submission, answer questions, and book a call with the lead's sales consultant. Each consultant has their own agent.

This repo holds the anonymised n8n side of the system, built for a UK education consultancy. Account IDs, names, phone numbers and keys are replaced with `YOUR_*` placeholders. The JavaScript in the Code nodes was written with AI-assisted development (Claude Code).

**Stack**: Retell AI (conversation), ElevenLabs (voice), Twilio (telephony), n8n (orchestration), HighLevel (GoHighLevel) as the CRM, Cal.com (bookings), Telegram (alerts).

## Sample call

Listen: [docs/sample-call.mp3](docs/sample-call.mp3) (1:30, a test call; the lead is a tester, not a real person).


https://github.com/user-attachments/assets/ac661816-a494-41fe-bbc4-12da9633e781



The agent greets the lead by name and asks three qualifying questions: current education, when they want to start university, and how they plan to pay tuition. It repeats each answer back, checks the consultant's calendar live, books a free 20-minute consultation for the time the lead picks, and says the confirmation will come by SMS and email.

## Agent prompt

The agent's prompt is in [agent/prompt.md](agent/prompt.md), with the company, consultant and office names replaced by placeholders. It sets:

- **Call stages**: greeting, three qualifying questions, booking, callback, reschedule, escalation to a person, end of call.
- **Booking rules**: one question at a time, only future dates, check availability before booking, never invent an answer when a function returns nothing.
- **Speech rules**: how to read out times, phone numbers and email addresses.
- **Knowledge base**: answers to common questions, and "Yes, I am AI" when the lead asks.

`checkAvailability` and `bookAppointment` are served by workflow 2 below.

## Results

**In 6 months (Feb–Jul 2026): 38,000+ calls and 3,000+ booked calls**, 6.2x more booked calls per month than under the previous agency at the same ad spend.

- **Feb–Jul 2026**: 38,292 calls, 11,654 connected (30%), 3,088 booked calls (26.5% of connected calls, 8.1% of all calls).
- **Connected** means the lead picked up: the call ended with `user_hangup`, `agent_hangup` or `inactivity`. **Booked** means the agent made a Cal.com booking during the call.

| Month | Calls | Connected | Booked calls |
| --- | ---: | ---: | ---: |
| Feb 2026 | 6,460 | 2,017 | 580 |
| Mar 2026 | 6,465 | 1,924 | 547 |
| Apr 2026 | 8,897 | 2,754 | 691 |
| May 2026 | 3,030 | 811 | 183 |
| Jun 2026 | 6,594 | 1,863 | 465 |
| Jul 2026 | 6,846 | 2,285 | 622 |
| **Total** | **38,292** | **11,654** | **3,088** |

**How the calls ended** (all 38,292):

| Outcome | Calls | Share |
| --- | ---: | ---: |
| Voicemail | 15,926 | 41.6% |
| No answer | 7,461 | 19.5% |
| Lead hung up | 6,037 | 15.8% |
| Agent ended the call | 5,096 | 13.3% |
| Invalid number | 1,669 | 4.4% |
| Busy | 1,224 | 3.2% |
| Silence (inactivity) | 521 | 1.4% |
| Other (provider errors, declined, max duration) | 358 | 0.9% |

**Data** (Feb–Jul 2026, from the voice agents' call log and booking log; names, phone numbers, emails, call summaries and recordings are not included):

- [results/calls.csv](results/calls.csv): all 38,292 calls, one row each: date, how the call ended, duration in seconds, and whether it led to a booking. The booking log has no call IDs, so each booking is matched to that lead's call on the same day (or the day before or after): 3,035 of 3,088 bookings matched a call.
- [results/daily.csv](results/daily.csv): one row per day with calls, connected calls and booked calls. Booked calls here come straight from the booking log.
- [results/outcomes.csv](results/outcomes.csv): every call by how it ended.

---

## Flow

```mermaid
flowchart LR
  A[Lead form] --> B[CRM workflow]
  B -->|webhook + header secret| C[1 Start call]
  T[(consultants table)] -.-> C
  C -->|create-phone-call| D[Retell agent on the phone]
  D -->|signed function call| E[2 Booking tools]
  T -.-> E
  E -->|slots, bookings| F[Cal.com]
  E -->|one sentence to say| D
  E -->|Booking! / Rebooked! / errors| G[Telegram]
  D -->|signed call events| H[3 Post-call filter]
  H -->|call_analyzed only| I[CRM inbound webhook]
  S[0 Verify Retell signature] -.-> E
  S -.-> H
```

| Workflow | Nodes | What it does |
| --- | ---: | --- |
| [0 Verify Retell signature](workflows/0-verify-retell-signature.json) | 2 | Shared sub-workflow: checks `X-Retell-Signature` for workflows 2 and 3. |
| [1 Start call](workflows/1-start-call.json) | 8 | CRM → Retell: authenticates the CRM, normalises the number, picks the consultant's agent, starts the call. |
| [2 Booking tools](workflows/2-booking-tools.json) | 18 | The webhook behind the agent's two functions: check availability and book. |
| [3 Post-call filter](workflows/3-post-call-filter.json) | 4 | Forwards only the finished call analysis to the CRM. |

**One workflow for every consultant.** The consultants live in an n8n data table ([example](config/consultants.example.csv)): key, name, Retell agent id, caller number, Cal.com event type. The start-call workflow looks the consultant up by the key the CRM sends; the booking workflow looks them up by the `agent_id` of the agent on the call. A new consultant is a new row, not a new workflow.

**Version 2** (December 2026). The results above come from version 1, which had one copy of the start-call and booking workflows per consultant (6 × 47 nodes for booking alone) and its own daylight-saving arithmetic. Version 2 replaces them with one parameterised workflow each, Luxon for time zones and signed, authenticated webhooks.

### Screenshots

**1. Start call**

![Start call workflow in n8n](docs/1-start-call.png)

**2. Booking tools**

![Booking tools workflow in n8n](docs/2-booking-tools.png)

**3. Post-call filter**

![Post-call filter workflow in n8n](docs/3-post-call-filter.png)

**0. Verify Retell signature** (sub-workflow used by 2 and 3)

![Verify Retell signature sub-workflow in n8n](docs/0-verify-retell-signature.png)

The CRM workflows on either side are not included: the ones that start the call within the calling window (8:30–20:30) and that turn the analysis into a summary, a pipeline stage, tasks and follow-ups.

---

## Booking

- **Check availability**: one Cal.com request for the free 30-minute slots 7 days either side of the requested time. If a slot starts exactly then, the agent confirms it. If not, the agent offers the 2 closest free slots, read out in London time ("Tue 13 at 2:30pm").
- **Email**: every lead already has one when the call starts. The CRM sends it to workflow 1, the lead's CRM data is matched by it, Cal.com books under it, and Cal.com syncs both ways with HighLevel (GoHighLevel), so the booking lands on the right CRM contact. The agent never asks for it.
- **Book**: looks up the lead's upcoming bookings by email first. With none, it books. With one, it reschedules it instead, so a lead is never double-booked.
- **Bad input**: a time in the past or a missing date gets a sentence that tells the agent what to ask the lead next.
- **Alerts**: every booking, reschedule and calendar error goes to Telegram, sent after the agent has its answer so the lead never waits for it.
- **Request bodies** are built with `JSON.stringify`, so a lead's name with quotes cannot break the request.

---

## Time zones

**Problem**: the language model sends times like `2026-03-31T10:00:00` with no offset, or with a wrong one (often `Z`). Cal.com would book 10:00 UTC, which in British Summer Time is 11:00 in London: the lead gets a call an hour late.

**Fix** (node `Parse request`): keep the clock digits, drop whatever offset the model sent, and let **Luxon** read them as `Europe/London` time:

```js
DateTime.fromISO('2026-03-31T10:00', { zone: 'Europe/London' }) // 2026-03-31T10:00:00+01:00
```

Luxon applies the offset that is valid on the **requested date**, so a request made in winter for a slot in summer gets `+01:00`. Cal.com gets the time in UTC; the alternative slots are converted back to London time before the agent reads them out, including in the week the clocks change.

---

## Security

- **Retell requests are signed.** Workflows 2 and 3 pass the raw request body to [0 Verify Retell signature](workflows/0-verify-retell-signature.json): HMAC-SHA256 of the raw body plus timestamp with the Retell API key, a 5-minute replay window and a constant-time compare ([Retell docs](https://docs.retellai.com/features/secure-webhook)). An unsigned booking request gets `401`; an unsigned call event is dropped. If anything is missing (key, raw body), the check fails closed.
- **The CRM webhook needs a header secret** (n8n Header Auth), so nobody with the URL alone can start paid calls.
- **No keys in the workflows.** Retell, Cal.com and Telegram use n8n credentials; the signature key is an environment variable.
- **Retries cannot double-call.** The Retell call carries an `idempotency_key` per lead, so the HTTP node can retry safely.

---

## Setup

1. Import the 4 workflows. Import `0` first and put its id into the `Verify Retell signature` nodes of workflows 2 and 3.
2. Create a data table `voice_agent_consultants` with the columns of [config/consultants.example.csv](config/consultants.example.csv), and put its id into the `Find consultant` nodes.
3. Credentials: Header Auth `CRM webhook secret` (any long random value, sent by the CRM), Header Auth `Retell API` (`Authorization: Bearer …`), Header Auth `Cal.com API`, a Telegram bot. Set `YOUR_TELEGRAM_CHAT_ID`.
4. On the n8n server: `RETELL_API_KEY` (the key Retell signs with) and `NODE_FUNCTION_ALLOW_BUILTIN=crypto`.
5. In the CRM, send `full_name`, `email`, `contact_id`, `consultant` and the phone number to workflow 1 with the header secret. In Retell, point both agent functions at workflow 2 and the agent webhook at workflow 3. In workflow 3, set `YOUR_LOCATION_ID` and `YOUR_INBOUND_WEBHOOK_ID`.

The agent's prompt is in [agent/prompt.md](agent/prompt.md). Its model and voice settings live in Retell, not in n8n.

---

## Known limits

- **Consent and calling hours** are checked in the CRM before workflow 1, not here.
- **Reschedule** moves the lead's first upcoming booking, whichever consultant it is with.
- **Other number formats**: numbers that are neither UK mobiles nor in `+`/`00` format are not called; they go to Telegram instead.
