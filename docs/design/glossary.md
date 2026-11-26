# Domain glossary

This glossary lists the nouns (objects this codebase introduces) and the verbs
(operations applied to them). It is grouped by the layer that owns each noun,
following the order in which an order flows through the system: host platform,
orders and runs, data, models, the stored run, then diagnostics.

Paths are relative to the repository root. Atlas contract shapes are described
from the code and docs that read them, because `atlas/` is a pinned submodule.

## 1. Host platform (Go Handler)

| Noun                      | Definition                                                                                                                  | Source                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Handler                   | Host daemon. Owns loopback HTTP, the `nib://` URI scheme, preflight and jobs. Invokes Docker Compose.                       | `handler/`, entry point `handler/cmd/nib-handler/`             |
| Config                    | Host settings from `config.yaml`: listen addresses, `paths.*`, `runtime.*` including `atlas_revision`.                      | `handler/config.go`                                            |
| Local Settings            | Per-machine overrides: `data_roots` per data id, image source, registry, mirror, `weight_source`. File `nib-settings.json`. | `handler/settings.go`                                          |
| Local session             | Ownership record of the running instance (config id, instance id, pid, token, binary SHA-256).                              | `handler/lifecycle.go`                                         |
| Identity / Status         | What the Handler reports about itself. Lifecycle state is `running`, `stopping` or `restarting`.                            | `handler/lifecycle.go`, `handler/server.go`                    |
| Pairing token             | Bearer token handed to a Hub origin listed in `runtime.allowed_origins`.                                                    | `/v1/pair`                                                     |
| Install registration      | OS link for the `nib://` scheme (desktop file, launchd plist, registry key).                                                 | `handler/register_*.go`                                        |
| Resource manifest         | Trusted `runtime.yaml` (`nib.resource.v1`) defining a DataResource, ModelResource or DiagnosticsResource and its container. | `handler/internal/resources/manifest.go`                       |
| Resource container        | Image, build context, entrypoint or command, and named mounts (`data`, `catalog`, `run`, `inputs`, `forecasts`, `weights`). | `handler/internal/resources/manifest.go`                       |
| Resource snapshot / item  | Readiness of one image or weight file: `ready`, `missing`, `failed`, `preparing`, `prepared`, `unknown`.                    | `handler/resources.go`                                         |

Verbs:

- Handler: `serve`, `start`, `status`, `stop [-force]`, `restart`, `connect`,
  `uninstall`, `diagnostics` (CLI). The launchers in `bin/<os>/` wrap these and
  add `--purge`, which never touches the user's data directory.
- Pairing and control: `GET /v1/pair`, `POST /v1/control/stop`,
  `POST /v1/control/restart`, `GET /v1/identity`, `GET /v1/status`,
  `GET /v1/capabilities`, `GET /health`.
- Settings: `GET` and `PATCH /v1/settings`, `POST /v1/settings/pick`.
- Resources: `GET /v1/resources` (inspect), `POST /v1/resources/prepare` (pull
  images, copy and verify weights).

## 2. Orders, runs and triggers

| Noun                    | Definition                                                                                                                                                                                                  | Source                                                    |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Hub Selection           | A Hub catalog pick, imported as a draft Order. Checked against pinned Atlas documents.                                                                                                                      | `handler/hub_selection.go`                                |
| Order                   | Portable YAML (`nib.order.v1`) with no host paths: `order_id`, `data_id`, `event_id`, `sample_starts[]`, `models[]`, `region`, `verification`, `visualization`. Saved in `orders/`, frozen in each run.    | `handler/internal/orders/order.go`                        |
| Order revision          | SHA-256 of the normalized order. Used for optimistic concurrency and idempotency (`revision`, `execution_hash`).                                                                                            | `handler/internal/orders/order.go`                        |
| RuntimeRequest          | Normalized executable form of an Order, embedded in a Job.                                                                                                                                                  | `handler/internal/orders/package.go`                      |
| Package (legacy)        | ZIP order format. New ZIPs are rejected; ZIP-era runs stay readable. `package_id` survives as an alias of `order_id`.                                                                                       | `handler/internal/orders/package.go`                      |
| Job / Run               | One admitted execution of an order, stored in `runs/<id>/` (`job.json`, `order.yaml`, `manifest.json`, `compose-<stage>.yaml`, `logs/`).                                                                    | `handler/jobs.go`                                         |
| Batch / Sample window   | A run with several `sample_starts`. Each window runs as a child in `samples/NNN/`. A window is identified by `event_id@context_start_time`.                                                                  | `handler/triggers.go`                                     |
| Execution reservation   | In-memory FIFO slot, bounded by `runtime.max_concurrent_jobs`.                                                                                                                                              | `handler/execution.go`                                    |
| ExecutionContext        | What the host resolved for a run: data path, catalog path, image per check, weight SHA-256s.                                                                                                                | `handler/execution_preflight.go`                          |
| Preflight check         | One readiness result `{id, ok, message}`. Ids: `concurrency`, `docker`, `data`, `image:*`, `window[:n]`, `weight:*`.                                                                                        | `handler/preflight.go`                                    |
| Trigger                 | A saved order plus a standing condition that re-runs it. Stored in `nib-triggers.json`.                                                                                                                     | `handler/triggers.go`                                     |
| Dataset                 | A data source from `atlas/runtime/adapters-catalog.json` with a configured local data root.                                                                                                                 | `handler/settings.go`                                     |

