# Claspr Agent Skill

The `claspr` skill helps Claude Code and Codex integrate the Claspr iOS SDK, configure Google Ads, Meta Ads, Apple Ads, subscription webhooks and install exports, and check when data starts arriving. The [customer integration guide](skills/claspr/references/integration-guide.md) is included.

## Install

From your app's project directory, run the following command and select your coding agent when prompted.

```sh
npx skills@1.10.1 add claspr/agent-skills@v1.3.0 --skill claspr
```

Open a new agent session in the same project. For a code-only review, try “Review the Claspr SDK integration. Which target initializes the SDK, and which user ID does it share with our subscription platform?”

## Configure a Claspr account

The skill uses the [Claspr CLI](https://www.npmjs.com/package/@claspr/cli) for account operations. With Node.js 24.19 or later, install the CLI and enter your client key at the terminal prompt.

```sh
npm install -g @claspr/cli@1
claspr auth login
claspr auth info --json
```

Conversions, data reads and exports need a plan. `claspr billing activate` opens a Stripe page for your card. The agent passes you the page and never needs your card details.

Try “Connect Claspr to this app and configure its RevenueCat webhook” or “Check whether Claspr has delivered the first file to our bucket.” Specify the app and provider resources. The agent can use a provider tool you have already connected. When a step needs your access, it guides you through it and checks the result.

For a Claspr CLI-only session, provide the inputs for the work you want done. Google Ads uses customer and conversion action IDs. A BigQuery setup starts with an export to your GCS bucket and prefix. For credentials, provide private file paths. For a new SDK key, choose a new file in a private directory.

The agent and its model provider can see terminal and connector output returned to the conversation. Keep secret values in your secret manager or private files. The agent reports what changed, what it verified, and which deliveries still need a real install, purchase or export.

For iOS SDK 1.2.0 the skill covers per-install conversion sharing. Identify the app's stored choice and its
withdrawal handler before enabling uploads. The app supplies this decision separately from ATT.
