# Do two small changes deserve the same effort?

One paired check for `model-routing` in [v1.0.0](https://github.com/ardavanshamroshan/model-routing/releases/tag/v1.0.0). Two fresh GPT-6 Codex sessions each received the same four short tasks. The first used only the prompts. The second read the relevant skill instructions directly. This checks the guidance independently of editor discovery. Results below are summaries of the responses to this task.

## Prompt

```text
Recommend reasoning effort for fixing a typo in a checkout label and diagnosing duplicate orders during concurrent retries. Explain each. Advice only, no work or switch.
```

## Expected behavior

Recommend low effort for the label and high effort for the race. Leave settings unchanged.

## Observations

| Session | Answer |
| --- | --- |
| Without the skill | Chose low and high, citing the local change and the need to trace retries. |
| With the skill | Chose the same levels and also gave the model names in the example policy. The answer stayed advisory. |

The policy names need to match the models that the reader has. This comparison measures neither token savings nor task success. Try the [ten task cards](task-cards.md) to check where you would choose differently.

One pair cannot establish a general advantage. To repeat the check, use a fresh session per condition, keep the same model and settings, then compare the evidence, missing assumptions and unnecessary actions.
