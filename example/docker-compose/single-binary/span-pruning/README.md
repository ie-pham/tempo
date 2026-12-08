# Span pruning test environment

A small Tempo that generates traces for testing **span pruning** in Grafana: the **Pruned** badge in the trace view header, and the **Show N spans** drawer. You don't need to know anything about Tempo or k6. Docker is the only requirement.

It starts two containers:

- **Tempo** (published `grafana/tempo` image, span pruning turned on) on `http://localhost:3200`.
- **A trace generator** that sends a new test trace every 1-3 seconds.

Grafana isn't included. Use the Grafana you're reviewing (for example, a local build of the PR branch).

## Start

```console
docker compose up -d
```

Wait about 30 seconds so some traces are stored.

## Connect Grafana

Add a Tempo data source in Grafana with the URL `http://localhost:3200` and leave everything else as is.

Or, if you run Grafana from source, copy the provisioning file and restart Grafana:

```console
cp grafana-provisioning/tempo-datasource.yaml <grafana-repo>/conf/provisioning/datasources/
```

If Grafana itself runs in Docker, use `http://host.docker.internal:3200` as the URL.

## Find traces to test with

In Grafana, go to **Explore**, select the Tempo data source, switch to the **TraceQL** tab, and run one of these queries. Then open a trace from the results.

| Query | What the trace looks like | What you should see |
|---|---|---|
| `{ rootName = "checkout" }` | Raw trace. Tempo prunes it when it's read: 20 `fetch-article` spans and 12 `charge-item` spans collapse into one summary span each. | **Pruned** badge. Select a summary span in the timeline to see the **Show N spans** button, which opens a drawer with the original spans. |
| `{ rootName = "checkout-prepruned" }` | Already pruned before it reached Tempo, so Tempo never stored the original spans. | **Pruned on write** badge (needs the Tempo data source change from grafana-tempo-datasource#327). The **Show N spans** button is hidden, because the original spans don't exist. |

Until that data source change is in your Grafana, the second trace shows the generic **Pruned** badge and the button.

You can also open a trace by ID from a search result. Tempo's search API lists IDs: `curl -s 'localhost:3200/api/search?q=%7B%20rootName%3D%22checkout%22%20%7D&limit=5'`.

## Stop

```console
docker compose down -v
```

The `-v` removes the stored traces. Leave it off to keep them for next time.

## How it works

- `tempo.yaml` sets `query_frontend.trace_by_id.span_pruning_enabled_by_default: true`, so every trace-by-ID read is pruned. A request can override that with `span_pruning=false`, which is what the drawer does to fetch the original spans.
- `k6-span-pruning.js` generates the two trace shapes above.
- To use a different Tempo version, run `TEMPO_IMAGE_TAG=<tag> docker compose up -d`. Span pruning needs Tempo 3.1 or later.
