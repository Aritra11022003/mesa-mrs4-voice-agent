# One-pager: Airtel internet support voice agent

**Agent:** Airtel Internet Support (Bolna agent ID 6b9ed637-7728-4136-8535-124cdb824fb4)
**Use case:** inbound internet and mobile data support for Airtel customers. The agent verifies the caller, checks for an outage, runs a line test, offers a self-fix, and raises a ticket only after a clear yes. It hands off to a human when needed.

## What it does

1. Verifies the caller with mobile number and last 4 digits of the account (verify_account).
2. Checks the caller's area for an outage with the pincode (check_outage). If there is an outage, it gives the cause and fix time.
3. Runs a line test (run_line_test) and reads out the fault and the self-fix step.
4. If the problem remains: gives a 2-line summary, waits for a clear yes, then raises a ticket (raise_ticket) and reads the ticket number back slowly.
5. Transfers to a human (+91 7319400877) on request, after two failed verifications, or after two tool failures.

## Tools

| Tool | Endpoint | Used for |
|---|---|---|
| verify_account | GET /telecom/accounts | Verify caller, return plan and data left |
| check_outage | GET /telecom/outages | Outage in pincode area |
| run_line_test | POST /telecom/line-test | Fault and self-fix |
| raise_ticket | POST /telecom/tickets | Ticket after clear yes; also the backend call for notify |
| Transfer Call | SIP or phone | Human handoff |

API base: https://api-production-ace1b4c4.up.railway.app/v1. The sandbox key is in the tool JSON as a bearer token and is not recorded in this repo.

## Results so far (chat test, 23 Dec)

- 12 scenarios run; 11 pass in chat, 1 failed and was fixed (repeated last-4 question).
- Live call tested: verification, then transfer to a human (execution 9228d00e, 23 Dec, recording in docs/).
- Not yet tested: latency, speech on repeat calls (spoken-digit fix), and the error paths.
- Full log: docs/test-log.md. Eval set: docs/eval-set.md.

## Risks and guardrails

- **Acts before a clear yes:** ticket only after two confirmations (summary, then yes).
- **Invents data or reads IDs too fast:** the prompt says never to invent data, and to read the ticket ID one character at a time.
- **Failed or slow tool calls:** a fixed line ("Sorry, I can't check that right now") and a transfer after two failures.

## Pilot

Proposed 4-week pilot on one Airtel support queue. Metric: share of internet calls resolved without a human, and cost per call against a human agent. Go/no-go is set in the pitch deck.
