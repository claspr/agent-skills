# Subscription webhooks

Each Claspr app accepts a single subscription platform. Verify the app, current platform and provider project before creating anything. The customer owns the provider account. Read its settings through their existing tool where possible. If it cannot set a field or privately transfer a secret, give the customer the exact screen and setting for that step.

```sh
claspr status --app "$APP_KEY" --json
claspr webhooks get "$PLATFORM" --app "$APP_KEY" --json
```

`$PLATFORM` is one of `apphud`, `adapty`, `revenuecat` or `superwall`. A missing webhook for the requested platform can also occur on an app configured for another platform. Check `webhooks_auth.platform` in status. A different existing platform requires Claspr support. A repeated `webhooks set` for the same platform replaces the current secret. Reuse an existing working configuration.

| Platform   | Who issues the secret | Provider setup                                                                                                                                                                                                                          |
| ---------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Apphud     | Claspr                | Expert or Enterprise. Connections → Integrations → Server-to-Server webhooks. Set iOS, Production, secret token and the documented event, anonymous-user and revenue switches.                                                          |
| Adapty     | Claspr                | Integrations → Webhook. Set the production endpoint, production Authorization header value and listed events.                                                                                                                           |
| RevenueCat | RevenueCat            | Pro. Project → Integrations → Webhooks. Select this app and Production. Select `INITIAL_PURCHASE`, `RENEWAL` and, for `trial_qualified`, `QUALIFIED_TRIAL` with its wait. Leave the Authorization header empty and enable HMAC signing. |
| Superwall  | Superwall             | Ensure revenue tracking is configured. Integrations → Webhooks. Include `INITIAL_PURCHASE`, `RENEWAL` and `NON_RENEWING_PURCHASE`. Events during a pause cannot be replayed.                                                            |

Use the [complete provider event lists and switches](integration-guide.md#7-connect-your-subscription-platform).

**Apphud or Adapty.** For a new webhook, retrieve the CLI preview of the command below and then add `--yes` for the authorized change. The CLI writes the generated secret to a new private file. The returned URL and the protected token go to the matching fields at the provider. To retrieve an existing secret, use `webhooks get` with `--secret-out`.

```sh
claspr webhooks set adapty --app "$APP_KEY" --secret-out "$NEW_PRIVATE_FILE" --json
```

**RevenueCat or Superwall.** The provider needs `https://hooks.claspr.io/v1/incoming/{platform}/{app_key}` even before the first Claspr webhook exists. Before creation, determine whether the connected tool exposes a one-time signing secret in its output. If it does, have the owner create or enable signing in the dashboard and save the secret directly to a protected file. Otherwise the agent can complete the step using the authorized tool and opaque secret transfer. Use the private source promptly for the CLI preview and authorized set. Substitute `superwall` for Superwall.

```sh
claspr webhooks set revenuecat --app "$APP_KEY" --secret-in "$PRIVATE_SOURCE" --json
```

RevenueCat's connected MCP can create and update webhook integrations. Specify the app ID, environment and event filters explicitly. Empty filters can broaden delivery to other apps, environments and events. Check the provider's actual tool schema for support for HMAC. [RevenueCat webhook tools](https://www.revenuecat.com/docs/tools/mcp/tools-reference#integrations-and-webhooks)

**Verify.** Read the saved filters and URL at the provider and run `webhooks get` in Claspr. Compare provider delivery history with a fresh `status` for this app. A RevenueCat `TEST` with a valid signature is stored as ignored. Adapty's save-time verification receives a success response without recording an event. A real supported event is needed to verify purchase processing. If the provider rejected or retried a delivery, compare timestamps. For a signing failure look at `webhooks_auth.last_rejection_code` and `last_rejection_at`. RevenueCat's automatic retry window is about 80 minutes.

For Meta CAPI delivery, use exactly the same case-sensitive user ID as the Claspr SDK. Read [Meta mapping](integration-guide.md#choose-and-enable-events) and confirm that another integration is not sending the same payments into the same dataset. Subscription-source transaction deduplication still applies when several payment types map to Purchase.
