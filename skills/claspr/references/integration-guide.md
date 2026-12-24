# Claspr: integration guide

December 2026. Questions: hello@claspr.io.

Claspr shows which ad brought each install of your iOS app: Google Ads campaigns with a Claspr tracking
template, Meta Ads web-to-app links, and Apple Ads. It links the purchases and subscriptions from your subscription platform to those
installs and sends the mapped conversions to your Google Ads account or Meta dataset. Claspr is an API, without a dashboard.
It isn't for apps directed at children, including the App Store's Kids category.

1. [Get access](#1-get-access)
2. [Get the SDK secret](#2-get-the-sdk-secret)
3. [Add the SDK to your app](#3-add-the-sdk-to-your-app)
4. [Connect Google Ads](#4-connect-google-ads)
5. [Add the tracking template](#5-add-the-tracking-template)
6. [Send conversions to Google Ads](#6-send-conversions-to-google-ads)
7. [Connect your subscription platform](#7-connect-your-subscription-platform)
8. [Check that data arrives](#8-check-that-data-arrives)
9. [Read your data](#9-read-your-data)
10. [Privacy](#10-privacy)
11. [API reference](#11-api-reference)
12. [Connect Apple Ads (optional)](#12-connect-apple-ads-optional)
13. [Export to your bucket (optional)](#13-export-to-your-bucket-optional)
14. [Connect Meta Ads](#14-connect-meta-ads)

## 1. Get access

Write to hello@claspr.io. Claspr sends you an API key: `csk_` and 43 characters. Keep it on your server, out
of your app and your source repository. If it leaks or gets lost, Claspr revokes it and sends a new one.

The API is at `https://manage.claspr.io/v1`. Each request carries the key; bodies and responses are JSON.
Changes take effect within 30 seconds.

### Using the CLI

The v1 CLI uses Node.js 24.19 or later. Install the release with `npm install -g @claspr/cli`
or run a single command with `npx @claspr/cli auth info`. Sign in from your terminal and check which
organization and apps the key can access.

```sh
claspr auth login
claspr auth info
claspr apps list --json
```

`auth login` reads a hidden key and saves it in the operating system's credential store. In CI supply
`CLASPR_KEY` through your secret manager. It takes precedence over the saved key. Use
`claspr auth info --key-stdin --json` for a one-time identity check. App selection follows
`--app`, then `CLASPR_APP`, then the nearest project `.claspr.json` written by `apps use`.
`--json` writes one result to stdout. Errors go to stderr with exit code 1 for API or execution errors
and 2 for invalid arguments, context or key type. For commands requiring confirmation, CI supplies
`--yes` after verifying the target. For every group, `--help` lists the commands and arguments.

For a bucket or webhook credential use `--secret-in <file|->`. To receive an SDK or webhook secret, pass
`--secret-out <new-file>` in an existing private directory outside the repository. For a direct pipe to a
secret manager, `--secret-out -` sends the secret to stdout and the metadata to stderr. Use file output for
JSON mode. An agent and its model provider can see terminal or connector output returned in the session.

Reuse an app if both identifiers already match. For a new app, register its permanent App Store ID and bundle ID.

```sh
claspr apps create --app-store-id 1234567890 --bundle-id com.example.app
```

The response is the app. In the commands below, set `APP_KEY` to its `app_key` (`a_…`). This is the app ID in
the SDK and in the API paths. Check that
its `store_url` opens your app's App Store page: an app can't be changed or deleted. If an ID is wrong, or
you get `409 app_store_id_taken` or `bundle_id_taken` for an app that isn't among yours, write to
hello@claspr.io. Your key creates up to 50 apps; for more, write to hello@claspr.io too. `GET /v1/apps`
lists your apps.

### Activate your plan

Without a plan Claspr records your installs, but conversions wait and your data stays closed. Add a card
before you connect ad accounts, read data or set up an export.

```sh
claspr billing activate
claspr billing status
claspr billing portal
```

`claspr billing activate` opens a Stripe page for your card. Nothing is charged that day, and your first 10,000
attributed installs are free. `claspr billing status` shows this month's installs, the estimated charges and what
is left of the free installs. `claspr billing portal` opens your invoices, card, billing details and cancellation.
The prices are at https://claspr.io/#pricing.

If a payment fails, Stripe tries the card again for two weeks. After that your conversions wait and your data is
closed until you pay the overdue invoice in the portal. Claspr keeps recording installs, and you get them all once
you pay.

## 2. Get the SDK secret

List the key IDs first. Reuse an existing active key by passing its ID to `claspr sdk keys get` with
`--app "$APP_KEY" --secret-out "$NEW_PRIVATE_FILE"`. For an app that needs a new key, use the create command.
Set `NEW_PRIVATE_FILE` to a new path in a private directory.

```sh
claspr sdk keys list --app "$APP_KEY" --json
```

```sh
claspr sdk keys create --app "$APP_KEY" --secret-out "$NEW_PRIVATE_FILE" --json
```

The CLI returns key metadata and writes the secret to the chosen file. Supply this SDK secret to the app
through its build configuration. Wait at least one minute before using a new secret. For the first server
check, launch a clean test installation normally.

An app has at most two active secrets. To replace one, create a second secret and release your app with it.
When the old app versions are gone, revoke the old secret: `POST …/sdk-keys/{key_id}/revoke`. A revoked
secret stops working within a minute, also in the app versions that still use it.

## 3. Add the SDK to your app

The SDK needs iOS 17 or later and Xcode 27.2 or later. The same steps are in the README of
https://github.com/claspr/claspr-ios-sdk.

Supply the app ID and SDK secret to the intended build configuration. Builds without these inputs can skip
Claspr. Check that the normal app build and its project generator work in both configurations.
With only Debug credentials present, verify that Release still requires its own credentials. Removing the Debug
inputs must also disable Claspr in the next normal build, including when generated sources are cached. Run credential
generation before the target that compiles those sources so the change takes effect on the first build.
The app ID is public, and the SDK secret belongs in a protected build input. Use a private override for new
credentials when the project already tracks a dotenv file with other keys. A Git diff of that file can expose
existing keys even when the new entries are empty.

Feed the SDK secret through your app's credentials generator or equivalent private build step. Xcode can log
custom build settings when it runs script phases. Keep the signing secret out of those settings and the app's
Info.plist. You can check the build log and the built plist locally for the secret and report only whether it
was found.

1. In Xcode: File → Add Package Dependencies… → `https://github.com/claspr/claspr-ios-sdk` → Up to Next
   Major Version from `1.2.0`. Add the `ClasprSDK` library to your app target.
2. Add this to your app's Info.plist. If it already has `NSAppTransportSecurity` or `NSExceptionDomains`,
   add the `static.claspr.io` entry inside them.

   ```xml
   <key>NSAppTransportSecurity</key>
   <dict>
       <key>NSExceptionDomains</key>
       <dict>
           <key>static.claspr.io</key>
           <dict>
               <key>NSExceptionAllowsInsecureHTTPLoads</key>
               <true/>
           </dict>
       </dict>
   </dict>
   ```

3. If you manage upload permission per installation, use the example below in **Control conversion uploads per installation** in place of this call. Otherwise start the SDK on the main actor once per launch, as early as you can: in your SwiftUI `App` initializer
   or in `application(_:didFinishLaunchingWithOptions:)`. If the user must consent first, start it after the
   consent.

   ```swift
   import ClasprSDK

   do {
       try Claspr.configure(appID: "a_…", secret: "…")  // keep the secret out of your source repository
   } catch {
       print("Claspr is not configured: \(error)")
   }
   ```

4. Pass the user ID on the main actor as soon as your app knows it, before or after step 3. Use exactly the
   app user ID that your subscription platform has for the user, in the same letter case: one ID per install
   that never changes, such as a random UUID your app creates at its first launch. No names, email addresses
   or phone numbers.

   ```swift
   try? Claspr.setUserID(userID)
   ```

5. Ask for App Tracking Transparency permission when required. The SDK has no method for it and never shows it. If your
   app shows it, the SDK picks up the answer by itself: once the user allows tracking, it sends the IDFA.
   Add `NSUserTrackingUsageDescription` with your text for the prompt to your app's Info.plist, and ask when
   the app is active and on screen, for example after onboarding. A request from your `App` initializer or
   from `application(_:didFinishLaunchingWithOptions:)` shows no prompt.

   ```swift
   import AppTrackingTransparency

   if ATTrackingManager.trackingAuthorizationStatus == .notDetermined {
       ATTrackingManager.requestTrackingAuthorization { _ in }
   }
   ```

Apple Ads needs nothing more in the app: in App Store builds the SDK gets Apple's attribution token for the
install. For the names of your Apple Ads campaigns, connect your Apple Ads account (section 12).

### Control conversion uploads per installation

Your app asks the user and keeps the evidence. Supply the current `Claspr.AdNetworkSharingConsent` on the
main actor at each launch. In the example, `savedChoice` is your app's optional saved value for this install.
Use `savedChoice ?? .denied` if you need to wait for an answer. This holds even the install on first launch.
Only start the SDK when collection and attribution are permitted. They continue while uploads are held.

```swift
@MainActor
func startClaspr(appID: String, secret: String, savedChoice: Claspr.AdNetworkSharingConsent?) throws {
    try Claspr.configure(
        appID: appID,
        secret: secret,
        adNetworkSharingConsent: savedChoice ?? .denied
    )
}

@MainActor
func choiceDidChange(_ choice: Claspr.AdNetworkSharingConsent) {
    // Call this after your app has saved the new choice for the next launch.
    Claspr.setAdNetworkSharingConsent(choice)
}
```

- An explicit value at startup replaces the previous choice. `Claspr.Configuration` accepts the same
  parameter. A second `configure` in one process is ignored. Use the setter after startup.
- Omitting the parameter or passing `nil` keeps the last choice. Where none was ever supplied, including
  with older SDKs, enabled uploads proceed under your general assurance that both purposes are permitted.
  Keep uploads off if you cannot give that assurance for installations without a choice.
- Use `.granted` only when permission covers both ad measurement and personalisation for past and future
  events across all enabled networks. It releases eligible queued conversions with their original times.
  Use `.denied` for partial permission. The SDK never derives a choice from ATT.
- A later `.denied` holds events occurring at or after the change. Repeating it preserves the original
  cutoff. A purchase at 10:03 can still go out at 10:10 after a denial at 10:05. A purchase at 10:05
  is held even if the webhook arrives later. The server applies changes once received. Offline changes
  are retried. Requests already in flight cannot be recalled.
- The choice belongs to the installation credited for the event. Reinstalling creates a new installation.
  A renewal can still use the old installation's choice. For a wider withdrawal, pause the affected uploads
  and contact support. Request deletion separately, including from recipients when needed.
- `consent_hold` in the conversions API means an event is waiting for permission. It expires 89 days
  after the click for Google and Yahoo Japan or 168 hours after the event for Meta. A grant does not
  extend a deadline, re-send delivered events or backfill events that were never configured for upload.

## 4. Connect Google Ads

1. Get a sign-in link. It works for 10 minutes.

   ```sh
   claspr google-ads connect --no-open --json
   ```

2. A person with access to your Google Ads account opens `authorize_url`, signs in to Google and allows
   access. Until Google finishes its review of Claspr, Google first warns that it hasn't verified the app:
   choose Advanced and continue to Claspr. Google asks for two permissions, allow both: Data Manager, to
   upload the conversions you configure, and Google Ads, to read the names of your campaigns, ad groups and
   ads for the installs (section 9). Claspr changes nothing in your Google Ads account. The last page says
   "Connected" and shows the `connection_id`. You can revoke the access at any time in your Google Account.
3. Add the Google Ads account: its customer ID, and the manager account's ID in `login_customer_id` if you
   reach the account through a manager account. The response has the `ad_account_id`.

   ```sh
   claspr ad-accounts set --connection "$CONNECTION_ID" --customer-id "$CUSTOMER_ID" --json
   ```

If Google later refuses the access (you revoked it, or it was unused for 6 months), the connection's ad
accounts stop and the app status shows it (section 8). Repeat step 1 with `--connection "$CONNECTION_ID"`:
the new sign-in replaces the old one and the ad accounts go on. An ad account that stopped for another reason
goes on when you add it again (step 3).

A connection that allowed Data Manager only, as connections did before December 2026, brings installs without
Google Ads names. Renew it the same way to add them.

## 5. Add the tracking template

List the app's links first. Reuse the template for this app and Google customer. For a new one, set
`AD_ACCOUNT_ID` to the Claspr ad account ID returned in section 4 and run the create command.

```sh
claspr links list --app "$APP_KEY" --json
```

```sh
claspr links create --app "$APP_KEY" --ad-account "$AD_ACCOUNT_ID" --json
```

Put the response's `tracking_template` in every campaign whose ads lead to your App Store page: the campaign's
Settings → Campaign URL options → Tracking template. Keep your App Store page as the ads' final URL. Google's
Test button there must end on your App Store page. Claspr attributes only the clicks that pass through the
template. Test a new template a minute after you create it.

## 6. Send conversions to Google Ads

Before enabling uploads, check the permissions in sections 3 and 10. For each permitted Google upload
Claspr sends `adUserData` and `adPersonalization` as `CONSENT_GRANTED`. Held events stay out of the request.
Connecting the account grants API access separately.

1. In Google Ads, create a conversion action for each event you want to send: Import → Manual import using
   API or uploads → Track conversions from clicks. Set its click-through window to 90 days: Claspr sends
   conversions up to 89 days after the click. The action ID is the `ctId` number in the address of the
   action's page.
2. Save which event goes to which action. All seven events are required: `null` for the ones you don't send.
   `counting` repeats the action's Count setting in Google Ads: `one` or `every`.

   Read the current mapping with `claspr google-ads conversion-map get --app "$APP_KEY" --ad-account "$AD_ACCOUNT_ID" --json`.
   Save the intended mapping in `mapping.json`. The example IDs below stand for the actions in your account.

   ```json
   {
     "enabled": true,
     "events": {
       "install": { "action_id": "1234567890", "counting": "one" },
       "trial_started": { "action_id": "1234567891", "counting": "one" },
       "trial_qualified": null,
       "trial_converted": { "action_id": "1234567892", "counting": "every" },
       "subscription_started": {
         "action_id": "1234567892",
         "counting": "every"
       },
       "subscription_renewed": {
         "action_id": "1234567892",
         "counting": "every"
       },
       "one_time_purchase": null
     }
   }
   ```

   Validate the file offline. When you have verified all seven assignments, repeat without `--dry-run` to replace the saved map.

   ```sh
   claspr google-ads conversion-map set --app "$APP_KEY" --ad-account "$AD_ACCOUNT_ID" --file mapping.json --dry-run --json
   ```

Claspr checks each action with a test upload. If one fails, nothing is saved, and the 422 response names
the action and the reason: `no_access` (the Google account that you connected can't reach this ad account
this way), `bad_action` (not an action that imports conversions from clicks), `action_too_new` (try again in
a few hours), `terms_not_accepted` (accept the terms in Google Ads). The test doesn't check the window or the
Count setting. `"enabled": false` stops the uploads.

| Event                  | When                                                                                    |
| ---------------------- | --------------------------------------------------------------------------------------- |
| `install`              | The install's first open                                                                |
| `trial_started`        | A free trial starts                                                                     |
| `trial_qualified`      | Apphud, Adapty and RevenueCat only: a trial still not cancelled after the delay you set |
| `trial_converted`      | A trial turns into a paid subscription                                                  |
| `subscription_started` | A paid subscription starts without a trial                                              |
| `subscription_renewed` | A subscription renews                                                                   |
| `one_time_purchase`    | Superwall only: a purchase of a non-consumable product                                  |

Claspr sends no conversion through an install that Apple Ads won with a tap (section 9). While Apple's answer for
an install is pending, the conversions through it wait, at most an hour after the install's first open.

## 7. Connect your subscription platform

Claspr takes each app's events from one platform. The webhook URL is
`https://hooks.claspr.io/v1/incoming/{platform}/{app ID}`; `{platform}` is `apphud`, `adapty`, `revenuecat`
or `superwall`. Check the current platform with `claspr status --app "$APP_KEY" --json`; read a configured
webhook with `claspr webhooks get "$PLATFORM" --app "$APP_KEY" --json`. A repeated set replaces the secret.

- **Apphud** (Expert or Enterprise plan) and **Adapty.** Get the URL and a secret from Claspr:

  ```sh
  claspr webhooks set apphud --app "$APP_KEY" --secret-out "$NEW_PRIVATE_FILE"
  ```

  Use `adapty` in the same command for an Adapty app. Transfer the generated secret from its private file.

  - Apphud: Connections → Integrations → Server-to-Server webhooks → Add connection: source iOS, the URL,
    the secret as the secret token, environment Production only. Turn off "Send events from anonymous
    users". Events: `trial_started`, `trial_active`, `trial_converted`, `subscription_started`,
    `subscription_renewed`, `intro_started`, `intro_renewed`, `intro_converted`. Revenue configuration: turn
    on "Send revenue properties", turn off "Send sales as proceeds". Turn the integration on and save.
  - Adapty: Integrations → Webhook: turn it on, the URL as the production endpoint, the secret as the
    production Authorization header value. Events: `trial_started`, `trial_active`, `trial_converted`,
    `subscription_started`, `subscription_renewed`. Save.
  - `trial_qualified` is a trial still not cancelled after the platform's delay: Apphud's Trial Active event
    (its delay is in App settings → Customizations) or Adapty's "Trial still active" event. RevenueCat's own
    event is below.

- **RevenueCat** (Pro plan) and **Superwall.** The platform makes the secret: create the webhook there
  first, then send its secret to Claspr at once. Until Claspr has it, deliveries fail and the platform
  retries them.

  ```sh
  claspr webhooks set revenuecat --app "$APP_KEY" --secret-in "$PRIVATE_SOURCE"
  ```

  Use `superwall` for Superwall. `PRIVATE_SOURCE` is the path to the secret saved privately from the platform.

  - RevenueCat: Project → Integrations → Webhooks → Add new configuration: the URL, an empty Authorization
    header, environment Production, only this app. Event type: Specify types, then Initial purchase
    (`INITIAL_PURCHASE`) and Renewal (`RENEWAL`). Turn on HMAC webhook signing and copy the signing secret:
    RevenueCat shows it only once. RevenueCat retries failed deliveries for about 80 minutes; after that,
    resend them with Retry.
  - For `trial_qualified` from RevenueCat also select Qualified trial (`QUALIFIED_TRIAL`) and set its wait: 1 to
    24 hours, 12 by default. RevenueCat sends the event only if the trial is still set to renew after that
    wait. In a webhook you already have, select it and save. The secret stays the same. Map `trial_qualified` in
    your ad accounts first (sections 6 and 14): events that arrive while it is `null` are never sent.
  - Superwall: its revenue tracking must be set up. Integrations → Webhooks → Create webhook: the URL and the
    events `INITIAL_PURCHASE`, `RENEWAL` and `NON_RENEWING_PURCHASE`; copy the secret, shown only once. Don't
    pause the webhook: Superwall never resends the events of a pause.

A new `POST` replaces the secret: put the new one in the platform at once.

## 8. Check that data arrives

```sh
claspr status --app "$APP_KEY" --json
```

The status shows the last SDK event and the last click, the installs, launches and conversions of the last
24 hours, the webhook events (`webhooks_24h`), the last rejected webhook and the state of your ad accounts.
`billing` has your plan's `status` (`none`, `active`, `past_due`, `unpaid` or `canceled`) and says whether
conversions (`conversions_paused`) and your data (`data_paused`) are paused. If either is `true`, start with your
plan (section 1).
Test builds count too. The timestamp covers the whole app. A successful RevenueCat test delivery is ignored
for purchase processing. Adapty's save-time check creates no stored event. If real events fail to match,
compare the IDs passed to the SDK and the platform. `webhooks_24h.matched_share` is matched divided by
used and is null when no event was used.

Check the conversion counts by network and state. A `consent_hold` count means attribution succeeded
and sharing is restricted. Check the credited installation and the choice your app supplied. Never grant
permission just to clear the queue.

## 9. Read your data

```sh
claspr data installs --app "$APP_KEY" --limit 500 --json
```

The response is `{"items": […], "next_cursor": "…"}`, in the order of change. Repeat with
`--cursor "$NEXT_CURSOR"` until `items` is empty, then on a schedule with the last cursor: a changed install
comes again, so keep the last copy of each `install_id`. `limit` is 1–1000, 500 by default. `/conversions` works
the same way. The same installs can also come as files to your own bucket (section 13). Both feeds need your plan
(section 1): without it the answer is `402 plan_required`.

- **Install:** the record in the example below. It always has these 27 fields, in this order; a field without a
  value is `null`. The tables after the example explain them.
- **Conversion:** `conversion_id`, `install_id`, `network`, `event_type`, `state`, `skip_reason`, `event_at`,
  `ad_account_id`, `action_id`, `value`, `currency`, `created_at`, `changed_at`. State changes update `changed_at`.
  `consent_hold` has no `skip_reason`. Only `skipped` supplies a reason. Other states are `waiting`, `ready`,
  `attempted`, `sent`, `done`, `review`, `failed` and `expired`. A held conversion may later become ready or
  expire. A `review` outcome needs investigation before retrying.

An install that a Google Ads click won:

```json
{
  "install_id": "…",
  "bundle_id": "com.example.app",
  "customer_user_id": "…",
  "idfv": "…",
  "idfa": "…",
  "att_status": "authorized",
  "attribution_status": "attributed",
  "reinstall": false,
  "network": "google_ads",
  "campaign_id": "21234567890",
  "campaign_name": "Search JP",
  "touch_type": "click",
  "touch_at": "2026-12-08T09:40:52.318Z",
  "first_open_at": "2026-12-08T09:42:10.120Z",
  "install_at": "2026-12-08T09:42:06.874Z",
  "link_id": "k7mqx2ra",
  "click_url": "https://click.claspr.io/k7mqx2ra?c=21234567890&ag=161234567890&cr=701234567890&kw=photo%20editor&mt=e&net=g&dev=m&tg=kwd-301234567890&…&gclid=Cj0KCQiA…",
  "app_version": "2.4.1",
  "build": "241",
  "environment": "production",
  "deep_link": null,
  "google_ads_details": {
    "ad_group_id": "161234567890",
    "ad_group_name": "Photo editor",
    "ad_id": "701234567890",
    "ad_name": null,
    "keyword_id": "301234567890",
    "keyword_name": "photo editor",
    "match_type": "e",
    "campaign_type": "search",
    "network": "g",
    "device": "m",
    "click_country": "jp",
    "click_region": "JP-13"
  },
  "yahoo_jp_ads_details": null,
  "apple_ads_details": null,
  "device_data": {
    "model": "iPhone16,2",
    "os_version": "18.1",
    "locale": "ja_JP",
    "timezone": "Asia/Tokyo",
    "net_type": "wifi"
  },
  "location_data": { "country": "jp", "region": "JP-13" },
  "changed_at": "2026-12-08T09:47:31.511Z"
}
```

| Field                                                                                 | What it is                                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `install_id`                                                                          | Claspr's ID of the install                                                                                                                                                                                                                                |
| `bundle_id`                                                                           | Your app's bundle ID                                                                                                                                                                                                                                      |
| `customer_user_id`                                                                    | Your user ID (section 3, step 4)                                                                                                                                                                                                                          |
| `idfv`, `idfa`                                                                        | The IDFV; the IDFA once the user allows tracking                                                                                                                                                                                                          |
| `att_status`                                                                          | The latest App Tracking Transparency status: `not_determined`, `restricted`, `denied` or `authorized`                                                                                                                                                     |
| `attribution_status`                                                                  | `attributed`, `existing_user` or `test` (the last table of this section)                                                                                                                                                                                  |
| `reinstall`                                                                           | `true` for a reinstall, a transfer to a new device or a re-download                                                                                                                                                                                       |
| `network`                                                                             | The ad network that won the install: `google_ads`, `meta_ads` or `apple_ads`; `organic` without an ad; `null` for `existing_user` and `test`                                                                                                              |
| `campaign_id`, `campaign_name`                                                        | The campaign. Google Ads: the ID from the tracking template, the name from your Google Ads account. Meta Ads: the campaign ID from the link and its current name from your Meta account. Apple Ads: Apple's ID, the name from your Apple Ads account      |
| `touch_type`                                                                          | Google Ads and Meta Ads: `click`. Apple Ads: `click` (a tap) or `impression`; `null` when Apple gives no type, which counts as a tap                                                                                                                      |
| `touch_at`                                                                            | Google Ads and Meta Ads: the time of the click. Apple Ads: Apple's `clickDate` or `impressionDate`, often to the minute; can be `null`                                                                                                                    |
| `first_open_at`                                                                       | When Claspr received the install's first open                                                                                                                                                                                                             |
| `install_at`                                                                          | When the first open happened on the device, as Claspr estimates it; `null` without an estimate                                                                                                                                                            |
| `link_id`                                                                             | Google Ads or Meta Ads: the ID of your tracking link (sections 5 and 14)                                                                                                                                                                                  |
| `click_url`                                                                           | Google Ads or Meta Ads: the address of the ad click as it reached Claspr, with all its original parameters: those of the tracking template, any values you put in your links, and the network's click ID (`gclid`, `gbraid`, `wbraid` or Meta's `fbclid`) |
| `app_version`, `build`                                                                | The app's version and build number at the first open                                                                                                                                                                                                      |
| `environment`                                                                         | The build's environment in Apple's StoreKit: `production` (the App Store), `sandbox` (TestFlight and other test builds) or `xcode`; `null` until the SDK reports it                                                                                       |
| `deep_link`                                                                           | The link that opened the app at its first open, if your app passed it to the SDK with `Claspr.recordDeepLink(url)`                                                                                                                                        |
| `google_ads_details`, `yahoo_jp_ads_details`, `meta_ads_details`, `apple_ads_details` | The details of the network that won (the next table); the other objects are `null`                                                                                                                                                                        |
| `device_data`                                                                         | The device at the first open (below the next table)                                                                                                                                                                                                       |
| `location_data`                                                                       | Where the first open came from (below the next table)                                                                                                                                                                                                     |
| `changed_at`                                                                          | When the install last changed: the order of the API and of the files                                                                                                                                                                                      |

| Field                           | `google_ads_details`                                                                                                      | `apple_ads_details`                                                                                                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ad_group_id`                   | From the tracking template                                                                                                | Apple's ID                                                                                                                                                             |
| `ad_group_name`                 | From your Google Ads account                                                                                              | From your Apple Ads account                                                                                                                                            |
| `ad_id`                         | The ad (`{creative}`) from the tracking template                                                                          | Apple's ad ID                                                                                                                                                          |
| `ad_name`                       | From your Google Ads account; `null` for responsive search ads, which Google doesn't name                                 | From your Apple Ads account                                                                                                                                            |
| `keyword_id`                    | The keyword's ID from `{targetid}` of the tracking template; `null` for a dynamic search ad and without a keyword         | Apple's keyword ID; `null` when Apple gives none                                                                                                                       |
| `keyword_name`                  | From the tracking template                                                                                                | The keyword's text, from your Apple Ads account                                                                                                                        |
| `match_type`                    | From the tracking template, as Google gives it (`e`, `p`, `b`)                                                            | `EXACT` or `BROAD`, from your Apple Ads account                                                                                                                        |
| `campaign_type`                 | The campaign's type in lowercase, such as `search`, `performance_max`, `demand_gen`, `display` or `video`                 | Not in this object                                                                                                                                                     |
| `network`, `device`             | From the tracking template, as Google gives them: the network (`g`, `s`, `d`, `ytv`, `x`…) and the device (`m`, `t`, `c`) | Not in this object                                                                                                                                                     |
| `click_country`, `click_region` | The country and region of the click, derived from its IP address, as in `location_data`                                   | Not in this object                                                                                                                                                     |
| `placement`                     | Not in this object                                                                                                        | Where the ad showed: Apple's `supplyPlacement` as it comes, such as `APPSTORE_SEARCH_RESULTS`, `APPSTORE_SEARCH_TAB`, `APPSTORE_TODAY_TAB` or `APPSTORE_PRODUCT_PAGES` |
| `country_or_region`             | Not in this object                                                                                                        | Apple's `countryOrRegion`, such as `US`                                                                                                                                |
| `conversion_type`               | Not in this object                                                                                                        | `Download`, `Redownload` or `PreOrder`                                                                                                                                 |

`yahoo_jp_ads_details` is always `null`: Claspr has no Yahoo! JAPAN Ads links for your apps.

`device_data` has the device at the first open: `model` (such as `iPhone16,2`), `os_version`, `locale`,
`timezone` and `net_type` (`wifi`, `cellular`, `wired`, `other` or `none`). `location_data` has the `country` (a
lowercase ISO 3166-1 code, such as `jp`) and the `region` (an ISO 3166-2 code, such as `JP-13`) of the IP address
from which Claspr first received the first open (the SDK can send it more than once); the IP address itself never
comes. The `country` is `null` when Claspr has no location for that IP address; the `region` can be `null` alone.
Both objects always have all their fields. Rarely, a country and region are `null` because the install came out
before Claspr derived them; they come if the install changes again.

IDs are strings. What comes from your Apple Ads account is `null` while Claspr hasn't loaded it, if the account
isn't connected (section 12), if Apple doesn't know the campaign, ad group, keyword or ad, or if the campaign
promotes another app (section 12). What comes from your Google Ads account Claspr loads about once an hour, so a
new campaign's names come within about an hour of its first click; they are `null` if the connection allowed Data
Manager only (section 4) or if the tracking link has no ad account. A name that Claspr loads after the install came
out, or a renamed campaign, doesn't change the install: it never brings the install again, neither by the cursor
nor as a file (section 13). Only a new read of the API from the start shows the current name. An organic install
has `network` `organic`; its `campaign_id`, `campaign_name`, `touch_type`, `touch_at`, `link_id`, `click_url` and
all three details are `null`. An `existing_user` or `test` install has them `null` too, and `network` `null` as
well.

An install has one attribution, by the first row that holds:

| #   | When                                                                               | `attribution_status` | `network`    |
| --- | ---------------------------------------------------------------------------------- | -------------------- | ------------ |
| 1   | Apple Ads claims a tap                                                             | `attributed`         | `apple_ads`  |
| 2   | A TestFlight or sandbox build                                                      | `test`               | `null`       |
| 3   | The user had your app before its version with the SDK: the SDK came with an update | `existing_user`      | `null`       |
| 4   | A Google Ads click through your tracking template                                  | `attributed`         | `google_ads` |
| 5   | Apple Ads claims an impression                                                     | `attributed`         | `apple_ads`  |
| 6   | None of these                                                                      | `attributed`         | `organic`    |

A claim of Apple Ads doesn't count for a TestFlight or sandbox build or for an existing user: rows 2 and 3 hold
for them. An install appears about an hour after its first open, already with its attribution; any later change
— a click or Apple's claim found later, a later verdict — comes again by the cursor about an hour after it
happens. So organic can still change: a Google Ads click or an Apple Ads claim that Claspr finds later turns it
into Google Ads or Apple Ads by the rows above. An Apple Ads tap that comes later can also turn Google Ads into
Apple Ads, and an install that later turns out to be an update turns into `existing_user`. A new or changed name
from your Apple Ads account (section 12) changes the install too, and it comes again the same way; a name from
your Google Ads account doesn't (above).

## 10. Privacy

- **Your instructions.** Review your terms and any applicable DPA. Disclose click collection, SDK use,
  attribution, queue storage and each network receiving data. Establish a basis for each, document the
  permissions required by law and network policies, and make withdrawal available. Explain the time
  rules in section 3, including sharing earlier events on a grant. A decision in the SDK controls only
  conversion uploads. It is not proof that the user agreed.
- **App Tracking Transparency.** Check Apple's requirements for your app. Claspr never asks for ATT. If the
  user allows tracking, the SDK sends the IDFA to `att.claspr.io`; without the permission it doesn't read
  the IDFA. How to show the prompt: section 3, step 5.
- **Privacy manifest.** The framework's `PrivacyInfo.xcprivacy` declares tracking, the domain
  `att.claspr.io` and the file timestamp API with reason `C617.1`. Don't copy its entries into your
  own manifest. Check the six data types below in the privacy report for your Xcode archive.
  The report groups data by type. Review the optional sharing choice, change time, your permission
  prompt and storage separately when preparing your App Privacy answers.
- **App Privacy answers** in App Store Connect are your decision. For the SDK, in an app that shows the ATT
  prompt, we suggest:

  | Data type             | In the SDK                                                                        | Linked to the user | Tracking | Purposes                                        |
  | --------------------- | --------------------------------------------------------------------------------- | ------------------ | -------- | ----------------------------------------------- |
  | Device ID             | The IDFA after ATT permission, the IDFV, a random device ID                       | Yes                | Yes      | Analytics; Developer's Advertising or Marketing |
  | User ID               | The user ID your app passes                                                       | Yes                | No       | Same                                            |
  | Product Interaction   | First open, launches and optional sharing choice with their times                  | Yes                | No       | Same                                            |
  | Advertising Data      | The Apple Ads token and Apple's campaign, ad group and keyword                    | Yes                | No       | Same                                            |
  | Purchase History      | The date the user first obtained your app, from StoreKit                          | Yes                | No       | Same                                            |
  | Other Diagnostic Data | Text size, appearance, contrast, reduced motion and color inversion at first open | Yes                | No       | Analytics                                       |

- **What the SDK sends**, signed with your SDK secret, to `api.claspr.io`: the first open and the launches of
  the first days with their times; the bundle ID, app version, device model, iOS version, screen, locale and
  time zone; display preferences at first open for diagnostics; random install and device IDs, the IDFV and
  your user ID; the network type; StoreKit's install context; and, in App Store builds, the Apple Ads token.
  If you supply a sharing choice, the SDK also sends the instruction, revision, previous basis for a
  denial and timestamps. The SDK keeps the latest choice on device. Claspr excludes the instruction
  record from install feeds and bucket exports. The conversion feed shows holds.
  To `att.claspr.io`: the IDFA, only after the
  permission. To `static.claspr.io`, over plain HTTP: a random install ID. Each request also carries the IP
  address. On the device, the SDK keeps a state file in Application Support and one Keychain item that doesn't
  sync.
- **What the API and the files carry.** An install's record (section 9) has the address of the ad click with
  all its parameters, any values you put in your links included, and the ad network's click ID in it (for
  Google, `gclid`, `gbraid` or `wbraid`); the device model, iOS version, locale, time zone and network type; and
  the country and region of the click and of the first open, derived from their IP addresses. It never has an IP
  address, a User-Agent or request headers. The files in your bucket (section 13) have the same records.
- **Storage and deletion.** The same deletion process covers sharing instructions and held conversions.
  Expiry alone stops delivery and leaves the record in place. Claspr stores the data in the United States; the DPA lists the sub-processors.
  Nothing is deleted automatically, also not at the end of the agreement. Claspr deletes data by hand on your
  written request to legal@claspr.io: all data of your apps, or one user's data by the exact user ID your app
  passed. Before deleting one user's data, you confirm that the app is removed from the user's device and that
  your subscription platform no longer sends the user's events (DPA section 8.2(b)). An install without a user
  ID can be deleted only with all data of your apps. A deletion of all data also stops the export to your
  bucket. The files already in your bucket are yours: Claspr's deletions don't touch them, so delete a user's
  lines there yourself, after the deletion in Claspr (section 13).

## 11. API reference

`https://manage.claspr.io/v1`, header `Authorization: Bearer <API key>`. Times are ISO 8601 in UTC. A
field the endpoint doesn't know is a 400 error. Nothing can be deleted through the API.

| Method and path                                                  | Body                                                                                                                                                                                                               | Does                                                                                                                                                                                                                                                                                                     |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /me`                                                        |                                                                                                                                                                                                                    | Returns `key_type`, `client_id`, `client_name` and `key_id` for the presented key, including clients with no apps. An operator key returns `admin` and three nulls. Responses carry `Cache-Control: no-store`.                                                                                           |
| `POST /billing/checkout`                                         | `{}`                                                                                                                                                                                                               | A Stripe page to add a card and activate your plan (section 1): `checkout_url` and `expires_at`                                                                                                                                                                                                          |
| `POST /billing/portal`                                           | `{}`                                                                                                                                                                                                               | `portal_url`: a Stripe page with your invoices, card, billing details and cancellation                                                                                                                                                                                                                   |
| `GET /billing`                                                   |                                                                                                                                                                                                                    | Your plan (section 1): `status`, `conversions_paused` and `data_paused` (section 8), the current `month` (UTC) and its attributed `installs` since the plan began, `estimated_charges_usd` (`null` without a plan), `free_installs` and `free_installs_left`, and `cancel_at`, when a canceled plan ends |
| `POST /apps`                                                     | `{"app_store_id", "bundle_id"}`                                                                                                                                                                                    | Creates an app (section 1)                                                                                                                                                                                                                                                                               |
| `GET /apps`, `GET /apps/{app}`                                   |                                                                                                                                                                                                                    | Your apps                                                                                                                                                                                                                                                                                                |
| `PATCH /apps/{app}`                                              | `{"sdk_enabled": false}`                                                                                                                                                                                           | Turns the SDK off in your installed apps at their next settings refresh, or `true` back on                                                                                                                                                                                                               |
| `GET /apps/{app}/status`                                         |                                                                                                                                                                                                                    | The app status (section 8)                                                                                                                                                                                                                                                                               |
| `POST`, `GET /apps/{app}/sdk-keys`                               |                                                                                                                                                                                                                    | Creates or lists SDK secrets                                                                                                                                                                                                                                                                             |
| `POST /apps/{app}/sdk-keys/{key_id}/revoke`                      |                                                                                                                                                                                                                    | Revokes an SDK secret                                                                                                                                                                                                                                                                                    |
| `POST /google/connect`                                           | `{}` or `{"connection_id"}`                                                                                                                                                                                        | A Google sign-in link, new or to renew a connection                                                                                                                                                                                                                                                      |
| `GET /google/connections`                                        |                                                                                                                                                                                                                    | Your Google connections and their status                                                                                                                                                                                                                                                                 |
| `POST`, `GET /ad-accounts`                                       | `{"customer_id", "login_customer_id"?, "connection_id"}`                                                                                                                                                           | Adds, updates or lists Google Ads accounts                                                                                                                                                                                                                                                               |
| `POST`, `GET /apps/{app}/links`                                  | `{"ad_account_id"}`                                                                                                                                                                                                | Creates or lists tracking links and templates                                                                                                                                                                                                                                                            |
| `PUT`, `GET /apps/{app}/ad-accounts/{ad_account_id}/conversions` | `{"enabled", "events"}`                                                                                                                                                                                            | Saves or shows the event-to-action mapping                                                                                                                                                                                                                                                               |
| `POST`, `GET /apps/{app}/webhooks/{platform}`                    | `{}`, or `{"secret"}` for RevenueCat and Superwall                                                                                                                                                                 | Sets or shows the webhook URL and secret                                                                                                                                                                                                                                                                 |
| `GET /apps/{app}/installs`, `GET /apps/{app}/conversions`        | `?cursor&limit`                                                                                                                                                                                                    | Your data (section 9)                                                                                                                                                                                                                                                                                    |
| `PUT`, `GET /apps/{app}/export`                                  | `{"enabled", "provider", "bucket", "region", "account_id", "prefix"?, "access_key_id", "secret_access_key"}`, with `region` for `aws` and `backblaze` only and `account_id` for `r2` only; or `{"enabled": false}` | Sets, stops or shows the export of installs to your bucket (section 13)                                                                                                                                                                                                                                  |
| `POST`, `GET /apple-ads-connections`                             | `{"apple_client_id", "team_id", "key_id"}`                                                                                                                                                                         | Connects an Apple Ads account or updates its connection, or lists the connections (section 12)                                                                                                                                                                                                           |

Errors are `{"error": "<code>", "field": "<field>"}`, with `details` where there is more:

| Status | Codes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 400    | `bad_request`: `field` names what is wrong; `invalid_credentials`, `no_ad_accounts` (section 12)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 401    | `unauthorized`: no key, or a revoked or unknown one                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 402    | `plan_required`: activate your plan (section 1); `details` has its `status`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 404    | `not_found`: no such object among yours                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 409    | `app_store_id_taken`, `bundle_id_taken` (the app is already in Claspr; section 1), `apps_limit` (50 apps; write to Claspr for more), `sdk_keys_limit` (revoke a secret first), `account_taken` (another Claspr client has this ad account), `platform_conflict` (the app has another platform; write to Claspr), `counting_conflict` (one action, two counting settings), `connections_limit` (10 Apple Ads connections, `failed` ones included; write to Claspr for more), `plan_exists` (your plan is on; manage it in the portal), `plan_canceled` (write to Claspr to activate it again), `no_billing_account` (activate your plan first), `account_changed`, `conflict` (send the request again; for the export, read it first: section 13) |
| 422    | `test_upload_failed` (section 6), `connection_failed` (Google refused the connection; renew it, section 4), `export_check_failed` (your bucket refused the check file; section 13)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 502    | `apple_unavailable`, `stripe_unavailable`: Apple or Stripe didn't answer; try again later                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 503    | `google_unavailable`, `google_not_configured`, `apple_ads_not_configured`, `billing_not_configured`, `unavailable`: try again later; for the export, read it first (section 13)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

## 12. Connect Apple Ads (optional)

Without a connection, Claspr attributes installs to Apple Ads all the same, but without the names of your
campaigns, ad groups, keywords and ads (section 9). For the names, give Claspr access to your Apple Ads account
through the Apple Ads API:

1. An administrator of your Apple Ads account invites a separate Apple Account as a new user: Account Settings →
   User Management → Invite Users. Any role with access to the API works; Claspr only reads, so we recommend API
   Account Read Only. The invited user accepts the invitation.
2. Signed in as that user: Account Settings → API. Paste Claspr's public key and click Save:

   ```
   -----BEGIN PUBLIC KEY-----
   MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEfrSN3fLw0lwah+2O03gY4GEteh8z
   JmswdEqzBUReTwm5k7opYV5g+i3CQN00zGH+FOYga8MKJGO+DySMjExI/w==
   -----END PUBLIC KEY-----
   ```

   Apple then shows the user's `clientId`, `teamId` and `keyId`.

3. Send them to Claspr, `clientId` as `apple_client_id`:

   ```sh
   claspr apple-ads connect --apple-client-id "$APPLE_CLIENT_ID" --team-id "$TEAM_ID" --key-id "$APPLE_KEY_ID" --json
   claspr apple-ads connections list --json
   ```

Claspr checks the IDs with Apple before it saves them. The `201` response is the connection: `connection_id`,
`status` (`active`), the three IDs, the Apple Ads accounts the user reaches (`ad_accounts`: `ad_account_id`,
`org_id`, `name`, `roles`), `last_error`, `last_error_at`, `created_at` and `updated_at`. Nothing is saved when the
answer is:

- `400 invalid_credentials`: Apple refused the IDs. The key isn't saved under this user, or an ID is wrong;
- `400 no_ad_accounts`: the user reaches no Apple Ads account;
- `502 apple_unavailable`: Apple didn't answer; send the request again later.

The same `apple_client_id` sent again updates its connection and makes it `active` again: `200`. A connection
covers every Apple Ads account its user reaches; you can have up to 10 connections, `failed` ones included (for
more, write to Claspr). `GET /apple-ads-connections` lists them: `{"connections": […]}`.

The names appear within minutes to hours after you connect: Claspr loads them every 5 minutes, up to 10 names a
pass, and reads each again once a day. It takes them only from a campaign that promotes the install's app, by its
App Store ID (section 1): the names of a campaign that promotes another app stay `null`. A new or changed name
brings its installs again (section 9).

To disconnect, remove the API user you invited for Claspr from your Apple Ads account. The next time Claspr asks
Apple, the connection turns `failed`, with `last_error` and `last_error_at`; it does so too whenever Apple refuses
Claspr's sign-in with the connection's IDs. Apple's temporary failures don't fail it: Claspr asks again later. The names already loaded stay. To connect again, repeat the steps above.

## 13. Export to your bucket (optional)

Claspr can also write an app's installs as files to a storage bucket of yours, about once an hour: the same records
as `GET /v1/apps/{app}/installs` (section 9). Only installs go there; conversions are in the API only. The bucket
can be on Amazon S3, Google Cloud Storage, Cloudflare R2 or Backblaze B2. Claspr writes with a key that you create,
and where the provider allows it, the key can only write. Each app has its own export. Without a plan (section 1)
Claspr writes no installs; once you activate it, the export goes on where it stopped.

1. Create a key for the bucket:
   - **Amazon S3** (`aws`): an IAM user with only this policy, and an access key of that user. Without a prefix,
     the resource is `arn:aws:s3:::<bucket>/*`.

     ```json
     {
       "Version": "2012-10-17",
       "Statement": [
         {
           "Effect": "Allow",
           "Action": "s3:PutObject",
           "Resource": "arn:aws:s3:::<bucket>/<prefix>/*"
         }
       ]
     }
     ```

   - **Google Cloud Storage** (`gcs`): a service account with the role Storage Object Creator
     (`roles/storage.objectCreator`) on the bucket, and an HMAC key of that service account: Cloud Storage →
     Settings → Interoperability. Its access ID and secret are the key. In an organization created on or after
     May 3, 2024, the organization policy `iam.disableServiceAccountKeyCreation` blocks HMAC keys by default: your
     administrator turns it off for the project.
   - **Cloudflare R2** (`r2`): an R2 API token with Object Read & Write, for this bucket only; R2 has no
     write-only permission. The key is the Access Key ID and the Secret Access Key for S3 clients that Cloudflare
     shows with the token when you create it, not the token's value. `account_id` is your Cloudflare account ID.
     Buckets in the EU jurisdiction aren't supported.
   - **Backblaze B2** (`backblaze`): an application key with the `writeFiles` capability, for this bucket only.
     Its `keyID` and `applicationKey` are the key. `region` is the part of the bucket's S3 endpoint
     `s3.<region>.backblazeb2.com`, such as `us-west-004`.
2. Read the current destination with `claspr export get --app "$APP_KEY" --json`. For a new destination,
   prepare `destination.json` with its non-secret fields. Use the access key ID issued by your provider.

   ```json
   {
     "provider": "aws",
     "bucket": "example-claspr",
     "region": "us-east-1",
     "prefix": "claspr",
     "access_key_id": "EXAMPLEACCESSKEY1234"
   }
   ```

   Save the secret access key to a private file and set `PRIVATE_SOURCE` to its path. Review the
   destination and history transfer before confirming. Re-read the setting afterward.

   ```sh
   claspr export set --app "$APP_KEY" --file destination.json --secret-in "$PRIVATE_SOURCE"
   claspr export get --app "$APP_KEY" --json
   ```

   `provider` is `aws`, `gcs`, `r2` or `backblaze`. `bucket` is the bucket's name: 3–63 lowercase letters,
   digits, `.` and `-`, starting and ending with a letter or a digit. `region`, the bucket's region, is required
   for `aws` and `backblaze`, and `account_id` for `r2`; leave each out for the other providers. A missing one,
   or one that the provider doesn't take, is a `400` error that names the field. `prefix` is optional: a folder in
   the bucket, such as `claspr` or `exports/claspr`, of letters, digits, `.`, `_` and `-`, with `/` between
   folders but not at the start or the end, up to 200 characters; a folder doesn't start with `.`. Without it, the
   files start at the bucket's root.

Claspr first writes a check file, `<prefix>/<app ID>/_claspr/check-<time>-<random>.txt`; you can delete it. If
the storage refuses it, nothing is saved, and the answer is `422 export_check_failed` with the storage's HTTP
status and error code: `{"error": "export_check_failed", "details": [{"status": 403, "code": "AccessDenied"}]}`.
When the storage doesn't answer, `status` is `null` and `code` is `network` or `timeout`; a code that Claspr
can't read is `unknown`. A wrong `region` gives `301` with `PermanentRedirect` or `400` with
`AuthorizationHeaderMalformed`. The `200` response is the setting, as `GET` shows it. Claspr keeps the secret
encrypted and never shows it again.

If `PUT …/export` answers `503` or doesn't answer in time, you can't tell whether your change was saved; a
`409 conflict` means that another change came in meanwhile and yours wasn't saved. In each case, read
`GET …/export` first and compare it with what you meant to set: send the `PUT` again only if your change isn't
there, so that a repeat doesn't undo a newer change.

**Files.** The first files come within minutes and hold the app's whole history; a long history takes several
runs, 5 minutes apart. Then, about once an hour, Claspr writes the installs that are new or changed since the last
file. An install comes to the API about an hour after it changes (section 9), so it reaches your bucket about one to
two hours after the change. A file is JSON Lines compressed with gzip: one install per line, the record of section
9, up to 100 000 lines and about 32 MB; with nothing new, there is no file. The path:

```
<prefix>/<app ID>/installs/dt=2026-12-09/h=14/20261209T140512Z-3f9a2c1d-1.jsonl.gz
```

`dt` and `h` are the day and the hour of the export in UTC. The name is the export's time in UTC, a random part
and the file's number in the export. Claspr only adds files: it never reads, changes or deletes the files in your
bucket.

**Keep the last copy of each `install_id`.** A changed install comes again in a later file (section 9), so one
`install_id` can be in several files: the copy with the latest `changed_at` is the current one, and of two copies
with the same `changed_at`, the one in the later file. If writing a file fails, Claspr tries again about an hour
later, from the first install not yet written. A line can also repeat: when Claspr can't be sure that a file was
written, after a timeout for example, it writes those installs again. A name from your Google Ads account that
Claspr loads after an install's file was written, or a renamed campaign, never brings the install again, neither
as a file nor by the API's cursor: only a new read of the API from the start shows the current name (section 9). A
new or changed name from your Apple Ads account brings its installs again (section 12).

**State.** `GET /v1/apps/a_…/export` shows the setting without the secret: `enabled`, `provider`, `bucket`,
`region`, `account_id`, `prefix`, `access_key_id`, `created_at` and `updated_at`. `last_success_at` and
`last_file` are the time and the path of the last file written. `last_error` is the last failure, a refusal of
your storage or no answer from it: `at`, `status` and `code`, as for the check file, or `null`. A later file
doesn't clear it, only a new `PUT` with `"enabled": true` does, so compare its `at` with `last_success_at`. Claspr
doesn't notify you of errors. Without a setting, the answer is `404`.

**Stop and change.** `{"enabled": false}`, with no other field, stops the export and keeps the setting. To start
again, send the whole setting with `"enabled": true` and the key: the export goes on where it stopped. Another
provider, bucket, region, account ID or prefix starts over: the new location gets the whole history. A new key for
the same location goes on where it was. For up to about 15 seconds after Claspr confirms a stop or a change of
location with its `200` answer, at most one file per app may still arrive at the old location.

**A deleted user.** After Claspr deletes one user's data on your request (section 10), new files don't have that
user's installs. For up to about 15 seconds after Claspr confirms the deletion, at most one file per app may still
bring them. The files in your bucket are yours, and Claspr's deletions don't touch them: to remove the user there,
delete their lines yourself, after the deletion in Claspr.

**Tables over the files.** Two examples to adapt to your bucket, prefix, app and names. The BigQuery one was run
over a live export; the Athena one wasn't. Each has a view with the current copy of each install: the latest
`changed_at`, and on a tie the copy in the later file, by the file's path.

In Athena, for a bucket on Amazon S3; times are ISO 8601 text, and `from_iso8601_timestamp` makes them
timestamps. Athena runs one statement at a time: run the `CREATE EXTERNAL TABLE`, then the `CREATE VIEW`.

```sql
CREATE EXTERNAL TABLE claspr_installs (
  install_id string, bundle_id string, customer_user_id string, idfv string, idfa string,
  att_status string, attribution_status string, reinstall boolean, network string,
  campaign_id string, campaign_name string, touch_type string, touch_at string,
  first_open_at string, install_at string, link_id string, click_url string,
  app_version string, build string, environment string, deep_link string,
  google_ads_details struct<ad_group_id:string, ad_group_name:string, ad_id:string, ad_name:string,
    keyword_id:string, keyword_name:string, match_type:string, campaign_type:string,
    network:string, device:string, click_country:string, click_region:string>,
  yahoo_jp_ads_details struct<ad_group_id:string, ad_group_name:string, ad_id:string, ad_name:string,
    keyword_id:string, keyword_name:string, match_type:string, click_country:string, click_region:string>,
  apple_ads_details struct<ad_group_id:string, ad_group_name:string, ad_id:string, ad_name:string,
    keyword_id:string, keyword_name:string, match_type:string, placement:string,
    country_or_region:string, conversion_type:string>,
  device_data struct<model:string, os_version:string, locale:string, timezone:string, net_type:string>,
  location_data struct<country:string, region:string>,
  changed_at string
)
PARTITIONED BY (dt string, h int)
ROW FORMAT SERDE 'org.apache.hive.hcatalog.data.JsonSerDe'
LOCATION 's3://example-claspr/claspr/a_…/installs/'
TBLPROPERTIES (
  'projection.enabled' = 'true',
  'projection.dt.type' = 'date',
  'projection.dt.format' = 'yyyy-MM-dd',
  'projection.dt.range' = '2026-12-01,NOW',
  'projection.dt.interval' = '1',
  'projection.dt.interval.unit' = 'DAYS',
  'projection.h.type' = 'integer',
  'projection.h.range' = '0,23',
  'projection.h.digits' = '2',
  'storage.location.template' = 's3://example-claspr/claspr/a_…/installs/dt=${dt}/h=${h}/'
);

CREATE OR REPLACE VIEW claspr_installs_latest AS
SELECT * FROM (
  SELECT *, row_number() OVER (PARTITION BY install_id ORDER BY changed_at DESC, "$path" DESC) AS rn
  FROM claspr_installs
)
WHERE rn = 1;
```

In BigQuery, for a bucket on Google Cloud Storage; `h` is text there, such as `07`:

```sql
CREATE EXTERNAL TABLE `my-project.claspr.installs` (
  install_id STRING, bundle_id STRING, customer_user_id STRING, idfv STRING, idfa STRING,
  att_status STRING, attribution_status STRING, reinstall BOOL, network STRING,
  campaign_id STRING, campaign_name STRING, touch_type STRING, touch_at TIMESTAMP,
  first_open_at TIMESTAMP, install_at TIMESTAMP, link_id STRING, click_url STRING,
  app_version STRING, build STRING, environment STRING, deep_link STRING,
  google_ads_details STRUCT<ad_group_id STRING, ad_group_name STRING, ad_id STRING, ad_name STRING,
    keyword_id STRING, keyword_name STRING, match_type STRING, campaign_type STRING,
    network STRING, device STRING, click_country STRING, click_region STRING>,
  yahoo_jp_ads_details STRUCT<ad_group_id STRING, ad_group_name STRING, ad_id STRING, ad_name STRING,
    keyword_id STRING, keyword_name STRING, match_type STRING, click_country STRING, click_region STRING>,
  apple_ads_details STRUCT<ad_group_id STRING, ad_group_name STRING, ad_id STRING, ad_name STRING,
    keyword_id STRING, keyword_name STRING, match_type STRING, placement STRING,
    country_or_region STRING, conversion_type STRING>,
  device_data STRUCT<model STRING, os_version STRING, locale STRING, timezone STRING, net_type STRING>,
  location_data STRUCT<country STRING, region STRING>,
  changed_at TIMESTAMP
)
WITH PARTITION COLUMNS (dt DATE, h STRING)
OPTIONS (
  format = 'NEWLINE_DELIMITED_JSON',
  compression = 'GZIP',
  ignore_unknown_values = TRUE,
  uris = ['gs://example-claspr/claspr/a_…/installs/*'],
  hive_partition_uri_prefix = 'gs://example-claspr/claspr/a_…/installs'
);

CREATE OR REPLACE VIEW `my-project.claspr.installs_latest` AS
SELECT * EXCEPT (file_name, rn) FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY install_id ORDER BY changed_at DESC, file_name DESC) AS rn
  FROM (SELECT *, _FILE_NAME AS file_name FROM `my-project.claspr.installs`)
)
WHERE rn = 1;
```

## 14. Connect Meta Ads

The same installation choice applies to Meta. Claspr withholds the entire event during a hold.
Review the website event source, click identifier, browser details and any IP address with your
privacy team before activation. Facebook Login does not indicate the app user's choice.

Meta Ads web-to-app campaigns use your Claspr link as the Website URL and open your app's App Store page. Claspr matches the click to an install and sends your mapped events through Conversions API (CAPI). This route needs the Claspr SDK and your subscription webhook; Facebook SDK and Meta Pixel are not required. Use one Meta ad account and one dataset per Claspr app. The same ad account can serve several apps of your organization, each with its own connection and dataset.

### Authorize Meta and choose resources

Prepare a web dataset in Meta Events Manager and make sure your Facebook account can grant access to the intended Business Portfolio, ad account and dataset. If the dataset restricts website traffic, allow `click.claspr.io`. Claspr must have its Meta business integration configured and approved for external clients before this flow is available. You do not need to register your own Meta developer app or generate access tokens for this connection.

1. Start Facebook Login for Business. In an interactive terminal Claspr opens the browser; `--no-open --json` returns `authorize_url` for a person to open. The sign-in link works for 10 minutes.

   ```sh
   claspr meta-ads connect --app "$APP_KEY" --no-open --json
   ```

2. Open `authorize_url`, sign in to Facebook, choose your Business Portfolio and allow Claspr access to the intended ad account and dataset. The browser finishes with **Authorized**. This only authorizes access; return to the CLI to select the resources. Tokens stay on the Claspr server.
3. Read available resources. If `account_id_required=true`, copy your ad account ID from Ads Manager and repeat with `--account-id` to verify it. Meta does not always return an explicit list of account IDs in its grant.

   ```sh
   claspr meta-ads resources --app "$APP_KEY" --json
   claspr meta-ads resources --app "$APP_KEY" --account-id "$META_ACCOUNT_ID" --json
   ```

4. Bind the chosen account and dataset. Use the same dataset in your ad set.

   ```sh
   claspr meta-ads bind --app "$APP_KEY" --account-id "$META_ACCOUNT_ID" --dataset-id "$META_DATASET_ID" --json
   claspr meta-ads status --app "$APP_KEY" --json
   ```

The account ID may include the `act_` prefix. The dataset ID is decimal digits. The binding response includes the Claspr `ad_account_id`, `website_url`, `url_parameters`, `enabled`, last accepted event time and the last successful campaign-name sync. New connections have `enabled=false`. A reconnect requires both `connect` and `bind` with the same account and dataset; it replaces the server credential, clears a sending pause and preserves the link, mapping and activation time. A different destination returns a conflict. After an interrupted bind, read status before repeating `bind` with the same destination. Starting another `connect` replaces the unfinished sign-in for that app and keeps the existing binding working.

Claspr verifies the token and read access to both resources. A successful setup does not prove CAPI delivery; confirm the first real event in Events Manager. If Meta expires or revokes the grant, repeat connect and bind. To revoke access yourself, use `revoke_access_url` from status or Meta Business Settings → Connected apps. Removing the Claspr integration there can affect your other apps in the same Business Portfolio.

### Configure the ad

In Ads Manager choose Sales and Website as the conversion location. Use the returned `website_url`, such as `https://click.claspr.io/abcdefgh`, as the Website URL. Paste this into URL parameters:

```text
c={{campaign.id}}&ag={{adset.id}}&cr={{ad.id}}&src={{site_source_name}}&pl={{placement}}&media_type={{media_type}}
```

Meta adds `fbclid` to real clicks. Keep it unchanged. `media_type` is available for Advantage+ catalog ads; an empty or unexpanded value becomes `null`. The URL leads through a short Claspr page to the App Store. Verify the actual link from an ad on an iPhone in Facebook or Instagram.

Claspr reads current campaign names, including renames, about once an hour. It keeps the last successful names if Meta cannot answer. Install records use `network=meta_ads`, the current `campaign_name` and `meta_ads_details` with `ad_set_id`, `ad_id`, `site_source_name`, `placement` and `media_type`. Each ID is a string. Other networks' details are `null`. Bucket files use the name known when that record is written; a rename alone does not resend a previous install file.

### Choose and enable events

Read the current mapping, then create `mapping.json` containing only `enabled` and all seven `events` keys. The defaults are shown below with sending enabled deliberately:

```json
{
  "enabled": true,
  "events": {
    "install": "Lead",
    "trial_started": "StartTrial",
    "trial_qualified": null,
    "trial_converted": "Purchase",
    "subscription_started": "Purchase",
    "subscription_renewed": "Purchase",
    "one_time_purchase": "Purchase"
  }
}
```

```sh
claspr meta-ads conversion-map get --app "$APP_KEY" --json
claspr meta-ads conversion-map set --app "$APP_KEY" --file mapping.json --dry-run --json
claspr meta-ads conversion-map set --app "$APP_KEY" --file mapping.json --json
```

`null` disables that event. A string names a standard or custom Meta event, with case preserved: `Purchase` is the standard purchase event; `purchase` would be a different custom event. Claspr accepts names of up to 50 ASCII characters starting with a letter, using letters, digits, underscores and internal spaces. If both trial start and trial qualification are enabled, give them different names. Saving replaces the full map. `--dry-run` validates the file locally.

Every transition from disabled to enabled starts new planning at that activation time. It does not backfill older events. A fresh payment can belong to an older install: Claspr does not limit delivery by the age of its original Meta click. Events already frozen retain their original mapping and ID. To pause delivery set `enabled=false` in the same complete mapping. Re-enabling continues frozen deliveries that have not expired and plans new events from the new activation time.

Use the exact same case-sensitive customer user ID in the Claspr SDK and your subscription platform. Claspr sends events only for matched, admitted Meta installs. Four payment event types that describe the same transaction produce one purchase according to the subscription-source deduplication rules.

### Delivery and diagnostics

A website CAPI event contains `event_name`, the original `event_time`, stable `event_id`, `action_source=website`, and the URL of the matched click without query parameters. Its `user_data` includes `fbc` built from the original `fbclid` and first-seen time, the browser User-Agent and the public IP of that same click when available. Purchase events include the positive USD amount from the subscription source. Claspr does not send an IDFA, `fbp`, email, phone, anonymous SDK ID or `extinfo` in this integration.

CAPI accepts events for up to seven days after the event itself. Claspr retains the original event ID and request bytes on retry. Three unanswered requests leave the event in `review` instead of retrying indefinitely. A token or permission refusal pauses this app's connection; use `meta-ads status`, fix access and repeat `connect` and `bind`. Campaign-name failures appear separately and preserve the last successful dictionary.

Check a real install and payment in the Claspr feeds and the selected dataset's ordinary Events Manager overview. A conversion's `state=done` means CAPI accepted it. Ads Manager attribution is a separate observation governed by the ad set's attribution window and Meta's matching. CAPI acceptance alone does not establish that the ad received credit.

The API operations are `POST /v1/apps/{app}/meta-ads/connect`, `GET /v1/apps/{app}/meta-ads/resources`, `GET` and `PUT /v1/apps/{app}/meta-ads`, and the existing `GET` and `PUT /v1/apps/{app}/ad-accounts/{ad_account_id}/conversions`. Meta binding PUT takes only `account_id` and `dataset_id`; provider tokens stay on the server. Meta mapping events are strings or `null` at the API boundary.
