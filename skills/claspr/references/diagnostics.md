# Checking delivery

Start with `claspr status --app "$APP_KEY" --json`. Record the app key, observation time and the outcome being investigated. After a partial setup, re-read only the resources relevant to the request. A command that timed out may already have changed the server state.

| Outcome | Evidence | Limits |
|---|---|---|
| SDK reaches Claspr | `last_sdk_event_at` advances after a normal launch. A clean test install generally appears in the feed after about an hour. | The timestamp and 24-hour counts cover all builds of the app. A successful build establishes compilation. |
| Campaign setup | Provider readback of the effective template, plus Google Test reaching the app's App Store page. | For actual attribution use a real install from the expected campaign and network. `last_click_at` alone also covers tests. |
| Conversion accepted | A conversion for the expected event and Google Ads account with `state=done`. | Saving the map runs a test upload. A delivery can still be pending. |
| Subscription events | `webhooks_24h.received` counts stored events, including ignored tests. An increase in `used` after a supported event confirms processing. `matched_share` is the fraction of used events linked to an install. For example, `used=1, matched_share=0` means Claspr processed one event and linked it to zero installs. With zero used events the fraction is `null`. | Compare the app's case-sensitive subscription user ID with its SDK ID when checking a match. Compare provider delivery timestamps and inspect `webhooks_auth` and `webhooks_last_invalid` for rejected or invalid deliveries. |
| Install export | `claspr export get --app "$APP_KEY" --json` returns the destination, `last_file` and `last_success_at`. | A check object confirms write access. Verify a later data file to report actual delivery. |

Use individual feeds only when the question requires records for a specific install or conversion. Both are paged in oldest-change-first order. Start from the appropriate saved cursor or advance through `next_cursor`. A record can recur after a change. For installs keep the latest version per `install_id`. Filter locally and return only the count or fields needed for the question. Raw records can include IDFA, IDFV, customer IDs and click URLs. [Data fields and cursors](integration-guide.md#9-read-your-data)

If a human completed a step and the tool cannot read it, verify via an observable delivery. Until then, report it as owner-reported with the pending check. Include when a real purchase, install or scheduled export is needed for that check.
