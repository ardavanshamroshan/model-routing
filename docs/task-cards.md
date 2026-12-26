# How much reasoning does a checkout change need?

Two fixes can each take one line. The decision depends on how much evidence you need to choose the right line. For each task, cover the last two columns, choose a level and state one fact that could change your mind.

| Task | Suggested effort | Deciding detail |
| --- | --- | --- |
| Correct a typo in a supplied button label | Low | Exact text and one target |
| Change a local spacing token to a specified value | Low | One visual check |
| Update a link to a known documentation URL | Low | One destination |
| Require a delivery field in the form and API | Medium | Validation and errors must agree |
| Update a discount label and its feature tests | Medium | Coordinate the UI and assertions |
| “Improve checkout” | Medium for scoping | Ask which outcome matters before implementation |
| “Make this page faster” | Medium for measurement | Establish the slow path before choosing an optimization |
| Trace duplicate orders after concurrent retries | High | Multiple writes may interleave |
| Preserve outstanding payments across a schema migration | High | Rollback and partial failure need analysis |
| Diagnose an intermittent mismatch between a cart total and a receipt | High | Multiple owners of pricing and rounding may disagree |

## Try a pair

```text
$model-routing
Compare fixing a checkout typo with diagnosing duplicate orders during
concurrent retries. Give the effort and deciding detail for each. Advice only.
```

For a real evaluation record your editor, available models, recommendation, your own choice and the reason for disagreement. These cards are suggested decisions. They contain no measurements of cost, latency or accuracy.
