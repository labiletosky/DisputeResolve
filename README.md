# DisputeResolve

DisputeResolve is a GenLayer intelligent contract for resolving disputes from online evidence and natural-language rules.

## What it does

DisputeResolve takes:
- an evidence URL
- dispute rules
- a claimant note

It then:
- fetches the page using live web data
- evaluates the evidence against the dispute rules
- returns:
  - approved or rejected
  - score from 0 to 10
  - short reason

## Why this fits GenLayer

This project is a GenLayer-native dispute resolution use case.

It combines:
- live web data
- AI evaluation
- validator consensus

This makes it suitable for checking whether online evidence reasonably supports one side of a dispute under human-readable rules.

## Contract methods

### Write method
- `resolve_dispute()`

### View method
- `get_dispute_data()`

## Example test used

Evidence URL:
`https://github.com/labiletosky/bountyjudge`

Dispute rules:
`Approve only if the evidence shows a real delivered build that reasonably supports the claimant's side of the dispute.`

Claimant note:
`Claimant says the work was delivered and the evidence URL proves it.`

## Example result

- approved: true
- score: 8
- reason: The evidence page shows a real delivered build that supports the claimant.

## Files

- `disputeResolve.py` — main GenLayer contract
- `README.md` — project overview