# AflaDesk API Reference

**Version:** 2.3.1 (docs might be slightly behind, see CHANGELOG if something doesn't match)
**Base URL:** `https://api.afladesk.io/v2`
**Last updated:** 2026-05-12 — still need to add the webhook retry section, Kwame has been asking since February

---

## Authentication

All requests require a Bearer token in the Authorization header. Get your API key from the dashboard under Settings → Integrations.

```
Authorization: Bearer <your_api_key>
```

<!-- TODO: document the OAuth flow once Marcus finishes it — CR-2291 -->

API keys for sandbox start with `afd_test_` and production keys start with `afd_live_`. Please do not use production keys in dev. I know you will. Don't.

Rate limits: 120 req/min per key, 5000/hour. If you're hitting this regularly let us know because something is probably wrong with your polling logic.

---

## Endpoints

### POST /samples

Submit a new sample for tracking. This is the main one. Everything else is basically housekeeping around this.

**Request body:**

```json
{
  "elevator_id": "string (required)",
  "sample_id": "string (required, your internal ID)",
  "grain_type": "corn | wheat | sorghum | peanut",
  "lot_reference": "string",
  "bin_origin": "string",
  "collected_at": "ISO8601 timestamp",
  "load_value_usd": number,
  "metadata": {}
}
```

`load_value_usd` is optional but please include it. The whole point of this product is knowing how much money is at risk. If you send us null we can't surface the risk alerts properly.

<!-- pas sûr si on doit rendre load_value_usd obligatoire dans v3 — à discuter -->

**Response:**

```json
{
  "sample_uuid": "afd_smpl_...",
  "status": "pending",
  "created_at": "...",
  "risk_tier": "low | medium | high | critical"
}
```

`risk_tier` is computed from historical data for that elevator + grain type + season. It's not a lab result, it's a pre-result risk estimate. Some customers get confused about this. Please read it as "how worried should you be right now" not "is this load rejected."

---

### GET /samples/{sample_uuid}

Get current status of a sample.

**Path params:**
- `sample_uuid` — the UUID we returned when you created the sample

**Response fields of interest:**

| field | description |
|---|---|
| `status` | pending / in_lab / result_ready / rejected / accepted / voided |
| `ppb_result` | aflatoxin in parts per billion, null until lab posts result |
| `fda_threshold` | applicable threshold for this grain type and destination |
| `rejection_risk_score` | 0–100, updates as lab data comes in |
| `similar_loads_flagged` | count of loads from same bin origin last 30 days with elevated readings |

<!-- Olusegun asked why similar_loads_flagged sometimes returns -1. I think it's the bin_origin normalization bug from ticket #441. haven't fixed it yet. if you see -1 just treat it as 0 for now -->

---

### GET /samples

List samples with filters.

Query params:
- `elevator_id` — filter by elevator
- `status` — comma-separated statuses
- `grain_type`
- `from` / `to` — ISO8601, default last 7 days
- `risk_tier` — filter by risk tier
- `page` / `per_page` — default 50, max 200

Returns paginated results with a `next_cursor` field. Use cursor-based pagination if you're iterating big result sets, the offset pagination is technically there but it gets slow past like 10k records and I'm not going to optimize it.

---

### POST /results

Post a lab result back to AflaDesk. This is for lab system integrations — if you're running your own ELISA or lateral flow reader and want to push results in.

```json
{
  "sample_uuid": "afd_smpl_...",
  "lab_id": "your lab identifier",
  "test_method": "ELISA | HPLC | lateral_flow | strip_test",
  "ppb_result": number,
  "tested_at": "ISO8601",
  "technician_id": "string (optional)",
  "instrument_id": "string (optional)",
  "raw_readings": []
}
```

We accept results even if the sample is still in `pending` status. We do NOT accept results for voided samples — you'll get a 422.

Results trigger the risk model to re-score all related samples from the same bin origin. This is intentional. That's the whole product.

<!-- note: the re-scoring job is async, don't poll /samples immediately after posting a result and expect updated scores. give it ~8 seconds. yes I know that's bad API design. JIRA-8827 -->

---

### POST /alerts/subscribe

Subscribe a webhook to alert events.

```json
{
  "url": "https://your-endpoint.com/hook",
  "events": ["result.critical", "result.rejected", "risk.elevated", "cluster.detected"],
  "elevator_ids": [],
  "secret": "your hmac secret"
}
```

If `elevator_ids` is empty you get alerts for all elevators on your account.

We sign webhook payloads with HMAC-SHA256 using your secret. Header is `X-AflaDesk-Signature`. Verify it. Seriously. We've had customers build alert systems that accept anything and then get confused when test traffic shows up.

**Event types:**

- `result.critical` — ppb exceeds FDA action level (20ppb corn, 15ppb peanut destined for human food etc.)
- `result.rejected` — elevator has marked load as rejected
- `risk.elevated` — risk score crossed a threshold (configurable, default 70)
- `cluster.detected` — ≥3 elevated readings from same bin origin in 7 days. This one is the money alert. This is why people pay for this.

---

### GET /elevators/{elevator_id}/risk-map

Returns a summary of current risk posture by bin for an elevator. Designed for the elevator management software integrations — Agvance, Bushel, etc.

Response is an array of bin objects with current aggregate risk, sample counts, most recent ppb readings. Format is documented separately in `elevator-risk-schema.json` in the SDK repo because it got too long to put here.

<!-- TODO: actually write elevator-risk-schema.json. it's in my notes. на следующей неделе точно -->

---

## Error Codes

| code | meaning |
|---|---|
| 400 | bad request, check the body |
| 401 | invalid or expired API key |
| 403 | you don't have access to that elevator |
| 404 | sample not found |
| 409 | result already exists for this sample + lab combo |
| 422 | validation error, response body has details |
| 429 | rate limited |
| 503 | we're down, sorry |

Error responses look like:
```json
{
  "error": "short_code",
  "message": "human readable",
  "details": {}
}
```

---

## SDKs

- Python: `pip install afladesk` — covers most of this, reasonably up to date
- Node: `npm install @afladesk/client` — slightly behind, missing the cluster detection webhooks, Priya is working on it
- Go: not officially maintained but there's a community one, link in Discord

---

## Changelog (API)

**v2.3 (2026-03-08)** — added `cluster.detected` event, `similar_loads_flagged` field, risk-map endpoint

**v2.2 (2025-11-14)** — cursor pagination, elevator filter on list

**v2.1 (2025-07-01)** — webhook signing, bulk sample submission (not documented here yet, ask support)

**v2.0 (2025-02-20)** — breaking: renamed `contamination_level` to `ppb_result` everywhere. yes this broke things. it was the right call.

---

Questions: api-support@afladesk.io or the #integrations channel in the partner Discord. Response time is usually same day but I'm one person so if it's urgent say urgent in the subject.