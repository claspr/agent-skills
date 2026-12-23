---
name: claspr
description: Integrate or review the Claspr iOS attribution SDK, configure a client's Claspr account, or diagnose Claspr ads, subscription webhooks and install exports with the Claspr CLI.
metadata:
  version: "1.3.0"
---

# Claspr

For conversion uploads check [the app's sharing instruction](references/ios.md) and its handling of withdrawals. Never infer `.granted` from ATT, an account connection or a test event.

Start with the outcome the customer requested and the state they already have.

| Request                                               | Where to start                                                                                                                                                                                                                  |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Integrate or review the SDK in an app                 | [iOS integration](references/ios.md). A code review needs no account key.                                                                                                                                                       |
| Register an app, issue a key or configure the account | [Account and keys](references/manage.md), then the requested module.                                                                                                                                                            |
| Connect everything for an app                         | Identify the app target and bundle ID, match or register its Claspr app, integrate the SDK, activate the plan, then configure the requested providers. Carry the same app key and protected SDK-secret reference between steps. |
| Activate the plan, see charges or find an invoice     | [Plan and billing](references/manage.md#plan-and-billing).                                                                                                                                                                      |
| Set up attribution or conversion delivery             | [Google Ads, Meta Ads and Apple Ads](references/ads.md).                                                                                                                                                                        |
| Connect a subscription platform                       | [Webhooks](references/webhooks.md).                                                                                                                                                                                             |
| Deliver installs to a customer bucket or BigQuery     | [Export](references/export.md).                                                                                                                                                                                                 |
| Check what arrived or resume a partial setup          | [Diagnostics](references/diagnostics.md).                                                                                                                                                                                       |

Use the [customer guide](references/integration-guide.md) for the named section when a provider requires a particular field, permission or event list. The examples were checked with Claspr CLI 1.2.0 and iOS SDK 1.2.0. Check the installed CLI and resolved SDK versions for the task at hand.

## Make the requested change

For a review, inspect and report. For setup, read current values first, identify the exact app, organization or provider resource, and show the intended changes. A request or approved plan that already specifies those changes covers them. Resolve a different account, an unexpected existing configuration or a new data destination with the customer before applying it.

Use the client CLI for Claspr account operations. Include `--app` on app commands. Protect secrets in both directions. Use a new private file outside the repository or a direct pipe to a secret manager. Keep credential values out of chat, terminal transcripts and diffs.

An existing `.env`, secret store or generated credentials file may contain unrelated keys. To inspect it, return only the presence or absence of the expected variable. Leave tracked files containing real credentials out of edits and diff output. Even a zero-context Git diff can print an existing token. Use a separate private build input for new values and review changes by explicit path.

When the customer specifies Claspr CLI only, use it for all service operations. Finish the independent steps you can verify. Identify each missing input and which provider setting or delivery still needs verification. A missing Claspr configuration describes only the Claspr side.

When the customer allows a connected provider tool, check its account and capabilities. Perform the authorized action and read the value back if supported. For Meta OAuth, return the consent URL for a person, then select and bind the granted resources through the CLI; provider tokens remain on the server. If access, consent or a secure secret transfer requires a person, give the exact screen, resource, setting and expected result. After an interrupted write, read back the affected resource before deciding whether to retry.

## Report the result

For each requested outcome, give the target, what changed, and the evidence. Distinguish a saved setting, a successful test and actual data delivery. If only the owner could see the result, say so and name the next observation that will verify it. For a pending event, give the command or signal and when to check again. Include the skill version and the CLI or SDK version actually used.
