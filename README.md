<div align="center">
  <img src=".github/readme/banner.png" alt="Model Routing" width="100%">
</div>

<p align="center"><a href="#demo">Demo</a> · <a href="#installation">Install</a> · <a href="#usage">Usage</a> · <a href="#limitations">Limitations</a> · <a href="README.fa.md" lang="fa" dir="rtl">معرفی فارسی</a></p>

# Model Routing

I wanted a way to decide how much reasoning a task deserves before starting it. A typo and a duplicate order may both take one line to fix. Only the second requires understanding how concurrent requests interact.

A Codex skill and optional Cursor rule that recommend a model and reasoning effort for a task. You choose the setting in your editor. The recommendation follows a [fixed policy](model-routing/SKILL.md) and cannot check live prices.

## Try two tasks

After [installation](#installation), run these prompts separately in Codex.

```text
$model-routing Recommend settings for correcting a typo in one view. No edits.
```

```text
$model-routing Recommend settings for investigating duplicate orders
after two concurrent retries. No edits.
```

Expect low effort for the typo and high effort for the retry investigation. Compare the reasons given for each. If the host asks for approval, your response records a preference. Use the model selector to apply it.

## Demo

![Model routing workflow in Codex](assets/model-routing-demo.gif)

| Example request | Suggested effort | Reason |
| --- | --- | --- |
| Fix a typo in a single view | Low | The change is local and easy to check. |
| Add a required field and update its feature test | Medium | The request touches validation, UI and tests. |
| Diagnose intermittent duplicate orders | High | The investigation spans retries, transactions and concurrent requests. |

## Routing policy

- **GPT-6 Luna · Low:** small, exact edits and routine UI work.
- **GPT-6.1 Sol · Medium:** normal features, bug fixes, coordinated changes, and tests; also the default when unclear.
- **GPT-6 Astra · High:** ambiguous debugging, security, authentication, Redis/concurrency, Octane, architecture, and high-risk production behavior.

These are configured recommendations, not a live model availability or pricing check. Adapt the names to the models your account supports.

## Installation

Clone this repository:

```sh
git clone https://github.com/ardavanshamroshan/model-routing.git
cd model-routing
```

### Codex skill

Copy the skill into your personal skills directory. If you already have a model-routing skill, back it up before replacing it.

```sh
mkdir -p "$HOME/.codex/skills/model-routing"
cp model-routing/SKILL.md model-routing/LICENSE "$HOME/.codex/skills/model-routing/"
```

Start a new chat or reload the application if the skill does not appear in the current session.

### Optional Cursor skill and rule

For the personal skill:

```sh
mkdir -p "$HOME/.cursor/skills/model-routing"
cp model-routing/SKILL.md model-routing/LICENSE "$HOME/.cursor/skills/model-routing/"
```

The included rule has `alwaysApply: true`. To enable it for a Cursor project, run the following from that project's root, replacing the source path with your clone's location:

```sh
mkdir -p .cursor/rules
cp /path/to/model-routing/rules/model-routing.mdc .cursor/rules/model-routing.mdc
```

Use the skill for explicit invocation, or the rule for automatic routing in the project. Tool support differs between hosts; the interactive prompt may fall back to a chat question.

## Usage

Invoke the skill with a concrete task:

```text
$model-routing Explain the homepage route in routes/web.php. Do not edit files.
```

```text
$model-routing Make the email field required in the account form and update its feature test.
```

```text
$model-routing Which model and reasoning effort should handle this task?
```

The agent recommends a model and effort. If the active settings differ or are unknown, it presents **Approve** and **Keep the current model** choices. It waits for a reply before starting dependent work.

- Choose **Keep the current model** to continue with the existing settings.
- Choose **Approve** to accept the recommendation, then apply it in the app's model selector and confirm the change in chat.

## Approval UI example

For a Redis race-condition investigation, the skill recommends **GPT-6 Astra at high effort** and shows an interactive prompt with **Approve** and **Keep the current model** choices. The screenshot shows GPT-6.1 Sol Medium still selected; accepting the recommendation requires changing the app's model selector manually.

![Codex model-routing approval prompt recommending GPT-6 Astra at high effort](assets/model-routing-approval.png)

## Limitations

- This skill does **not** switch the active model. Approval records your preference; the model selector performs the actual change.
- Interactive UI requires the host's `functions.request_user_input_async` tool. Without it, the skill asks in chat.
- Keeping an asynchronous prompt pending requires a supported interruptible wait tool. The skill instructs the agent not to finish the turn prematurely, but cannot guarantee the host's UI lifetime.
- Waiting is intentional and can keep a turn open until you answer or stop it. Time passing is never treated as approval.
- Model names, tool names, and skill discovery behavior can vary by host and version.

## Repository contents

- [Personal skill](model-routing/SKILL.md)
- [Optional always-on rule](rules/model-routing.mdc)

Created by [Ardavan Shamroshan](https://github.com/ardavanshamroshan) · [MIT license](LICENSE)
