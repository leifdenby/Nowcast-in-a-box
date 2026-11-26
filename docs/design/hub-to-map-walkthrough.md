# From the Hub to a local forecast map

This walkthrough follows one user from the public NiB Hub at
`https://ainowcast.net/` to a nowcast that has run on their own machine and is
shown in the result viewer. Each step names the user action, the component or
Handler endpoint involved, and the [glossary](glossary.md) nouns that it
creates or changes.

Default addresses come from `config.yaml`: Handler API and console
`127.0.0.1:8765`, review listener `127.0.0.1:8766`, diagnostics container
`127.0.0.1:8767`. All paths below are relative to the folder that holds
`config.yaml`.

## Phase A: choose and export on the Hub

| # | User action | Component | Nouns |
| - | ----------- | --------- | ----- |
| 1 | Browse the catalog of data, model and diagnostic products. | Hub (browser app) | Catalog entries |
| 2 | Pick one data product and compatible model versions with **Add to selection**, optionally verification and visualization products. | Hub | [Hub Selection](glossary.md#2-orders-runs-and-triggers) |
| 3 | **Go to checkout**, resolve any blocking errors, then **Continue to export**. | Hub validation | Hub Selection |
| 4 | Click **Download selection JSON**. The browser saves `nib-hub-config.json`. | Hub | Hub Selection (file) |

Nothing reaches the user's machine except this file. The Hub page also links
to **Download the Handler package** (GitHub Releases) and to Docker's install
guide.

## Phase B: install and start the Handler

| # | User action | Component | Nouns / on disk |
| - | ----------- | --------- | --------------- |
| 5 | Install Docker Engine (Docker Desktop on macOS and Windows). | Docker | |
| 6 | Download `Nowcast-in-a-Box-<version>-<os>.zip` from GitHub Releases and extract it. | Release package | `config.yaml`, `resources/`, empty `artifacts/`, `runs/`, `orders/` |
| 7 | Run `Start NiB.<os>` (`.command`, `.sh` or `.cmd`). | `bin/<os>/` launcher, `nib-handler start` | [Handler](glossary.md#1-host-platform-go-handler), Local session, Install registration (`nib://`) |
| 8 | Run `Open NiB.<os>`. The console opens at `http://127.0.0.1:8765/`. | `GET /` (embedded console with session token) | Identity / Status |

The Dashboard shows the Handler version and Docker status
(`GET /v1/status`, `GET /v1/dashboard`).

## Phase C: point the Handler at local data

| # | User action | Component | Nouns / on disk |
| - | ----------- | --------- | --------------- |
| 9  | In **Settings**, choose the folder for the data source, for example the CMA radar folder. | `POST /v1/settings/pick` or `PATCH /v1/settings` | [Local Settings](glossary.md#1-host-platform-go-handler) `data_roots`, written to `nib-settings.json` |
| 10 | Optionally choose the container image source (official, mirror or automatic). | `PATCH /v1/settings` | Local Settings |
| 11 | Optionally click **Inspect** to open one sample with that dataset's reader. | `POST /v1/datasets/{dataset}/inspect`, reader-inspect container with `--network none` and the folder mounted read-only | [Dataset](glossary.md#2-orders-runs-and-triggers), [DataAdapter](glossary.md#3-data-side-python-packaging-time) `inspect_sample` |

## Phase D: turn the selection into an order

| # | User action | Component | Nouns / on disk |
| - | ----------- | --------- | --------------- |
| 12 | In **Orders**, choose or drop `nib-hub-config.json`. | `POST /v1/orders/import-selection` | Hub Selection becomes an unsaved [Order](glossary.md#2-orders-runs-and-triggers) draft. References are checked against the pinned Atlas release. |
| 13 | Fill in the event ID and UTC sample starts (up to `runtime.max_batch_samples`, default 32), the region centre for CMA data, and the verification and visualization settings. Sample windows come from the reader. | `GET /v1/order-options`, `GET /v1/datasets/{dataset}/samples` | Order fields `event_id`, `sample_starts`, `region`, `verification`, `visualization`; Sample window |
| 14 | **Validate draft**, then **Save defaults**. | `POST /v1/orders/validate`, `POST /v1/orders` | Order and Order revision, saved as `orders/<order_id>.yaml` |
| 15 | **Check readiness**. | `POST /v1/preflight`, `GET /v1/resources`, `POST /v1/resources/prepare` | Preflight checks, ExecutionContext, Resource snapshot. Missing images are pulled; external weights are copied from `paths.weight_source` into `artifacts/<data>/<model>/` and checked against their SHA-256. |

## Phase E: run

| # | User action | Component | Nouns / on disk |
| - | ----------- | --------- | --------------- |
| 16 | **Start new run**. | `POST /v1/orders/{order_id}/runs` with an `Idempotency-Key` | [Job / Run](glossary.md#2-orders-runs-and-triggers) in `runs/<YYYYMMDDTHHMMSSZ-hex>/`: `job.json`, frozen `order.yaml` |

The Handler then works through the job stages without the browser:

1. **preflight**: repeats the readiness checks. An earlier green result is not
   a bypass.
2. **read-inputs**: starts the data reader container, which calls
   `read_window` and `create_run`. Writes the
   [run manifest](glossary.md#5-stored-run-contract-between-containers)
   `manifest.json` and `inputs/context.npz` (and `inputs/target.npz` when
   future observations exist).
3. **one stage per model**: starts each model container with
   `network_mode: none`, a read-only root and read-only inputs and weights.
   `model_runner` validates input, calls `prepare` and `predict`, validates
   the [Forecast](glossary.md#4-model-side) and calls `add_forecast`, which
   writes `forecasts/<model>/fields.npz`.
4. **diagnostics**: if the order selected verification or visualization, the
   Handler starts a [Diagnostic operation](glossary.md#6-diagnostics-verification-nib_verify)
   in the diagnostics container. Results go to
   `diagnostics/<kind>/<attempt_id>/`; the operation's request, status and log
   go to `logs/diagnostics-<id>/`.
5. **finished**: status `succeeded`, or `partial` if diagnostics failed while
   forecasts were saved, or `failed` with `failure_stage` in the manifest.

Batch runs repeat stages 2 and 3 per window in `samples/NNN/`. Stage logs are
in `logs/<stage>.log` (`GET /v1/jobs/{id}/log`). Progress is visible through
`GET /v1/runs/{id}` and the console's run detail.

## Phase F: view the result

| # | User action | Component | Nouns |
| - | ----------- | --------- | ----- |
| 17 | Open the result from run detail. | Review listener `127.0.0.1:8766`, `GET /v1/runs/{id}/files/{entry}`, proxied to the diagnostics viewer container on `127.0.0.1:8767` | Report |
| 18 | Use the **Visualization** tab: map with playback, layers and thresholds. | Embedded map viewer reading `viewer.json` and one display COG per forecast time | [Viewer bundle](glossary.md#7-diagnostics-visualization), MapController |
| 19 | Use the **Metrics** tab: scores by lead time and query. | Verification server API under `/api/` | VerificationConfig, Metric, Store (`verify.sqlite`) |

Viewing is read-only and never starts computation.

## Phase G: iterate

| # | User action | Component | Effect |
| - | ----------- | --------- | ------ |
| 20 | Retry or add diagnostics on a finished run. | `POST /v1/runs/{id}/diagnostics` | New Diagnostic operation in the same run, using saved Forecasts. No inference. |
| 21 | **Repeat inference** of a historical run. | `POST /v1/runs/{id}/rerun` | New run from the frozen `order.yaml` with the current local folders and resources. |
| 22 | Optionally schedule the saved order. | `POST /v1/triggers` | [Trigger](glossary.md#2-orders-runs-and-triggers) in `nib-triggers.json` |

## Gaps and open questions

- **The deployed Hub only exports.** The bundle served by
  `https://ainowcast.net/` (`/assets/index-lvBfFelZ.js`, fetched 2026-11-26)
  says "Hub exports. Runtime executes." It mentions the Handler only as text
  explaining `POST /v1/orders/import-selection`. It contains no
  `127.0.0.1:8765`, no `/v1/pair`, no `/v1/preflight`, no `/v1/jobs` and no
  `nib://connect`. The only route from this Hub to a run is the file download
  in step 4 and the import in step 12.
- **The Hub origin is not trusted.** `runtime.allowed_origins` in
  `config.yaml` lists `http://127.0.0.1:8000`, `http://127.0.0.1:5173` and
  `https://www.wmc-bj.net`, but not `https://ainowcast.net`. If that Hub ever
  tried browser pairing, `/v1/pair` would refuse it. The file import works
  without pairing because the console is same-origin.
- **The Hub still offers a ZIP the Handler rejects.** The bundle offers
  **Export the validated ZIP** (containing `selection.json` and per-product
  configuration). The Handler answers "ZIP packages are no longer accepted"
  (`handler/orders_http.go`). Only `nib-hub-config.json` imports.
- **Docs describe a different Hub.** `docs/guides/automatic-diagnostics.md`
  ("Browser workflow") and `docs/guides/cma-demo.md` ("Hub flow") describe a
  Hub with Local and Cloud modes, Checkout and Runs pages that connect to the
  Handler and start jobs directly. The Handler still serves the endpoints for
  that flow (`/v1/pair`, `/v1/preflight`, `/v1/jobs`), but the deployed Hub
  bundle does not call them. Whether that flow belongs to a local
  development Hub or is retired is not settled by this repository.
- **README omits newer pairings.** The "Supported data" table pairs
  `cma_radar` only with NowcastNet. The code also has `cma_radar/wadepre`,
  `cma_radar/pysteps_lk`, `mlcast_opera_plus_it_vmi/pysteps_lk` and IRENE on
  `dpc_sri_geotiff`, and lists none of the `mlcast_*` readers.
