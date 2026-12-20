# SoftPrior License 1.0

Permissive terms based on Apache 2.0, with an exclusion for Anthropic and Claude.

[Read the license](LICENSE) · [Use this template](https://github.com/softprior/license/generate) · [Version 1.0](https://github.com/softprior/license/tree/v1.0)

## What it covers

The license permits commercial use, modification and redistribution under its terms.
Section 2 excludes Anthropic and prohibits sending covered material to Anthropic
or processing it with Claude, including through third-party tools. This applies
even when training and retention are disabled.

General public distribution is allowed under Section 5. Data is covered only
when expressly released under these terms. Third-party materials keep their own licenses.

## Why we chose this rule

- **Training on Claude outputs.** Anthropic’s [Usage Policy](https://www.anthropic.com/legal/aup#:~:text=Use%20outputs%20to%20train%20an%20AI%20model)
  requires “prior authorization from Anthropic” to train a model on those outputs, including
  through model distillation. We understand this to include using Claude outputs
  as pretraining data.
- **Competing products.** [Section D.4 of the Commercial Terms](https://www.anthropic.com/legal/commercial-terms#:~:text=D.4.%20Use%20Restrictions)
  restricts using the services to build a competing product or service, including
  training competing AI models, unless Anthropic expressly approves.
- **Customer content.** [Section B of the same terms](https://www.anthropic.com/legal/commercial-terms#:~:text=Anthropic%20may%20not%20train%20models)
  states that “Anthropic may not train models on Customer Content from Services.”
  The [Claude Code documentation](https://code.claude.com/docs/en/data-usage#data-training-policy)
  explains how consumers can enable model improvement and how commercial
  customers can separately opt in to share data for training.

We want the project’s authors to decide whether Anthropic or Claude can process
their work. [Section 2](LICENSE#L70-L105) keeps that decision independent of each
contributor’s account settings. For example, it rules out sending a patch to
Claude Code for review even when model training is disabled.

## Use it in a project

For a new repository, choose **Use this template** and replace this README with
your project description. For an existing project, first check that you have
the rights to apply these terms.

1. Include the exact [version 1.0 license](https://github.com/softprior/license/blob/v1.0/LICENSE) as `LICENSE` in the repository root and in distributed packages.
2. Include the tool guidance from [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md). Merge it with any existing instructions.
3. Identify the license as `LicenseRef-SoftPrior-1.0` in metadata that supports custom SPDX expressions. Link to the local license in your README.

Each project adopts a specific version. Later changes here do not update existing projects.

## Verify the license file

SHA-256 of the version 1.0 text with LF line endings

```text
f50ffa554659c951ba44c641d76a0d11367236e06544835512eaee6170b137bb
```
