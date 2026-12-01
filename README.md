# Artifacts: Whose Traffic Is It Anyway? A Privacy Audit of Samsung's Tizen TV Platform

## Devices used in this study

- `device/tv.json`: 32-inch Samsung Frame TV (2023)
- `device/m70b.json`: 32-inch Samsung Smart Monitor M7 (M70B)
- `device/m70f.json`: 32-inch Samsung Smart Monitor M7 (M70F)

## App Corpus

`corpus/catalog.csv` apps and their metadata.

| Column | Description |
|---|---|
| `app_id` | Store app ID |
| `app_name` | App name |
| `category` | Store category |
| `publisher` | Publisher |
| `publisher_class` | `samsung` or `third_party` |
| `acquired` | `true` if acquired |
| `flow_results` | `true` if a flow analyzer, web or .NET, produced results |
| `web_flow_results` | `true` if the web (JavaScript) flow analyzer produced results |

`corpus/samsung-apps.csv` lists the first-party apps acquired from the TV.

| Column | Description |
|---|---|
| `app_id` | App directory name |
| `root` | `read_only` (`/usr/apps`) or `writable` (`/opt/usr/apps`) |
| `class_basis` | Basis of first-party status: `samsung_certificate`, `read_only_firmware`, `firmware_path_reference` or `manual` |
| `flow_results` | `true` if a flow analyzer produced results |

`corpus/corpus.ipynb` notebook with statistics.

## Evaluation

`evaluation/examples/quic-ack-only.json` the one session not decrypted, with its outbound QUIC packets.

| Key | Description |
|---|---|
| `app`, `store_id` | App name and store app ID |
| `session`, `stream` | Run phase and capture stream |
| `transport`, `sni`, `server` | Transport, server name and server address |
| `records` | Outbound packets |
| `verdict` | `not decrypted` |
| `packets` | Each packet's capture frame, QUIC frame types and protocol layers |

## RQ1 Results

`rq1-static-analysis/rules/dotnet-sources.csv` source rules of the .NET flow analyzer.

| Column | Description |
|---|---|
| `source` | .NET method or property getter (`get_`). |
| `key` | Value of argument 0 that makes the call a source |
| `output` | Value output: `return`, `1`, `ref` or `StringBuilder` |
| `class` | Data class |

`rq1-static-analysis/rules/dotnet-sinks.csv` sink rules of the .NET flow analyzer.

| Column | Description |
|---|---|
| `sink` | .NET method |
| `arguments` | Arguments checked: `0`, `0..1`, `all` or `none` |
| `instance` | `true` if the object the method is called on is also checked |
| `category` | `NETWORK`, `LOG`, `FILE`, `STREAM`, `IPC`, `PERSISTED_PREFERENCE`, `PROCESS` or `BLUETOOTH` |

`rq1-static-analysis/rules/dotnet-stream-origins.csv` calls that open a stream. 

| Column | Description |
|---|---|
| `call` | .NET method or constructor (`.ctor`) |
| `category` | `NETWORK` or `FILE` |

`rq1-static-analysis/rules/web-sources.csv` source rules of the web flow analyzer.

| Column | Description |
|---|---|
| `id` | Rule ID |
| `source` | Member path, constructor or global. |
| `key` | Value of argument 0, event name or URL part that makes it a source |
| `output` | CodeQL access path from the source to the value |
| `class` | Data class |

`rq1-static-analysis/rules/web-sinks.csv` sink rules of the web flow analyzer.

| Column | Description |
|---|---|
| `sink` | Called function |
| `key` | Value of argument 0 that makes the call a sink |
| `arguments` | Arguments checked: `0`, `1`, `0..1`, `all`, `value` or `n.headers` |
| `kind` | `network`, `storage`, `ipc`, `log`, `html_write` or `cross_file_argument` |

`rq1-static-analysis/tables/readers-by-class.csv` static reads by data class.

| Column | Description |
|---|---|
| `class` | Data class key |
| `label` | Class label |
| `first_party_apps` / `first_party_base` | First-party TV apps that read the class / with flow results |
| `third_party_apps` / `third_party_base` | Third-party store apps that read the class / with flow results |
| `third_party_library_apps` | Third-party apps whose read is in a third-party library file |
| `third_party_web_base` | Third-party apps with web flow results |

`rq1-static-analysis/tables/tizen-id-readers.csv` third-party store apps with code that reads the Tizen ID.

| Column | Description |
|---|---|
| `app_id` | Store app ID |
| `access` | `capability` (`tizen.systeminfo.getCapability` with the Tizen ID key) or `deprecated` (`tizen.systeminfo.getCapabilities().duid`) |

`rq1-static-analysis/tables/tracking-organizations.csv` organizations of the advertising or site analytics hosts in third-party store app code.

| Column | Description |
|---|---|
| `rank` | Rank by `third_party_apps` |
| `organization` | Organization name in TrackerDB |
| `third_party_apps` | Third-party store apps referencing its hosts |
| `trackerdb_organization` | Organization key in TrackerDB |
| `trackerdb_patterns` | TrackerDB patterns: `pattern (category): domain` |

