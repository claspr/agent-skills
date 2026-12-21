# Google Ads, Meta Ads and Apple Ads

Before enabling conversions, confirm the customer's instruction for unreported installs, including old SDKs. One per-install choice covers all enabled networks. Google receives both consent values as granted on allowed events. Meta and Yahoo Japan also exclude held events. Partial permission requires `.denied`. See [upload rules](integration-guide.md#control-conversion-uploads-per-installation).

Match the Claspr app, organization and provider account first. Check which actions the customer's connected provider tool offers. Claspr generates links and manages mappings. A campaign template and conversion actions are changed on the Google Ads side. The standard Google Ads MCP supports reading these resources. A customer tool with the required writes can also configure them. Otherwise guide the owner through the unavailable action and read the setting back afterward.

## Google account and tracking template

1. Read the organization's connections and registered Google customers.

   ```sh
   claspr google-ads connections list --json
   claspr ad-accounts list --json
   ```

2. If a new connection is required, use `claspr google-ads connect --no-open --json`. The owner opens the consent URL within ten minutes. For reauthorization, specify `--connection` with the existing connection ID. Read the list again and verify the intended connection.
3. If the Google customer needs registering, run `claspr ad-accounts set --connection "$CONNECTION_ID" --customer-id "$CUSTOMER_ID" --json`. Include `--login-customer-id` for manager access. Use the resulting Claspr `ad_account_id` for link and conversion commands. Read `ad-accounts list` again.
4. Read the app's links and reuse the exact app/account match. For an authorized new link use `claspr links create --app "$APP_KEY" --ad-account "$AD_ACCOUNT_ID" --json`. It returns `tracking_template`. A timeout calls for another list before creating anything else.

   ```sh
   claspr links list --app "$APP_KEY" --json
   ```

5. In the selected campaign, open Settings → Campaign URL options → Tracking template. Read the current template and final App Store URL. In Search, a keyword, ad or ad group can override the campaign template. Show a conflicting existing setting and agree which resource to change. Apply the requested change and verify the effective value. One minute after a new link is created, Google Test should end on the app's App Store page. A real attributed install has the expected `network=google_ads` and campaign ID. [Tracking template precedence](https://support.google.com/google-ads/answer/7197008)

## Google conversion actions

Read the current mapping. Use the [events and file example](integration-guide.md#6-send-conversions-to-google-ads) to preserve existing assignments and produce all seven event entries. Use `null` for the ones the customer wants disabled. For missing actions, configure Import → Manual import using API or uploads → Track conversions from clicks in the selected Google Ads customer. Verify IDs, a 90-day click-through window and each action's Count setting in Google.

```sh
claspr google-ads conversion-map get --app "$APP_KEY" --ad-account "$AD_ACCOUNT_ID" --json
claspr google-ads conversion-map set --app "$APP_KEY" --ad-account "$AD_ACCOUNT_ID" --file mapping.json --dry-run --json
```

The dry run validates the file locally. Saving replaces the entire map. For the agreed map, repeat the set without `--dry-run`, then read the map back. A server test upload checks the selected actions. A 422 leaves the old map in place. For `action_too_new`, wait a few hours. A real conversion has `state=done` when Google accepts it. [Google Ads tools](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server)

For a full Google setup, report the connected account, generated link, effective campaign template, saved conversion map and first accepted conversion individually. A generated link with a missing requested map is partial setup on the Claspr side. A map that passed its test supports a configuration result. Use the conversion feed to verify delivery.

“Leave this campaign paused” constrains the changes you can make. Only Google Ads readback establishes its current serving status and effective template. In a CLI-only run, record the customer's instruction, any action this session took and which Google Ads settings still await readback.

## Apple Ads

The account connection adds names for Apple Ads attribution in App Store builds. Check `claspr apple-ads connections list --json`. An Apple Ads administrator invites a separate API user with API Account Read Only. That user accepts and saves Claspr's public key in Account Settings → API. Use the public key in the [Apple Ads guide](integration-guide.md#12-connect-apple-ads-optional). Apple returns the client, team and key IDs.

```sh
claspr apple-ads connect --apple-client-id "$APPLE_CLIENT_ID" --team-id "$TEAM_ID" --key-id "$APPLE_KEY_ID" --json
claspr apple-ads connections list --json
```

Confirm `active` and the intended `org_id` in the connection's accounts. A name can take minutes to hours to appear. The SDK can attribute Apple Ads installs before names are connected.

## Meta Ads web-to-app

Read [Meta setup](integration-guide.md#14-connect-meta-ads) for Facebook Login for Business, resource selection, the Website URL and URL parameters. The customer owns the ad account and dataset; match them to the intended Claspr app. Claspr owns the provider Meta App. A person completes browser consent; do not ask for provider access tokens or put them in CLI input. A customer does not register a developer app for this OAuth flow.

```sh
claspr meta-ads connect --app "$APP_KEY" --no-open --json
# A person opens authorize_url and completes Facebook Login.
claspr meta-ads resources --app "$APP_KEY" --json
claspr meta-ads bind --app "$APP_KEY" --account-id "$META_ACCOUNT_ID" --dataset-id "$META_DATASET_ID" --json
claspr meta-ads status --app "$APP_KEY" --json
claspr meta-ads conversion-map get --app "$APP_KEY" --json
claspr meta-ads conversion-map set --app "$APP_KEY" --file mapping.json --dry-run --json
```

If resources returns `account_id_required=true`, get the account ID from the customer or an authorized provider tool, then repeat resources with `--account-id`. An absent target list does not mean access was denied. Status may show an authorized or pending sign-in before a binding exists. A first bind leaves sending disabled. Reconnect requires connect and bind with the same destination; it preserves the link and mapping. A different destination returns conflict. After an interrupted bind, read status before repeating bind; status cannot prove which credential rotation committed. A fresh connect invalidates that app's unfinished sign-in, so do not start several in parallel.

Prepare the complete seven-event map with the customer and save without `--dry-run` when enabling was requested. Defaults are Lead, StartTrial and Purchase for the four payment types; trial_qualified is null. A null disables one event, and a custom name preserves case. Successful setup checks token validity and asset reads; prove CAPI delivery on a real event. `revoke_access_url` lets the customer revoke Meta access, which may affect other apps in the same Business Portfolio.

In Ads Manager use Sales → Website, the returned Website URL and its exact URL parameters. Verify provider settings with an authorized tool or guide the owner through them. Do not treat a generated link as proof of the campaign configuration or attribution. This route opens the App Store through Claspr's short page; Facebook SDK and Meta Pixel are not required.

For a real payment, check case-sensitive user IDs, Meta attribution in the install feed, CAPI `done`, dataset arrival and Ads Manager credit separately. The app's activation threshold applies to new events; it does not depend on the age of the matched click. Meta decides ad credit within the ad set's window. Campaign-name refreshes run hourly, and its last successful dictionary survives an error. On a paused connection, inspect its numeric error code, restore access and reconnect. Keep one active payment sender per dataset. See [diagnostics](diagnostics.md) for proof boundaries.
