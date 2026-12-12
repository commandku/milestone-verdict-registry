# Milestone Verdict Registry

Built by gracetyn.

A small GenLayer Intelligent Contract that turns a grant or bounty milestone
review into a consensus verified receipt.

A reviewer submits one milestone statement and one public HTTPS evidence
page. GenLayer validators independently fetch the evidence and use an LLM
to decide whether the milestone is delivered, partially delivered, or not
delivered. The accepted result is stored on chain with the milestone,
evidence URL, short evidence note, and submitter address.

Grant programs, bounty boards, and builder communities often review
milestones from links and screenshots. One reviewer can be biased, rushed,
or fooled by a page that only looks finished. Milestone Verdict Registry
puts the delivery judgment under GenLayer validator consensus and keeps the
receipt public for later audit.

## Contract

File: `milestone_verdict_registry.py`

Target: GenLayer Studio Next, chain 61997, GenVM v0.4.0.

The header pins the current v0.4 Python runner and must stay exactly two
lines:

```python
# v0.4.0
# { "Depends": "py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0" }
```

## Methods

### `submit_milestone(milestone, evidence_url)`

Write method. Checks one milestone against one HTTPS evidence page and
stores a receipt. Returns the new record ID, starting from 0.

Inputs:

- `milestone`: 1 to 500 characters.
- `evidence_url`: public HTTPS URL, 1 to 500 characters.

The page text sent to the LLM is capped at 6000 characters. The stored
evidence note is capped at 280 characters.

### `get_record(record_id)`

View method. Returns the JSON receipt for one record ID, or an empty string
when the ID does not exist.

### `get_count()`

View method. Returns how many receipts have been stored.

### `get_latest()`

View method. Returns the newest JSON receipt, or an empty string before the
first submission.

## Verdicts

- `DELIVERED`: the evidence page clearly shows the whole milestone is done.
- `PARTIALLY_DELIVERED`: some real part is shown, but the whole milestone
  is not proven.
- `NOT_DELIVERED`: the evidence page does not show delivery.

Validators compare only the verdict field. Evidence wording may differ
between LLMs, so it is stored from the accepted leader result but is not
required to match word for word.

## Live testnet deployment

Deployed on GenLayer Studio Next, chain 61997.

- Contract: `0x2411dC37eeD3fA6a8F9c6cC3D5d5f4B1c2E38A4f`
- Explorer: https://explorer-studio-next.genlayer.com/address/0x2411dC37eeD3fA6a8F9c6cC3D5d5f4B1c2E38A4f
- Deploy transaction: `0xb6d67847e55d3104543b1a920d155290eed731122b493e081eb7d6501b9fd058`, finalized.
- First milestone attempt: `0x41b51b781dc44aba3ab0ad195b093cb407a7f7b699d2f4ce016891dea2f164d0`, finalized as undetermined after
  validators failed to reach consensus, so no receipt was stored.
- Retry transaction: `0x21e358b14140533cd6977e7e8e8f829e77d6f9813c0558de62b77926a67a9736`, finalized, verdict `DELIVERED`.
- Read back after the retry: `get_count()` returned `1`, and
  `get_record(0)` matched `get_latest()`.

## Example

Input:

```text
milestone: Publish short complete contract snippets for common GenLayer patterns.
evidence_url: https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets.md
```

Expected verdict: `DELIVERED`, because the page opens by saying it collects
short complete contracts for patterns that come up in almost every GenLayer
project, then shows the snippets.

A weak evidence page should not be forced into a delivered verdict. For
example, a milestone about shipping a mobile app checked against a general
documentation page should return `NOT_DELIVERED`.

## Safety notes

- The milestone and fetched page are treated as untrusted data.
- Instructions inside the page are explicitly ignored.
- Only HTTPS evidence sources are accepted.
- Milestone, URL, page, and evidence sizes are capped.
- The LLM must return one of three verdicts. Anything else is rejected.
- Validators rerun the fetch and judgment themselves.
- Storage writes happen after consensus, outside the nondeterministic block.

## Limits

- One evidence page per receipt. This keeps the first version small and
  auditable.
- Pages that need login, heavy JavaScript rendering, or a paywall may return
  little useful text and should produce `NOT_DELIVERED` or fail fetch.
- The contract checks what the chosen evidence page shows. It does not prove
  that the page itself is truthful or that off chain work happened.
- This is a testnet builder contract. It holds no funds and makes no token
  or reward promise.

## Official references used

- GenLayer Code Snippets, pass web content to an LLM:
  https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets
- GenLayer Calling LLMs:
  https://docs.genlayer.com/developers/intelligent-contracts/features/calling-llms
- GenLayer Equivalence Principle:
  https://docs.genlayer.com/developers/intelligent-contracts/equivalence-principle
- GenVM v0.4 migration guide:
  https://sdk.genlayer.com/v0.6.0-rc12/executors/v0.4/python-sdk/migration-guide.html