State values:

- Job status: `queued`, `running`, `succeeded`, `failed`, `partial`,
  `interrupted` (a queued or running job found after a Handler restart).
- Job stage: `queued`, `preflight[:<check>]`, `read-inputs`, `<model_id>`,
  `sample i/n`, `diagnostics`, `finished`.
- Trigger: `kind` is `new_data` or `schedule`; `window_mode` is `latest` or
  `all`; `start_source` is `latest_ready` or `order`; `last_outcome` is
  `started`, `skipped` or `failed`.

Verbs:

- Order: create (`POST /v1/orders`), validate (`POST /v1/orders/validate`),
  revise (`PATCH /v1/orders/{id}` with matching `revision`), read or export
  (`GET /v1/orders/{id}[?download=1]`), delete (refused while a trigger uses
  it), import a Hub Selection (`POST /v1/orders/import-selection`), list
  options (`GET /v1/order-options`).
- Run: preflight (`POST /v1/preflight`), run a saved order
  (`POST /v1/orders/{id}/runs`, honors `Idempotency-Key`), run an ad-hoc order
  (`POST /v1/jobs`), rerun the frozen order (`POST /v1/runs/{id}/rerun`), get,
  read log, list, dashboard. Internally: admit, reserve, dispatch, execute,
  run stage, release, and reconcile on startup.
- Trigger: create, update (pause and resume via `enabled`), delete, fire now.
  A one-second tick finds due triggers; missed points are counted, never
  caught up.
- Dataset: list samples (`GET /v1/datasets/{id}/samples`), inspect
  (`POST /v1/datasets/{id}/inspect`).

## 3. Data side (Python, packaging time)

| Noun                          | Definition                                                                                                                                     | Source                                   |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Reader declaration            | Atlas `contracts/data/<id>.json`. Public index: `atlas/runtime/adapters-catalog.json`.                                                         | `atlas/`                                 |
| DataAdapter                   | ABC for a data source. `DeclaredDataAdapter` reads its facts from a `CAPABILITIES` constant.                                                   | `interfaces/data.py`                     |
| RuntimeDataAdapter            | A DataAdapter that also supplies sample windows for model runs.                                                                                | `interfaces/data.py`                     |
| MLCastZarrSource              | Shared base for the MLCast Zarr readers.                                                                                                       | `utils/mlcast_zarr.py`                   |
| DataCapabilities              | Declared facts: id, version, instrument, channels, spatial, native cadence, formats. Built from ChannelSpec, VariableSpec and SpatialSpec.     | `interfaces/data.py`                     |
| DataRequest                   | Typed YAML request: source, data dir, initial time, history steps, interval, channels, bbox.                                                   | `interfaces/data.py`                     |
| DataBundle                    | Loader result: `data[time][channel]`, source files, metadata.                                                                                  | `interfaces/data.py`                     |
| Sample listing, Window, Grid  | Dict shapes returned by runtime readers. A window holds context frames, optional target frames and provenance; a grid holds CRS and x/y axes.  | `adapters/<id>/source.py`                |

Concrete readers: `sevir`, `cma_radar`, `fy4b`, `gk2a`, `himawari9`, `mtg`,
and eight `mlcast_*` readers. `dpc_sri_geotiff` is a script-based ingest
package, not a DataAdapter.

Verbs:

- DataAdapter: `capabilities`, `validate`, `load` (local files only, never
  downloads), `inspect_sample`.
- RuntimeDataAdapter: `list_samples`, `check_window`, `read_window`.
- Module level: `adapter_for(id)`, `request_from_mapping`, `validate_request`,
  `resolve_data_dir`, `write_cma_zarr`, `write_satellite_zarr`.
- CLIs: `python -m adapters`, `python -m adapters.runtime` (reader image entry
  point), `python -m adapters.reader_probe`.
- DPC SRI ingest: `create`, `download_window`, `fetch_truth`, `attach_target`.

## 4. Model side

