# Render Studio V4.2 — Auto Queue

Isolated public copy of `notyourdadfr/untuk-render` at e35c68a7f604c7cf5b44636a09735e271de084a9. V4 render engine and V4.1 delivery preserved. Legacy workflows archived under legacy-workflows (inactive). This repository does not change the original.

## Muse: submit one episode without manual dispatch

Push one **new** JSON file per commit to `render-requests/<id>.json` on main. ID must match filename, globally unique. Scene must already be committed; no secrets/private data in this public repository. Example (Flat Tracker, 85 seconds):

```json
{"id":"flat-tracker-ep01-v42-001","scene":"flat-tracker","duration":85,"fps":24,"resolution":"1080x1920","fx":"basic","profile":"original","camera":"scene","strict":true,"calibration_start":62,"calibration_duration":5,"max_chunk_seconds":10,"budget_seconds":9000,"max_retries":1}
```

Workflow validates request, creates immutable claim tag (GitHub-provided job token only), calibrates, chooses largest safe chunk, renders serially, retries a failed chunk once within budget, concatenates and validates H.264, exact frame count, size, FPS, and SHA-256. Retains calibration/evidence artifact. No external Actions write PAT. No local rendering. The request represents a whole episode; no repeated manual dispatch. A failed/aborted claimed request requires a new ID for intentional restart; do not delete claim tags. Concurrent submissions queue; submit one request at a time for reliable scheduling. Manual fallback only accepts existing IDs.

Budget caps 120 seconds / 2880 frames / 24 chunks / 9000 wall seconds after request validation, with resolution-specific chunk limits. Calibration may reject expensive episodes. GitHub runner/platform limits and acceptable use apply; no promise of unlimited free compute. Final video silent: Muse performs final audio mix and visual QC.

## Delivery

Use existing V4.1 read-only delivery with explicit `--repo notyourdadfr/untuk-render-v42`, run ID, and destination. Artifact name `render-production-<run_id>`, final.mp4 + guardian.json + manifest.json. Authorize read-only Actions access to this new repo if needed. Native Muse attachment and ACK remain Muse responsibilities. Never paste a PAT in chat. No Actions write token for Muse.

## Tests

`python3 -m unittest discover -s tests -p 'test_*.py'` and `node --test tests/v3-core.test.mjs tests/v4.test.mjs` (Node 22+, Three.js 0.187.0, Puppeteer 26.2.0).
