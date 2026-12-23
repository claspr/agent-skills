# Export installs to a customer bucket

1. Check `claspr billing status --json`. While `data_paused` is `true` no install files are written, so [put the plan in order](manage.md#plan-and-billing) first. Then read `claspr export get --app "$APP_KEY" --json`. Check the owner, provider, bucket, region or account ID and prefix against the customer's request. For a verified app, a `404 not_found` describes its Claspr export. For a BigQuery request with only a project and region supplied, report “Claspr destination unset. Cloud bucket existence unverified. Inputs needed are the chosen bucket name and its HMAC credential.” An existing bucket can satisfy this request.
2. For a new or changed destination, explain that the full install history will go there. A new credential for the same location continues the existing export. A request to diagnose delivery calls for reading the current setting and recent results.
3. Use the customer's connected cloud tool if it can set the agreed permissions and transfer the secret privately. Otherwise guide the owner through [their provider's exact permissions and credential fields](integration-guide.md#13-export-to-your-bucket-optional).

| Provider                     | Credential for the chosen destination                                                            | Extra field             |
| ---------------------------- | ------------------------------------------------------------------------------------------------ | ----------------------- |
| AWS S3 (`aws`)               | IAM access key limited to `s3:PutObject` on the bucket's destination prefix                      | `region`                |
| Google Cloud Storage (`gcs`) | Service-account HMAC key with Storage Object Creator on the bucket                               | None                    |
| Cloudflare R2 (`r2`)         | S3-compatible Access Key ID and Secret Access Key from a bucket-scoped Object Read & Write token | Cloudflare `account_id` |
| Backblaze B2 (`backblaze`)   | Bucket-scoped application key with `writeFiles`                                                  | `region`                |

Use `destination.json` for `provider`, `bucket`, optional `prefix`, `access_key_id` and the provider's extra field. The secret access key belongs in the protected input to `--secret-in`. The [guide](integration-guide.md#13-export-to-your-bucket-optional) includes a complete example and destination restrictions.

```sh
claspr export set --app "$APP_KEY" --file destination.json --secret-in "$PRIVATE_SOURCE" --json
```

Review the preview, then add `--yes` for the authorized change. When storage refuses the check object, `422 export_check_failed` includes the storage error and the new setting is not saved. After a timeout, 503 or conflict, read the current setting before attempting another write.

Read `export get` again. Report the saved destination and successful check-object write separately from a data file. For delivery, compare `last_file` and `last_success_at` with the previous values and destination. Compare `last_error.at` with `last_success_at` to see which is newer. If the app already has exportable history, first files usually arrive within minutes. A new install generally reaches the bucket one to two hours after its change. With no exportable changes there may be no file. This export contains installs. Use the conversion feed for conversions.

## BigQuery

Claspr writes install files to the customer's GCS bucket. For an unset export, obtain the approved bucket, prefix and HMAC credential. A project and region alone do not identify a bucket. Use `provider: gcs` and omit `region` from the destination file. BigQuery reads those files through an external table in a compatible dataset location. Use the customer's table names and the [BigQuery schema and latest-install view](integration-guide.md#13-export-to-your-bucket-optional). A new `last_file` confirms bucket delivery. A query returning the expected install from that table confirms BigQuery visibility. With Claspr CLI access alone, report the file evidence and leave the BigQuery query pending.

Meta installs use `network=meta_ads` with `meta_ads_details` and the campaign name from the latest complete sync at file creation. A later campaign rename alone does not resend the install file. The API reads the current name on each request. See [Meta setup](integration-guide.md#14-connect-meta-ads).