| Noun                                                               | Definition                                                                                                  | Source                                                    |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Model declaration                                                  | Atlas `contracts/models/<data>/<model>.json` (`nib.model.v1`): identity, weights, input, output.            | `docs/templates/model/declaration.json`                   |
| ModelAdapter / DeclaredModelAdapter                                | ABC for a model, and the subclass that reads and validates its declaration on construction.                 | `interfaces/model.py`                                     |
| ModelCapabilities, WeightSpec, InputRequirements, OutputSpecification | Value types parsed from the declaration.                                                                    | `interfaces/model.py`                                     |
| Observations / Forecast                                            | Float32 `(time, y, x)` fields with times, grid and mask. A Forecast adds `init_time` and `lead_minutes`.     | `interfaces/fields.py`                                    |
| Weights                                                            | File pinned by Hugging Face revision and SHA-256 under `artifacts/<data>/<model>/`, or embedded in the image. | `utils/weights.py`, `docs/guides/weights.md`              |
| Algorithm manifest                                                 | `nib.pysteps-lk.v1`. Takes the place of weights for pySTEPS, which has no learned weights.                   | `adapters/*/pysteps_lk/algorithm-manifest.json`           |
| Converter                                                          | Turns IRENE GeoTIFF ensemble output into a NiB forecast.                                                    | `adapters/dpc_sri_geotiff/irene_converter/`               |

Concrete models: `sevir/{nowcastnet, exprecast, wadepre}`,
`cma_radar/{nowcastnet, wadepre, pysteps_lk}`,
`mlcast_opera_plus_it_vmi/pysteps_lk`, and `dpc_sri_geotiff` IRENE (external
image) with its converter.

Verbs:

- ModelAdapter: `capabilities`, `weights`, `input_requirements`,
  `output_specification`, `validate_input`, `prepare`,
  `predict(prepared, weights_path)`.
- Fields: `validate_field`, `validate_input`, `validate_forecast`
  (`utils/model_contract.py`).
- Weights: `ensure_weights` is a development helper. The Handler copies
  weights from `paths.weight_source` and never downloads them.
- Model run: `adapters/model_runner.py` runs the stages declaration, weights,
  input, prepare, predict, output, store.
- Release: `scripts/validate-model-release.py` builds, runs offline, re-checks
  and pushes only when everything passes.

Errors: `ConstraintError` (any contract violation), `WeightsNotReady`,
`FieldUnavailable`.

## 5. Stored run (contract between containers)

| Noun             | Definition                                                                                                                                           | Source                    |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| Run manifest     | `runs/<id>/manifest.json` (`nib.run.v2`): `data`, `sample`, `observations{context, target}`, `forecasts{model: descriptor}`, `diagnostics[]`, status. | `utils/stored_fields.py`  |
| Cube descriptor  | Path, SHA-256, shape, times and grid of one NPZ cube (`values`, `mask`, `x`, `y`).                                                                   | `utils/stored_fields.py`  |
| StoredFields     | Hash-checking reader over a stored run.                                                                                                              | `utils/stored_fields.py`  |
| RunSource        | Diagnostics-side view of one run, its selected models and metric configuration.                                                                     | `diagnostics/run_source.py` |

Verbs:

- Write: `create_run` (reader writes inputs), `add_forecast` (refuses to
  overwrite), `save_manifest` (atomic).
- Read: `observations(requirements)`, `forecast`, `list_observations`,
  `get_observation`, `list_predictions`, `get_prediction`.
- RunSource: `list_groups`, `get_group`, `read_truth`, `read_forecast`.

## 6. Diagnostics: verification (`nib_verify`)

| Noun                                    | Definition                                                                                                                       | Source                                                   |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Diagnostic operation                    | One diagnostics request or retry on a run. Status `queued`, `running`, `succeeded`, `partial`, `failed`, derived `interrupted`.   | `handler/diagnostics_retry.go`                           |
| Diagnostic attempt                      | One result of kind `verification`, `visualization` or `report`, stored under `diagnostics/<kind>/<attempt_id>/`.                  | `diagnostics/__main__.py`                                |
| Report                                  | Result page that links the attempts.                                                                                             | `diagnostics/__main__.py`                                |
| VerificationConfig                      | One ruler, one roster, one metric list.                                                                                          | `diagnostics/verification/nib_verify/config/schema.py`   |
| Ruler                                   | Immutable scoring frame: ground truth, unit, time step, extent, resolution, CRS, fingerprint.                                    | same                                                     |
| Member                                  | Roster entry (a model) with leads and an active window. Append-only; retired, not removed.                                       | same                                                     |
| MetricGroup                             | A family plus items, levels (thresholds) and half-windows.                                                                       | same                                                     |
| Quantity family                         | Additive sums from which metrics are derived: `continuous`, `yes_or_no`, `moments`, `spatial`.                                    | `nib_verify/core/quantities.py`                          |
| Metric                                  | `ts` (csi), `bias`, `ets`, `pod`, `far`, `dts`; `me`, `mae`, `rmse`; `corr`; `fss`.                                              | `nib_verify/core/metrics.py`                             |
| Field / FieldAccess                     | Field provider protocol. Backends `mock`, `replay`, `http`, plus stored-run access.                                              | `nib_verify/access/`                                     |
| Catalog, PackageManifest, RunBook, MatchResult | Data and model packages, the runs to score, and pair compatibility.                                                       | `nib_verify/catalog/`                                    |
| Plan, PlannedTask, Rejection            | What will be scored and why candidates were skipped.                                                                             | `nib_verify/core/planner.py`                             |
| Store                                   | `verify.sqlite` with tables `task`, `q_*`, `obs_gap`, `run_record`, `arrival`.                                                   | `nib_verify/store/`                                      |
| Lock, Job, ConfigLibrary, Chart, Mesh, Scenario, Wire protocol | Supporting objects for the review server, reports and the synthetic feed.                                  | `nib_verify/`                                            |