Source: Organizations, patterns and categories are from the Ghostery Tracker Database (https://github.com/ghostery/trackerdb/releases/tag/202611161218).

`rq1-static-analysis/rq1.ipynb` notebook with statistics.

## RQ2 Results

`rq2-dynamic-analysis/tables/figure-linkability.csv` observed recipients of selected identifiers.

| Column | Description |
|---|---|
| `row` | Identifier label |
| `row_organizations` | Organizations that received the identifier |
| `organization` | Recipient organization |
| `organization_label` | Organization label |

`rq2-dynamic-analysis/tables/figure-recipients.csv` senders and the organizations that received their data.

| Column | Description |
|---|---|
| `sender` | Store app ID, Samsung app, platform component or broadcaster |
| `sender_group` | `store apps`, `Samsung apps`, `platform components` or `HbbTV apps` |
| `organization` | Recipient organization |
| `mechanism` | `Samsung system service`, `App code`, `SDK` or `HbbTV application` |

`rq2-dynamic-analysis/tables/linkability-edges.csv` identifiers and the organizations that received them.

| Column | Description |
|---|---|
| `identifier` | Identifier name |
| `organization` | Recipient organization |
| `parties` | Recipient party: `Samsung`, `the app's own publisher`, `third party` or `unknown owner` |

`rq2-dynamic-analysis/tables/recipients.csv` organizations that received data.

| Column | Description |
|---|---|
| `organization` | Recipient organization |
| `parties` | Recipient party: `Samsung`, `the app's own publisher`, `third party` or `unknown owner` |
| `senders` | Distinct senders (apps and platform components) |

`rq2-dynamic-analysis/examples/flows.json` observed data flows, each a request from a sender with the decrypted fields it carried.

| Key | Description |
|---|---|
| `sender` | App or service |
| `recipient` | Recipient organization |
| `host` | Recipient host |
| `encrypted` | `false` for unencrypted HTTP |
| `data` | Fields sent, each with `field`, `type` (data category) and `value` |

`rq2-dynamic-analysis/examples/identifiers.json` pseudonyms of the TV's and the study account's identifiers.

Every identifier in these files, of the TV, of the study accounts or made by an app, is a consistent pseudonym of the same format. 
A value derived from an identifier (the TIFA, the SmartThings device ID) is derived from its pseudonym.
We do not release the mapping of real identifiers to the pseudonyms.

`rq2-dynamic-analysis/rq2.ipynb` notebook with statistics.

## RQ3 Results

`rq3-privacy-controls/tables/windows.csv` observation windows of the privacy-control experiments and the ACR messages in each.

| Column | Description |
|---|---|
| `experiment` | `VIS and IBA`, `HbbTV`, `App consent`, `PSID reset` or `Post-reset setup` |
| `block` | `1`, `2`, `1 recovery check`, `2 recovery check` or `repeat test`, for VIS and IBA |
| `state` | `A` to `D`, HbbTV `on` or `off`, `accepted` or `withdrawn`, `epoch 1` to `epoch 4`, or `initial rejection`, `acceptance` or `withdrawal` |
| `vis` | VIS setting, `1` enabled and `0` disabled |
| `iba` | IBA setting, `1` enabled and `0` disabled |
| `activity` | App, input or HbbTV step |
| `fingerprints` | Fingerprint queries to Samsung's fingerprint server |
| `named` | Fingerprint server replies that named content |
| `reports` | Records sent to Samsung's ACR log service |

`rq3-privacy-controls/tables/reset-identifiers.csv` identifiers compared across the two advertising identifier resets.

| Column | Description |
|---|---|
| `identifier` | Identifier name |
| `changed` | `True` when its value changed at the advertising identifier resets |

`rq3-privacy-controls/examples/messages.json` sample of decrypted messages.

| Key | Description |
|---|---|
| `recipient` | Recipient organization |
| `host` | Recipient host |
| `encrypted` | `false` for unencrypted HTTP |
| `protocol` | `HTTP/2`, `HTTP/1.1` or `WebSocket` |
| `time_utc` | Time sent |
| `request` | Method and path |
| `vis`, `iba` | VIS and IBA settings when an ad request was sent, `1` enabled and `0` disabled |
| `data` | Fields sent, each with `field` and `value` |
| `reply` | Fingerprint server's reply, with `time_utc` and `data` |

Identifiers are consistent pseudonyms, as in RQ2's examples.
The pseudonymous PSID after the first advertising identifier reset is `DYVABQ36IUUWEAIDZL7HTKFZ7LOXMA3Y`.

`rq3-privacy-controls/rq3.ipynb` notebook with the ACR messages.

## Appendix

`appendix/api-privilege-taxonomy.csv` documented privileges of the API members.

| Column | Description |
|---|---|
| `api_family` | API family |
| `member` | API member |
| `documented_privilege` | Privilege |
| `documented_level` | `public`, `partner` or `not stated` |
| `doc_url` | Documentation page |