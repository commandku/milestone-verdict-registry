# Submission Notes

## Title

Milestone Verdict Registry

## Author

Built by gracetyn.

## Category

Intelligent Contract

## One line summary

A consensus verified registry that checks a grant or bounty milestone
against one public evidence page and stores the delivery verdict as a
public receipt.

## Problem

Milestone reviews often depend on one reviewer reading one link. Screenshots
can be cropped, pages can look finished without proving delivery, and later
auditors cannot see why a milestone was accepted. A normal smart contract
cannot fetch evidence and judge delivery language by itself.

## What it does

A reviewer submits one milestone statement and one public HTTPS evidence
URL. GenLayer validators independently fetch the page and ask an LLM whether
the milestone is delivered, partially delivered, or not delivered.
Validators must agree on the verdict. The contract stores a JSON receipt with
the milestone, evidence URL, verdict, evidence note, and submitter.

## Why this fits GenLayer

The hard part is shared agreement on what web evidence actually proves. That
is exactly the trust problem GenLayer is built for. The contract uses live
web data, LLM judgment, and validator consensus, then reduces the result to
a small verdict field that validators can compare.

## How to use

1. Deploy `milestone_verdict_registry.py` on GenLayer Studio Next, chain
   61997. The constructor takes no arguments.
2. Call `get_count()`. A fresh contract should return `0`.
3. Call `submit_milestone(milestone, evidence_url)` with the example below.
4. Wait for the transaction to finalize.
5. Call `get_record(0)` or `get_latest()` and read the JSON receipt.

## Example input

```text
milestone: Publish short complete contract snippets for common GenLayer patterns.
evidence_url: https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets.md
```

## Expected output

Verdict `DELIVERED`, with a short evidence note grounded in the opening
sentence and snippet sections of the source page. Evidence wording can vary.
The verdict is the consensus field.

## Validation

- Python syntax checked locally with `py_compile`.
- API names checked against official GenLayer docs and the GenVM v0.4
  migration guide.
- Live deployment and receipt evidence are recorded in the README after the
  Studio Next test.

## Known limits

- One evidence page per receipt.
- Login walls, paywalls, and heavy JavaScript pages may not fetch useful
  text.
- The contract verifies what the selected evidence page shows, not whether
  that page is ultimately truthful.
- Points only. No token, payout, or reward is promised.