Task states: `pending`, `running`, `done`, `skipped`, `failed`,
`unavailable`.

Verbs:

- Diagnostic operation: add or retry (`POST /v1/runs/{id}/diagnostics`),
  container entry point `python -m diagnostics --config` running
  `verification`, `visualization` and `write_report`.
- Config: `config create|show|list|delete|validate`, `config roster
  add|retire`, add metrics.
- Catalog: `catalog packages|runs|check|match`.
- Scoring: `plan`, `regrid` and `align_pair`, compute quantities, `run_tasks`.
- Monitoring: `probe` (records arrival of observations and forecasts).
- Results: `query`, `expansions`, `chart`, integrity series.
- Servers: `serve` (review page), `datafeed serve|check`.

## 7. Diagnostics: visualization

| Noun                                     | Definition                                                                                               | Source                                                     |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| VisualizationField                       | `(lead_time, y, x)` values, CRS, times, temporal statistic.                                              | `diagnostics/visualization/src/nib_visualization/field.py` |
| Basemap                                  | OCHA or WMO vectors, ETOPO terrain, composite and cropped views, each with source and acquisition records. | `nib_visualization/basemap.py`, `wmo_basemap.py`, `terrain.py` |
| RenderConfig / PreparedScene             | Rendering settings and a scene ready to draw.                                                            | `nib_visualization/render.py`                              |
| Run artifact manifest                    | Rendered outputs (map, animation) with checks and digests.                                               | `nib_visualization/artifacts.py`                           |
| Gallery                                  | Offline HTML index of outputs.                                                                           | `nib_visualization/gallery.py`                             |
| Viewer bundle                            | `viewer.json` plus one COG per frame.                                                                    | `diagnostics/map_visualization.py`                         |
| MapController, Layer, Playback           | Browser viewer state.                                                                                    | `diagnostics/visualization/viewer/src/`                    |

Verbs:

- Python: `validate_field`, `load_basemap`, `crop_basemap`, `prepare_scene`,
  `render_frame`, `write_animation`, `export_field_cogs`,
  `prepare_basemap_bundle`, `write_gallery`. CLI subcommands `basemap`, `map`,
  `animate`, `demo`, `cma-mock`, `gallery`.
- Viewer: `loadMapBundle`, `select(frame)`, `setLayer`, `setThreshold`,
  `exportPng`, `mountVisualization`.

## Overloaded terms

| Term    | Meanings                                                                                                         |
| ------- | ---------------------------------------------------------------------------------------------------------------- |
| Run     | Handler Job directory; `nib_verify` RunConfig and RunBook entry; `run_record` row in the verification store.      |
| Job     | Persisted Handler Job; in-memory verification server Job (`running`, `done`, `failed`).                           |
| Catalog | Atlas `adapters-catalog.json`; Hub catalog; `nib_verify` package Catalog; a reader's `--catalog` mount.           |
| Package | Legacy order ZIP (and the `package_id` alias); `nib_verify` PackageManifest.                                      |
| Field   | `interfaces.fields` Observations and Forecast; `nib_verify` Field; VisualizationField.                             |
| Level   | Verification threshold; display range in `runtime.yaml` `verification{level_min, level_max}`.                     |

## Known inconsistencies

- `config.yaml` still describes saved orders as `<package_id>.zip`.
- `docs/reference/models.md` lists four model pairings; the code has more.
- `docs/examples/evaluation.example.yaml` (`nib.eval-request.v1`) is not used
  by code, and its metric naming (`csi` with `threshold`) differs from
  MetricGroup `levels`.
