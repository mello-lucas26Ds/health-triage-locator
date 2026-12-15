# Health Triage Locator

English | [Português](README.pt-BR.md)

**Live demo:** https://health-triage-locator.vercel.app/

[![Next.js 16](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React 19](https://img.shields.io/badge/React-19-087EA4?logo=react&logoColor=white)](https://react.dev)
[![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#license)
[![Deploy with Vercel](https://img.shields.io/badge/Deploy-Vercel-black?logo=vercel&logoColor=white)](https://vercel.com/new)
[![Live demo](https://img.shields.io/badge/Live-demo-76c8b0?logo=vercel&logoColor=white)](https://health-triage-locator.vercel.app/)

Symptom triage in Brazilian Portuguese (PT-BR) that tells you **where to go** — UBS, UPA/SPA,
polyclinic or emergency/hospital — and shows the **nearest facilities of the right type** on a
map, using public OpenStreetMap data. Scoped to **Manaus/AM, Brazil**.

It works **with or without an AI key**: the local knowledge base answers known patterns
instantly, and the optional AI covers only the cases the knowledge base does not.

---

## Features

- **Offline-first triage** — a local knowledge base (health keywords → leve / moderado / urgente)
  answers without any network call or AI key.
- **Optional Gemini fallback** — only for symptoms outside the knowledge base, and only when
  `GEMINI_API_KEY` is set. Without the key the app degrades to a conservative recommendation.
- **Chained geocoding** — coordinates → CEP (ViaCEP, official Correios street/neighborhood) →
  Nominatim → ViaCEP reverse. Street abbreviations are normalized (`r.` → `Rua`, `tv` → `Travessa`,
  `nº 10` → `10`).
- **Transparent precision level** — every result carries a badge: street / neighborhood / city /
  municipal centroid. Amber means approximate; the UI never pretends a point is exact.
- **Overpass facility search with Nominatim fallback** — if Overpass fails, the app still returns
  facilities from Nominatim and reports which provider answered (`search_provider`).
- **Leaflet map** — selecting a facility in the list flies the map to it and opens its popup.
- **Strict validation and standardized errors** — Zod at the API edge, `{ "error": "..." }` with
  no internal details.
- **Search radius** — 1 to 10 km slider in the UI (`radius_km` in the API).

---

## Architecture

```mermaid
flowchart TD
  A["src/app/api/mcp/*<br/>thin route handlers"] --> B["src/application/<br/>use cases"]
  B --> C["src/domain/<br/>pure rules"]
  B --> D["src/infrastructure/<br/>I/O adapters"]
  C --> C1["health-kb"]
  C --> C2["facility-classifier"]
  C --> C3["geo"]
  C --> C4["validation"]
  C --> C5["location-parser"]
  D --> D1["overpass"]
  D --> D2["nominatim"]
  D --> D3["gemini"]
  D --> D4["cache"]
  D --> D5["rate-limit"]
  A --> E["src/proxy.ts<br/>rate limit · methods · CORS"]
```

The domain layer is **pure and testable**: it has no framework, no network and no database
dependency, so every rule (triage thresholds, facility classification, haversine distance, input
validation, address parsing) is unit-tested in milliseconds. Route handlers only validate and
delegate to the application layer; the application layer orchestrates domain rules and
infrastructure adapters.

---

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router, `src/proxy.ts` instead of `middleware.ts`) |
| UI | React 19, Tailwind CSS 4, Lucide icons, Leaflet |
| Language | TypeScript 5 (strict) |
| Validation | Zod 4 (`z.strictObject` — unknown keys are rejected) |
| AI (optional) | Google Gemini via `@google/generative-ai` |
| Tests | Jest 29 + ts-jest |
| Lint | ESLint 9 (`eslint-config-next`) |

---

## Getting started

Requirements: **Node.js 18+** (20+ recommended) and npm. Network access is only needed for
geocoding and facility search (public Nominatim/Overpass APIs, no key required).

```bash
npm install                 # exact versions from package-lock.json
cp .env.example .env.local  # optional — defaults work out of the box
npm run dev
```

Open <http://localhost:3000>.

### What to try

- Symptom `dor no peito` → **URGENTE / Emergência**, hospitals first on the map.
- Symptom `estou com tontura` → **MODERADO / UPA**.
- Direct questions: `qual hospital mais proximo?`, `qual UBS mais proxima?`,
  `qual SPA/policlinica mais proxima?`.
- Locations: `Alvorada, Manaus`, `Centro, Manaus`, CEP (`69042-110`, `69094-060`),
  street + CEP (`rua juliaca, 10, cidade nova, 69094-060`) or coordinates `-3.07, -60.04`.
- Watch the **precision badge** above the map and the approximation notes when OSM lacks the data.

---

## npm scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server on port 3000 |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript, no emit |
| `npm test` | Jest: unit + adversarial + resilience suites (no network) |
| `npm run test:watch` | Jest in watch mode |
| `npm run test:smoke` | 17 HTTP checks against a running server |
| `npm run test:e2e` | End-to-end checks against a running server (needs Overpass) |
| `npm run test:precision` | 6 real geocoding cases with precision and radius assertions |
| `npm run test:overpass-stub` | Local Overpass stub on port 9001 (contract test without network) |

---

## Deploy on Vercel

1. Push the repository to GitHub.
2. In Vercel: **Import Project** — the Next.js framework preset is detected automatically.
3. Set the environment variables in **Project → Settings → Environment Variables** (see below).
4. Every push to the connected branch deploys automatically; pull requests get preview
   deployments. Production URL: https://health-triage-locator.vercel.app/
5. Post-deploy smoke test: `BASE_URL=https://health-triage-locator.vercel.app npm run test:smoke`.

### Environment variables

| Variable | Required | Description |
|---|---|---|
| `ALLOWED_ORIGINS` | **yes in production** | Comma-separated list of origins allowed to call the API from a browser (e.g. `https://health-triage-locator.vercel.app`). **Unset means CORS is closed** — no `Access-Control-Allow-Origin` is emitted. Never use `*`. |
| `GEMINI_API_KEY` | no | Enables AI triage for symptoms outside the local knowledge base. Without it the app still works. |
| `DEFAULT_LAT` / `DEFAULT_LNG` | no | Fallback coordinates when the user gives no location (default: Manaus, `-3.1019` / `-60.0250`). |
| `NOMINATIM_EMAIL` | no | Polite identification for the public Nominatim API (recommended for production traffic). |
| `NOMINATIM_BASE_URL` | no | Override the Nominatim base URL (default: `https://nominatim.openstreetmap.org`). |
| `OVERPASS_API_URL` | no | Override the first Overpass endpoint (the app already chains lz4 and the main endpoints). |

Secrets belong in the Vercel dashboard (or `.env.local` locally) — never in the repository.

---

## API

All endpoints are `POST`, JSON in and JSON out, validated with Zod. Errors use
`{ "error": "message" }` and never expose stack traces.

### `POST /api/mcp/process`

Full pipeline: triage → geocoding → facility search → prioritized response.

```json
{
  "message": "estou com tontura e dor de cabeça",
  "location": "Alvorada, Manaus",
  "radius_km": 10
}
```

`message` is required (1–1000 chars). `location` (≤200 chars) and `radius_km` (1–10) are optional;
`lat`/`lng` can be sent instead of `location`.

Response (trimmed — real output):

```json
{
  "triage": {
    "level": "moderado",
    "facility_type": "upa",
    "recommendation": "Tontura pode ter várias causas — desde labirintite até problemas mais sérios...",
    "explanation": "Baseado em protocolo público: Classificação de Risco — Ministério da Saúde.",
    "warning_signs": [],
    "latency_ms": 0.21
  },
  "facilities": [
    {
      "id": "12974006",
      "name": "SPA - Serviço de Pronto Atendimento do Alvorada",
      "type": "upa",
      "address": "Rua Mayoruna, Alvorada, Manaus, Amazonas, 69000-000, Brasil",
      "lat": -3.0799617,
      "lng": -60.0352736,
      "distance_km": 2.7,
      "phone": "",
      "emergency": false,
      "operator": "",
      "source": "OpenStreetMap (Nominatim)"
    }
  ],
  "map_data": { "center": { "lat": -3.1019, "lng": -60.025 }, "user_location": null, "facilities": ["..."] },
  "latencies": { "triage_ms": 0.21, "geocode_ms": 0, "search_ms": 0.18, "total_ms": 0.74 },
  "mcp_calls": [
    { "tool": "knowledge_base_lookup", "input": {}, "output": {}, "latency_ms": 0.21 }
  ],
  "search_provider": "nominatim",
  "search_failed": false,
  "resolved_location": null,
  "location_precision": null,
  "resolved_via_cep": null,
  "location_note": null,
  "disclaimer": "Este sistema NÃO faz diagnóstico médico. Em caso de emergência, ligue 192 (SAMU)."
}
```

`location_precision` is one of `coords_exact`, `house`, `street`, `neighborhood`, `city`,
`municipal_centroid`. `search_provider` is `overpass`, `nominatim` or `nenhum`; when every search
source fails, `search_failed` is `true` and the response says so instead of pretending.

### `POST /api/mcp/triage`

AI triage only. Requires `GEMINI_API_KEY`.

```json
{ "message": "dor no peito" }
```

```json
{
  "mcp_tool": "triage_classify",
  "input": { "message": "dor no peito" },
  "output": { "level": "urgente", "facility_type": "emergencia", "recommendation": "...", "explanation": "...", "warning_signs": ["dor no peito"] },
  "latency_ms": 812.4,
  "timestamp": "2026-12-15T21:16:34.312Z"
}
```

Without the key it answers `503`:
`{"error":"Triagem por IA não configurada. O pipeline /api/mcp/process continua funcionando com a base de conhecimento local."}`

### `POST /api/mcp/geocode`

Geocoding only (coordinates, CEP, street, neighborhood).

```json
{ "address": "Alvorada, Manaus" }
```

```json
{
  "mcp_tool": "geocode_address",
  "input": { "address": "Alvorada, Manaus" },
  "output": {
    "lat": -3.0758518,
    "lng": -60.0491264,
    "display_name": "Alvorada, Manaus, Amazonas, Região Norte, Brasil",
    "precision": "neighborhood",
    "source": "nominatim"
  },
  "latency_ms": 135.3,
  "timestamp": "2026-12-15T21:16:34.312Z"
}
```

An unresolvable address returns `200` with an `error` field and a hint, so callers can tell
"not found" from "service down" (`502`).

### `POST /api/mcp/search-facilities`

Facility search only, for agents and tests.

```json
{ "lat": -3.1019, "lng": -60.025, "radius_km": 5 }
```

```json
{
  "mcp_tool": "search_nearby_facilities",
  "input": { "lat": -3.1019, "lng": -60.025, "radius_km": 5 },
  "output": {
    "facilities": [
      {
        "id": "12810432",
        "name": "Fundação Doutor Thomas",
        "type": "emergencia",
        "address": "Rua Interna, Nossa Senhora das Graças, Manaus, Amazonas, 69053-180, Brasil",
        "lat": -3.0998925,
        "lng": -60.0164854,
        "distance_km": 1,
        "phone": "",
        "emergency": false,
        "operator": "",
        "source": "OpenStreetMap (Nominatim)"
      }
    ]
  }
}
```

`radius_km` is 0.5–50 here (wider than the product flow), and `types` can filter
`["ubs", "upa", "emergencia"]`.

---

## Security

- **Next.js 16 proxy** (`src/proxy.ts`, the App Router replacement for `middleware.ts`) applies:
  - **Rate limit**: 30 requests/minute per IP on `/api/*` (in-memory, per instance).
  - **Method allowlist**: only `GET`, `POST` and `OPTIONS` on `/api/*`; anything else is `405`.
  - **Deny-by-default CORS**: `Access-Control-Allow-Origin` is emitted only for origins listed in
    `ALLOWED_ORIGINS`. Unset means no browser origin is allowed — there is no `*` fallback.
- **Security headers live in `next.config.ts`** (applied by Vercel to every response, not
  duplicated in the proxy): CSP (`frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'`),
  `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy:
  strict-origin-when-cross-origin`, `Permissions-Policy` (camera/microphone off, geolocation self)
  and HSTS in production.
- **Strict Zod validation** on every payload; unknown keys are rejected, lengths and radius bounds
  are enforced before any processing.
- **No internal details in errors** — 400/405/429/500/502/503 with a friendly message only.
- **Map popups escape OSM text** (third-party data is treated as untrusted).
- **Known limitation**: the rate limit is in memory, so on Vercel it is per serverless instance.
  For strict global limits use a shared store (e.g. Upstash Redis).
- **OSM data gaps**: `npm run test:precision` passes 4 of 6 real cases. The two failures (a street
  with no geometry in OSM, an abbreviated avenue name) come from OpenStreetMap data, not from the
  app — the response reports the approximation instead of inventing an exact point.

---

## Resilience

- **Overpass circuit breaker**: 2 consecutive failures open the circuit for **60 seconds**;
  calls in that window go straight to the Nominatim fallback instead of waiting.
- **Three fallback endpoints**: `OVERPASS_API_URL` → `lz4.overpass-api.de` → `overpass-api.de` →
  `z.overpass-api.de`, with an aggressive **3.5 s timeout** per attempt.
- **Cache with TTL** (in memory, per instance): facilities **15 min**, geocoding **30 min**.
- **Honest degradation**: when every source fails, the response sets `search_failed: true` and the
  UI explains it — it never fabricates facilities.

---

## Testing

```bash
npm test                     # 11 suites / 209 tests — unit, adversarial and resilience (no network)
npm run dev                  # terminal 1
npm run test:smoke           # terminal 2 — 17 HTTP checks
npm run test:e2e             # terminal 2 — end-to-end with real Overpass data
npm run test:precision       # 6 real CEP/address cases (precision + 1–10 km radius assertions)
```

Contract test without internet access:

```bash
npm run test:overpass-stub                                  # terminal 1 — stub on port 9001
OVERPASS_API_URL=http://localhost:9001/api/interpreter npm run dev   # terminal 2
npm run test:e2e
```

CI runs `npm ci`, `npm run lint`, `npm run typecheck`, `npm test` and `npm run build` on every push
and pull request to `main` (`.github/workflows/ci.yml`).

---

## Documentation

- [PRD](docs/PRD.md) — problem, users, requirements
- [Architecture (ADRs)](docs/architecture.md) — durable decisions and trade-offs
- [SDD](docs/SDD.md) — design of the pipeline and modules
- [SPEC](docs/SPEC.md) — functional specification
- [TEST_PLAN](docs/TEST_PLAN.md) — requirements mapped to test cases (G1–G10)
- [PRE_MORTEM](docs/PRE_MORTEM.md) — risks and mitigations
- [AGENTS.md](AGENTS.md) — engineering workflow rules for this repository

---

## Limitations

- **OpenStreetMap data quality varies**: in Manaus roughly 25–40% of facilities have no `addr:*`
  tags, so the distance is right but the address shows as "Endereço não disponível".
- **House numbers are often missing**: when OSM has the street but not the number, the reported
  precision is "street (approx.)" instead of a fake exact point.
- **CEP → ready coordinates is unreliable**: Brazilian CEP services return the municipal centroid
  for Manaus (measured: three different CEPs returned the same point), which is why the chain
  decodes via Correios/ViaCEP + OSM instead.
- **Scope**: tuned and validated for **Manaus/AM**; other large cities usually work, small towns may
  have few mapped facilities.
- **Not a medical diagnosis**: the app only estimates severity and points to the right kind of
  facility. Real emergency: **192 (SAMU)**.

---

## License

MIT. If you plan a different license, change it here and add the corresponding `LICENSE` file.
