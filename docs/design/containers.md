# Containers

This note lists every container image the repository defines and shows where
each one runs. It complements the [glossary](glossary.md) and the
[Hub-to-map walkthrough](hub-to-map-walkthrough.md).

The repository has 14 Dockerfiles that build real images, plus the contributor
template in `docs/templates/model/Dockerfile`. The Handler only runs images
that a `runtime.yaml` resource manifest (`nib.resource.v1`) declares. There are
12 such manifests: 3 data, 8 model and 1 diagnostics. One of the model
manifests (IRENE) points at an upstream image pulled by digest instead of a
Dockerfile in this repository.

## Inventory

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryTextColor": "#1f2328", "textColor": "#1f2328", "titleColor": "#1f2328", "lineColor": "#8b949e", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f6f8fa", "clusterBorder": "#8b949e", "primaryColor": "#ffffff", "primaryBorderColor": "#8b949e", "fontSize": "14px"}}}%%
flowchart LR
    handler["`nib-handler
    (host, Go)`"]

    subgraph registered["Registered in runtime.yaml (Handler can run)"]
        direction TB
        subgraph data["Data readers"]
            r_cma["`nib-reader-cma-radar:local-v1
            adapters/cma_radar`"]
            r_sevir["`nib-reader-sevir:local-v1
            adapters/sevir`"]
            r_dpc["`nib-ingestion:dpc-sri-geotiff-local
            adapters/dpc_sri_geotiff`"]
        end
        subgraph models["Models"]
            m_cma_ncn["`nib-nowcastnet:cma-demo-embedded
            cma_radar/nowcastnet`"]
            m_cma_wad["`nib-wadepre:cma-demo-embedded
            cma_radar/wadepre`"]
            m_cma_lk["`nib-pysteps-lk:cma-1
            cma_radar/pysteps_lk`"]
            m_sev_ncn["`nib-nowcastnet:dev
            sevir/nowcastnet`"]
            m_sev_wad["`nib-wadepre:dev
            sevir/wadepre`"]
            m_sev_exp["`nib-exprecast:dev
            sevir/exprecast`"]
            m_irene["`irene-nowcast@sha256
            upstream, ghcr.io/sinapse-inpe`"]
            m_conv["`nib-irene-converter:local
            dpc_sri_geotiff/irene_converter`"]
        end
        diag["`nib-diagnostics:automatic-flow-basemap-v1
        diagnostics/Dockerfile`"]
    end

    subgraph other["Not in runtime.yaml"]
        direction TB
        inspect["`nib-reader-inspect:local-v2
        adapters/reader_probe`"]
        basemap["`basemap data layer, FROM scratch
        diagnostics/basemap.Dockerfile`"]
        opera["`OPERA pySTEPS LK
        mlcast_opera_plus_it_vmi/pysteps_lk`"]
        template["`model template
        docs/templates/model`"]
    end

    handler --> data
    handler --> models
    handler --> diag
    handler -- "Settings Inspect, built on demand" --> inspect
    basemap -. "layers copied at build" .-> diag
    script["scripts/run_arco_pysteps.py"] --> opera
    template -. "starting point for" .-> models

    classDef host fill:#ede7f6,stroke:#6f42c1,color:#1f2328
    classDef reader fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef model fill:#dafbe1,stroke:#1a7f37,color:#1f2328
    classDef diag fill:#fff1e5,stroke:#bc4c00,color:#1f2328
    classDef aux fill:#eaeef2,stroke:#6e7781,color:#1f2328,stroke-dasharray:4 3
    class handler,script host
    class r_cma,r_sevir,r_dpc reader
    class m_cma_ncn,m_cma_wad,m_cma_lk,m_sev_ncn,m_sev_wad,m_sev_exp,m_irene,m_conv model
    class diag diag
    class inspect,basemap,opera,template aux
```

| Image | Dockerfile | Purpose |
| --- | --- | --- |
| `nib-reader-cma-radar:local-v1` | `adapters/cma_radar/Dockerfile` | Lists and checks CMA CREF windows; reads one window, crops and regrids it, writes the run inputs and manifest. |
| `nib-reader-sevir:local-v1` | `adapters/sevir/Dockerfile` | Same for SEVIR VIL from an HDF5 file and `CATALOG.csv`. |
| `nib-ingestion:dpc-sri-geotiff-local` | `adapters/dpc_sri_geotiff/Dockerfile` | Lists DPC SRI GeoTIFF windows and builds a run, including raw scans and `config/irene.json`. |
| `nib-nowcastnet:cma-demo-embedded` | `adapters/cma_radar/nowcastnet/Dockerfile` | NowcastNet ONNX on CMA radar, weight embedded. |
| `nib-wadepre:cma-demo-embedded` | `adapters/cma_radar/wadepre/Dockerfile` | WADEPre ONNX on CMA radar, weight embedded. |
| `nib-pysteps-lk:cma-1` | `adapters/cma_radar/pysteps_lk/Dockerfile` | pySTEPS Lucas-Kanade on CMA radar; an algorithm manifest replaces weights. |
| `nib-nowcastnet:dev` | `adapters/sevir/nowcastnet/Dockerfile` | NowcastNet on SEVIR, weight mounted from the host. |
| `nib-wadepre:dev` | `adapters/sevir/wadepre/Dockerfile` | WADEPre on SEVIR, weight mounted from the host. |
| `nib-exprecast:dev` | `adapters/sevir/exprecast/Dockerfile` | exPreCast on SEVIR, weight mounted from the host. |
| `ghcr.io/sinapse-inpe/irene-nowcast@sha256:b4f8...` | none (upstream) | IRENE ConvGRU ensemble on DPC SRI; writes GeoTIFFs to `outputs/irene`. |
| `nib-irene-converter:local` | `adapters/dpc_sri_geotiff/irene_converter/Dockerfile` | Converts the IRENE GeoTIFF ensemble into a stored NiB forecast. |
| `nib-diagnostics:automatic-flow-basemap-v1` | `diagnostics/Dockerfile` | Diagnostics job and result viewer (see below). |
| `nib-reader-inspect:local-v2` | `adapters/reader_probe/Dockerfile` | Settings **Inspect**. Built by the Handler from the resources tree and run offline and read-only against a data folder (`handler/reader_inspect.go`). Covers every reader, including satellite and MLCast. |
| basemap data layer | `diagnostics/basemap.Dockerfile` | Maintainer-only WMO and ETOPO basemap layer copied into the diagnostics image at `/basemap/viewer`. |
| OPERA pySTEPS LK | `adapters/mlcast_opera_plus_it_vmi/pysteps_lk/Dockerfile` | Real-time ARCO OPERA pySTEPS, used only by `scripts/run_arco_pysteps.py`. |

## Containers in one run

A run starts one reader, one container per selected model, one diagnostics job
and, when the result is opened, one long-lived viewer. Model containers run
with no network. The data folder is mounted read-only. All containers share the
run directory `runs/<id>/` as their hand-off point.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryTextColor": "#1f2328", "textColor": "#1f2328", "titleColor": "#1f2328", "lineColor": "#8b949e", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f6f8fa", "clusterBorder": "#8b949e", "primaryColor": "#ffffff", "primaryBorderColor": "#8b949e", "fontSize": "14px"}}}%%
flowchart TB
    subgraph host["Host"]
        handler["`nib-handler
        :8765 API and console
        :8766 review listener`"]
        datadir[("`Data folder
        read-only`")]
        artifacts[("`artifacts/
        external weights`")]
        rundir[("`runs/RUN_ID/
        manifest.json, inputs/, forecasts/,
        diagnostics/, logs/`")]
    end

    subgraph compose["Docker Compose, one project per stage"]
        reader["`Step 1: reader container
        read-inputs stage`"]
        model["`Step 2: model containers
        one stage per model
        network none`"]
        irene["IRENE upstream"] --> conv["IRENE converter"]
        diagjob["`Step 3: diagnostics job
        python -m diagnostics`"]
    end

    viewer["`Step 4: result viewer
    nib-diagnostics-result-RUN_ID
    diagnostics_server :8767`"]

    handler -- "starts" --> reader
    datadir -- "/inputs/data" --> reader
    reader -- "inputs/*.npz, manifest.json" --> rundir

    handler -- "starts" --> model
    rundir -- "/run/inputs" --> model
    artifacts -. "/weights, SEVIR models only" .-> model
    model -- "forecasts/MODEL/fields.npz" --> rundir
    rundir -. "DPC SRI only" .-> irene
    conv -- "forecasts/irene" --> rundir

    handler -- "starts" --> diagjob
    rundir -- "/run" --> diagjob
    diagjob -- "verify.sqlite, viewer.json + COGs, report" --> rundir

    handler -- "docker run on open" --> viewer
    rundir -- "/run" --> viewer
    browser["Browser"] -- "result page" --> handler
    handler -- "proxy" --> viewer

    subgraph legend["Legend"]
        direction TB
        lg_host["Host process or browser"]
        lg_store[("Folder on the host")]
        lg_reader["Reader container"]
        lg_model["Model container"]
        lg_diag["Diagnostics container"]
        lg_solid["`Solid arrow: starts a container,
        mounts a folder or writes files`"]
        lg_dotted["`Dotted arrow: only for some
        data sources or models`"]
        lg_host ~~~ lg_store ~~~ lg_reader ~~~ lg_model ~~~ lg_diag ~~~ lg_solid ~~~ lg_dotted
    end

    classDef host fill:#ede7f6,stroke:#6f42c1,color:#1f2328
    classDef store fill:#fff8c5,stroke:#9a6700,color:#1f2328
    classDef reader fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef model fill:#dafbe1,stroke:#1a7f37,color:#1f2328
    classDef diag fill:#fff1e5,stroke:#bc4c00,color:#1f2328
    classDef note fill:#ffffff,stroke:#8b949e,color:#1f2328
    classDef notedash fill:#ffffff,stroke:#8b949e,color:#1f2328,stroke-dasharray:4 3
    class lg_host host
    class lg_store store
    class lg_reader reader
    class lg_model model
    class lg_diag diag
    class lg_solid note
    class lg_dotted notedash
    class handler,browser host
    class datadir,artifacts,rundir store
    class reader reader
    class model,irene,conv model
    class diagjob,viewer diag
```

The diagnostics image is used for two containers. The job container
(`python -m diagnostics --config <request>`) computes scores and map bundles
once per diagnostic operation. The viewer container
(`python -m diagnostics.diagnostics_server --run /run`) serves the
Visualization and Metrics tabs and is proxied through the review listener
(`handler/diagnostics_page.go`).

## Gaps

- The satellite readers (`fy4b`, `gk2a`, `himawari9`, `mtg`) and the eight
  `mlcast_*` readers have no `runtime.yaml` or reader image. They can be
  inspected but not used for inference.
- `scripts/publish-images.sh` publishes five images: diagnostics, both readers
  and the two CMA embedded models. The SEVIR models, CMA pySTEPS, DPC ingestion
  and IRENE converter are not in it, so a fresh install has to build those
  locally unless another workflow publishes them.
- The OPERA pySTEPS image has no `runtime.yaml`, so the Handler cannot select
  it.
