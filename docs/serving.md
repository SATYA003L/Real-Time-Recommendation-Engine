# Run the recommendation API

Download the runtime ZIP and its `.sha256` file from the [content release](https://github.com/cez0729/two-stage-recommendation-system/releases/tag/recsys_phase6_content_v1). Place both in the repository root.

## Verify and extract

In PowerShell, run the following from the repository root.

```powershell
$archive = 'recsys_phase6_content_v1_runtime.zip'
$expected = ((Get-Content "$archive.sha256" -Raw).Trim() -split '\s+')[0]
if ((Get-FileHash $archive -Algorithm SHA256).Hash -ne $expected) { throw 'Checksum mismatch' }
Expand-Archive $archive -DestinationPath .
```

On Linux, use `sha256sum -c recsys_phase6_content_v1_runtime.zip.sha256 && unzip recsys_phase6_content_v1_runtime.zip`.

## Start and verify

```bash
docker compose --project-directory . -p recsys-content -f deploy/docker/compose.content.yaml up -d --build
curl http://127.0.0.1:8001/health
curl 'http://127.0.0.1:8001/recommend/A0266076X6KPZ6CCHGVS?k=10'
```

Check that the health response identifies `recsys_phase6_content_v1`. The archive restores the Two-Tower checkpoint, FAISS and TF-IDF indexes, processed tables, version manifest and content ranker under their expected paths.

The ranker reads features in the order stored in the model. `ranker_phase6_content.txt` adds `content_score` and `content_rank` to the baseline schema. The separate baseline uses `ranker.txt` and [its own deployment](../deploy/README.md).

## Operate the demo

- `GET /recommend/{user_id}` returns ranked items. Redis keys include the model version, user and requested list length.
- `GET /metrics?format=prometheus` exposes stage timings and cache activity.
- `POST /events` records demo feedback in SQLite. Keep `simulated=true` and export events with `python scripts/export_feedback.py --output runs/feedback.jsonl`.
- Stop the stack with `docker compose --project-directory . -p recsys-content -f deploy/docker/compose.content.yaml down`.

## Reproduce a version

Preview the training steps with `python scripts/retrain.py --config configs/retrain.yaml --dry-run`. Each completed run writes a manifest under `artifacts/versions/`.

After generating offline candidate features via the [training pipeline](../configs/README.md), compare offline and served recommendations with `python scripts/check_serving_parity.py --config configs/serving_content.yaml --users 20`.
