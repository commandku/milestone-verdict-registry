# Architecture

Milestone Verdict Registry is intentionally small. The contract does one
job: turn a milestone plus public evidence into a consensus checked delivery
verdict receipt.

## Flow

1. A reviewer calls `submit_milestone(milestone, evidence_url)`.
2. The contract validates length and requires an HTTPS evidence source.
3. The leader validator fetches the evidence page and asks an LLM for a
   verdict and a short evidence note.
4. Other validators repeat the fetch and judgment independently.
5. Validators only need to agree on the verdict field, which keeps the
   consensus surface small and comparable.
6. The accepted receipt is stored in a JSON records string with a u256 count.

## Why the verdict is the consensus field

Evidence wording naturally varies between LLM runs. Forcing exact evidence
text agreement would make honest validators disagree. The verdict is the
decision that matters, so the contract compares only that field and stores
the leader evidence note as supporting context.

## Safety choices

- Milestone and page text are treated as untrusted data in the prompt.
- Instructions inside the milestone or page are explicitly ignored.
- Only three verdict values are accepted.
- Page text and evidence length are capped.
- The contract holds no funds and has no admin role.

## Known limits

- One evidence page per receipt.
- Login walls, paywalls, and heavy JavaScript pages may not fetch useful
  text.
- The contract verifies what the selected evidence page shows. It does not
  prove that the page itself is truthful.
