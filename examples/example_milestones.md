# Example Milestones

Use these after deployment to check the verdict paths. Each example uses one
public HTTPS evidence page and one milestone statement.

## Delivered

```text
milestone: Publish short complete contract snippets for common GenLayer patterns.
evidence_url: https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets.md
expected verdict: DELIVERED
```

## Not delivered

```text
milestone: Ship a public mobile app for GenLayer builders.
evidence_url: https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets.md
expected verdict: NOT_DELIVERED
```

The snippets page does not show a mobile app release, so the contract should
refuse to mark the milestone delivered.

## Partially delivered

Pick a milestone with two clear parts where the evidence page proves only one
part. Record the proven part and the missing part in your test notes before
submitting.

## Reading receipts back

```text
get_count()
get_record(0)
get_latest()
```

Receipts are JSON strings with the milestone, evidence URL, verdict, short
evidence note, submitter, and record id.
