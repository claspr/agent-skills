# Account and keys

Use this route only when the task needs the Claspr account. The customer obtains a client key from hello@claspr.io and runs `claspr auth login` interactively. In CI their secret manager can supply `CLASPR_KEY`, which takes precedence over a saved key. If access is missing, ask the owner to set it up in their terminal.

```sh
claspr --version
claspr auth info --json
claspr apps list --json
```

Check `key_type=client`, organization and `client_id`. Match the App Store ID and exact bundle ID. Ask which app to use if more than one candidate remains. Pass its key explicitly on subsequent commands. An older project can select another app via `CLASPR_APP` or `.claspr.json`. Google and Apple connections and the list of ad accounts belong to the organization.

```sh
claspr apps get --app "$APP_KEY" --json
claspr sdk keys list --app "$APP_KEY" --json
```

**New app.** Registration fixes the App Store and bundle IDs. With the verified identifiers, get the CLI preview, show the target and effect, then add `--yes` for the authorized registration. Verify the returned app key and store URL. On a conflict, look for an exact match in the organization's app list. Support handles corrections.

```sh
claspr apps create --app-store-id "$STORE_ID" --bundle-id "$BUNDLE_ID" --json
```

**SDK secret.** Reuse the project's protected secret source if it is known. When the client needs an existing active key, use its numeric ID. To issue a new key, use the create command only after checking the list and the requested effect. At most two keys can be active. A revoke affects every released build that still uses that key. Wait at least a minute after issuance before the first SDK launch.

```sh
claspr sdk keys get "$KEY_ID" --app "$APP_KEY" --secret-out "$NEW_PRIVATE_FILE" --json
```

For first issuance use `claspr sdk keys create --app "$APP_KEY" --secret-out "$NEW_PRIVATE_FILE" --json`. The destination must be a new file in an existing private directory. For direct transfer to a secret manager, `--secret-out -` goes immediately into its input pipe and cannot be combined with `--json`. The Manage key and SDK secret have different purposes. Only the app's SDK secret belongs in the build.

In an unattended session, give the agent the literal path to the new private output file. If its shell blocks expansion of a path variable before the command runs, use the authorized literal path when available. If only a variable name was supplied, request the path and continue the other setup steps.

On resume, a previous session may have saved the SDK secret at that path. Check file existence and permissions using filesystem metadata when available. A rejected `--secret-out` tells you that this invocation did not write the file. Report the observed file state separately. Matching a private file to a particular SDK key requires its issuance receipt or the owner's trusted record. Keep the existing file and key in place while resolving that question.

**CLI confirmations.** In non-interactive use the six commands offering `--yes` return exit code 2 with a JSON `preview` when valid inputs are supplied without the flag. After verifying the preview, rerun with `--yes` for an authorized change. Eight other commands write or start a connection immediately: `billing activate`, `sdk enable`, `sdk keys create`, `google-ads connect`, `ad-accounts set`, `apple-ads connect`, `links create` and `google-ads conversion-map set`. For those, compare the current and requested values before calling them. A conversion map has its own offline `--dry-run`.

If issuing a key times out, list keys again. A new key may already exist. Establish which key was issued before reading it to a new protected destination. See [access and key recovery](integration-guide.md#1-get-access).

## Plan and billing

Without a plan Claspr records installs, but conversions wait and the install and conversion feeds and the bucket export are closed. Read the plan before connecting ad accounts, reading data or setting up an export.

```sh
claspr billing status --json
```

With `status=none`, get Stripe's page and give its `checkout_url` to the person who pays. That person enters the card on the page and accepts the terms there. Keep card details out of the session.

```sh
claspr billing activate --no-open --json
```

Nothing is charged that day, and the first 10,000 attributed installs are free. The page works until `expires_at`, and a repeated command returns the same page while it is open. Read `billing status` again: `active` confirms the plan. SDK integration, registration and provider setup can continue while the plan is pending.

| `status`   | What is paused              | What to do                                                                                                      |
| ---------- | --------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `none`     | Conversions, exports, feeds | `claspr billing activate`                                                                                       |
| `active`   | Nothing                     | Nothing. `cancel_at` shows when a canceled plan ends                                                            |
| `past_due` | Nothing yet                 | The owner pays the overdue invoice in the portal. After two weeks it becomes `unpaid`                           |
| `unpaid`   | Conversions, exports, feeds | The owner pays the overdue invoice in the portal. Exports, feeds and conversions within their deadline continue |
| `canceled` | Conversions, exports, feeds | The owner writes to hello@claspr.io                                                                             |

`claspr billing portal --no-open --json` returns `portal_url` with the invoices, card, billing details and cancellation. Anyone with that address can open the customer's billing, so give it only to the person who asked. Cancellation is the owner's step in the portal.

## Meta Ads

For Meta account and dataset setup, follow [Meta Ads](ads.md#meta-ads-web-to-app). `meta-ads connect` starts browser authorization; `meta-ads resources` lists the grants and `meta-ads bind` creates the app's one binding and its link. The general ad-account and link creation commands remain Google-specific. A different Meta destination returns a conflict; agree a change of destination with the customer rather than trying another resource creation route.
