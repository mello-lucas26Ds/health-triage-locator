# Health Triage Locator

[English](README.md) | Português

**Demo no ar:** https://health-triage-locator.vercel.app/

[![Next.js 16](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React 19](https://img.shields.io/badge/React-19-087EA4?logo=react&logoColor=white)](https://react.dev)
[![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Licença: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#licença)
[![Deploy na Vercel](https://img.shields.io/badge/Deploy-Vercel-black?logo=vercel&logoColor=white)](https://vercel.com/new)
[![Demo no ar](https://img.shields.io/badge/Live-demo-76c8b0?logo=vercel&logoColor=white)](https://health-triage-locator.vercel.app/)

Triagem de sintomas em português (PT-BR) que indica **para onde ir** — UBS, UPA/SPA, policlínica ou
emergência/hospital — e mostra no mapa as **unidades mais próximas do tipo correto**, com dados
públicos do OpenStreetMap. Escopo: **Manaus/AM, Brasil**.

Funciona **com ou sem chave de IA**: a base de conhecimento local responde instantaneamente aos
padrões conhecidos, e a IA opcional cobre apenas os casos que a base não cobre.

---

## Funcionalidades

- **Triagem offline-first** — base de conhecimento local (palavras-chave de saúde → leve / moderado /
  urgente) responde sem chamada de rede e sem chave de IA.
- **Fallback opcional com Gemini** — apenas para sintomas fora da base de conhecimento, e apenas
  quando `GEMINI_API_KEY` está definida. Sem a chave, o app degrada para uma recomendação
  conservadora.
- **Cadeia de geocodificação** — coordenadas → CEP (ViaCEP, rua/bairro oficiais dos Correios) →
  Nominatim → ViaCEP reverso. Abreviações são normalizadas (`r.` → `Rua`, `tv` → `Travessa`,
  `nº 10` → `10`).
- **Nível de precisão transparente** — todo resultado carrega um badge: nível da rua / bairro /
  cidade / centróide municipal. Âmbar significa aproximado; a UI nunca finge que o ponto é exato.
- **Busca de unidades na Overpass com fallback para Nominatim** — se a Overpass falhar, o app ainda
  devolve unidades do Nominatim e informa qual provedor respondeu (`search_provider`).
- **Mapa Leaflet** — selecionar uma unidade na lista voa o mapa até ela e abre o popup.
- **Validação estrita e erros padronizados** — Zod na borda da API, `{ "error": "..." }` sem
  detalhes internos.
- **Raio de busca** — slider de 1 a 10 km na UI (`radius_km` na API).

---

## Arquitetura

```mermaid
flowchart TD
  A["src/app/api/mcp/*<br/>rotas finas"] --> B["src/application/<br/>casos de uso"]
  B --> C["src/domain/<br/>regras puras"]
  B --> D["src/infrastructure/<br/>adaptadores de I/O"]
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
  A --> E["src/proxy.ts<br/>rate limit · métodos · CORS"]
```

A camada de domínio é **pura e testável**: sem framework, sem rede e sem banco, então cada regra
(limiares de triagem, classificação de unidades, distância haversine, validação de entrada, parsing
de endereço) é testada em milissegundos. As rotas apenas validam e delegam ao caso de uso; o caso de
uso orquestra regras de domínio e adaptadores de infraestrutura.

---

## Stack

| Camada | Escolha |
|---|---|
| Framework | Next.js 16 (App Router, `src/proxy.ts` em vez de `middleware.ts`) |
| UI | React 19, Tailwind CSS 4, ícones Lucide, Leaflet |
| Linguagem | TypeScript 5 (strict) |
| Validação | Zod 4 (`z.strictObject` — chaves desconhecidas são rejeitadas) |
| IA (opcional) | Google Gemini via `@google/generative-ai` |
| Testes | Jest 29 + ts-jest |
| Lint | ESLint 9 (`eslint-config-next`) |

---

## Rodando localmente

Requisitos: **Node.js 18+** (recomendado 20+) e npm. Rede é necessária apenas para geocodificação e
busca de unidades (APIs públicas Nominatim/Overpass, sem chave).

```bash
npm install                 # versões exatas do package-lock.json
cp .env.example .env.local  # opcional — os padrões funcionam
npm run dev
```

Abra <http://localhost:3000>.

### O que testar

- Sintoma `dor no peito` → **URGENTE / Emergência**, hospitais primeiro no mapa.
- Sintoma `estou com tontura` → **MODERADO / UPA**.
- Perguntas diretas: `qual hospital mais proximo?`, `qual UBS mais proxima?`,
  `qual SPA/policlinica mais proxima?`.
- Localizações: `Alvorada, Manaus`, `Centro, Manaus`, CEP (`69042-110`, `69094-060`),
  rua + CEP (`rua juliaca, 10, cidade nova, 69094-060`) ou coordenadas `-3.07, -60.04`.
- Repare no badge **precisão** acima do mapa e nas notas de aproximação quando o OSM não tem o dado.

---

## Scripts npm

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento na porta 3000 |
| `npm run build` | Build de produção |
| `npm start` | Serve o build de produção |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript sem emitir |
| `npm test` | Jest: suítes unitária, adversarial e de resiliência (sem rede) |
| `npm run test:watch` | Jest em modo watch |
| `npm run test:smoke` | 17 verificações HTTP contra um servidor rodando |
| `npm run test:e2e` | Verificações end-to-end contra um servidor rodando (precisa da Overpass) |
| `npm run test:precision` | 6 casos reais de geocodificação com asserts de precisão e raio |
| `npm run test:overpass-stub` | Stub local da Overpass na porta 9001 (contract test sem rede) |

---

## Deploy na Vercel

1. Suba o repositório no GitHub.
2. Na Vercel: **Import Project** — o preset de Next.js é detectado automaticamente.
3. Configure as variáveis de ambiente em **Project → Settings → Environment Variables** (tabela
   abaixo).
4. Cada push no branch conectado faz deploy automático; pull requests ganham preview deployments.
   URL de produção: https://health-triage-locator.vercel.app/
5. Smoke test pós-deploy: `BASE_URL=https://health-triage-locator.vercel.app npm run test:smoke`.

### Variáveis de ambiente

| Variável | Obrigatória | Descrição |
|---|---|---|
| `ALLOWED_ORIGINS` | **sim em produção** | Lista separada por vírgula das origens autorizadas a chamar a API pelo navegador (ex.: `https://health-triage-locator.vercel.app`). **Sem a variável o CORS fica fechado** — nenhum `Access-Control-Allow-Origin` é emitido. Nunca use `*`. |
| `GEMINI_API_KEY` | não | Habilita a triagem por IA para sintomas fora da base de conhecimento local. Sem ela o app continua funcionando. |
| `DEFAULT_LAT` / `DEFAULT_LNG` | não | Coordenadas padrão quando o usuário não informa localização (padrão: Manaus, `-3.1019` / `-60.0250`). |
| `NOMINATIM_EMAIL` | não | Identificação educada na API pública do Nominatim (recomendado em produção). |
| `NOMINATIM_BASE_URL` | não | Sobrescreve a URL base do Nominatim (padrão: `https://nominatim.openstreetmap.org`). |
| `OVERPASS_API_URL` | não | Sobrescreve o primeiro endpoint da Overpass (o app já encadeia lz4 e os endpoints principais). |

Segredos ficam no dashboard da Vercel (ou em `.env.local` localmente) — nunca no repositório.

---

## API

Todos os endpoints são `POST`, JSON de entrada e saída, validados com Zod. Erros usam
`{ "error": "mensagem" }` e nunca expõem stack trace.

### `POST /api/mcp/process`

Pipeline completo: triagem → geocodificação → busca de unidades → resposta priorizada.

```json
{
  "message": "estou com tontura e dor de cabeça",
  "location": "Alvorada, Manaus",
  "radius_km": 10
}
```

`message` é obrigatória (1–1000 caracteres). `location` (≤200 caracteres) e `radius_km` (1–10) são
opcionais; `lat`/`lng` podem substituir `location`.

Resposta (resumida — saída real):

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

`location_precision` é um de `coords_exact`, `house`, `street`, `neighborhood`, `city`,
`municipal_centroid`. `search_provider` é `overpass`, `nominatim` ou `nenhum`; quando todas as
fontes de busca falham, `search_failed` é `true` e a resposta diz isso em vez de inventar unidades.

### `POST /api/mcp/triage`

Somente triagem por IA. Exige `GEMINI_API_KEY`.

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

Sem a chave responde `503`:
`{"error":"Triagem por IA não configurada. O pipeline /api/mcp/process continua funcionando com a base de conhecimento local."}`

### `POST /api/mcp/geocode`

Somente geocodificação (coordenadas, CEP, rua, bairro).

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

Endereço não resolvido retorna `200` com um campo `error` e uma dica, para que o chamador distinga
"não encontrado" de "serviço fora" (`502`).

### `POST /api/mcp/search-facilities`

Somente busca de unidades, para agentes e testes.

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

Aqui `radius_km` vai de 0.5 a 50 (mais largo que o fluxo de produto), e `types` pode filtrar
`["ubs", "upa", "emergencia"]`.

---

## Segurança

- **Proxy do Next.js 16** (`src/proxy.ts`, substituto do `middleware.ts` no App Router) aplica:
  - **Rate limit**: 30 requisições/minuto por IP em `/api/*` (em memória, por instância).
  - **Allowlist de métodos**: apenas `GET`, `POST` e `OPTIONS` em `/api/*`; o resto recebe `405`.
  - **CORS deny-by-default**: `Access-Control-Allow-Origin` só é emitido para origens listadas em
    `ALLOWED_ORIGINS`. Sem a variável, nenhuma origem de navegador é liberada — não existe fallback
    `*`.
- **Headers de segurança ficam em `next.config.ts`** (aplicados pela Vercel a todas as respostas,
  sem duplicação no proxy): CSP (`frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'`),
  `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy:
  strict-origin-when-cross-origin`, `Permissions-Policy` (câmera/microfone desligados, geolocalização
  própria) e HSTS em produção.
- **Validação estrita com Zod** em todo payload; chaves desconhecidas são rejeitadas e limites de
  tamanho e de raio são aplicados antes de qualquer processamento.
- **Nenhum detalhe interno nos erros** — 400/405/429/500/502/503 apenas com mensagem amigável.
- **Popups do mapa escapam o texto do OSM** (dado de terceiros é tratado como não confiável).
- **Limitação conhecida**: o rate limit é em memória, então na Vercel ele é por instância
  serverless. Para limite global rígido, use um store compartilhado (ex.: Upstash Redis).
- **Lacunas de dados do OSM**: `npm run test:precision` passa em 4 dos 6 casos reais. As duas falhas
  (uma rua sem geometria no OSM e uma avenida abreviada) vêm dos dados do OpenStreetMap, não do app —
  a resposta informa a aproximação em vez de inventar um ponto exato.

---

## Resiliência

- **Circuit breaker da Overpass**: 2 falhas consecutivas abrem o circuito por **60 segundos**;
  chamadas nessa janela vão direto ao fallback do Nominatim, sem esperar.
- **Três endpoints de fallback**: `OVERPASS_API_URL` → `lz4.overpass-api.de` → `overpass-api.de` →
  `z.overpass-api.de`, com **timeout agressivo de 3,5 s** por tentativa.
- **Cache com TTL** (em memória, por instância): unidades **15 min**, geocodificação **30 min**.
- **Degradação honesta**: quando toda fonte falha, a resposta marca `search_failed: true` e a UI
  explica — nunca fabrica unidades.

---

## Testes

```bash
npm test                     # 11 suítes / 209 testes — unitários, adversariais e de resiliência (sem rede)
npm run dev                  # terminal 1
npm run test:smoke           # terminal 2 — 17 verificações HTTP
npm run test:e2e             # terminal 2 — end-to-end com dados reais da Overpass
npm run test:precision       # 6 casos reais de CEP/endereço (precisão + raio de 1–10 km)
```

Contract test sem acesso à internet:

```bash
npm run test:overpass-stub                                  # terminal 1 — stub na porta 9001
OVERPASS_API_URL=http://localhost:9001/api/interpreter npm run dev   # terminal 2
npm run test:e2e
```

O CI roda `npm ci`, `npm run lint`, `npm run typecheck`, `npm test` e `npm run build` em todo push e
pull request para `main` (`.github/workflows/ci.yml`).

---

## Documentação

- [PRD](docs/PRD.md) — problema, usuários, requisitos
- [Architecture (ADRs)](docs/architecture.md) — decisões duradouras e trade-offs
- [SDD](docs/SDD.md) — desenho do pipeline e dos módulos
- [SPEC](docs/SPEC.md) — especificação funcional
- [TEST_PLAN](docs/TEST_PLAN.md) — requisitos mapeados em casos de teste (G1–G10)
- [PRE_MORTEM](docs/PRE_MORTEM.md) — riscos e mitigações
- [AGENTS.md](AGENTS.md) — regras de fluxo de engenharia deste repositório

---

## Limitações

- **A qualidade dos dados do OpenStreetMap varia**: em Manaus cerca de 25–40% das unidades não têm
  tags `addr:*`, então a distância está correta mas o endereço aparece como "Endereço não
  disponível".
- **Número de porta costuma faltar**: quando o OSM tem a rua mas não o número, a precisão reportada é
  "nível da rua (aprox.)" em vez de um ponto exato falso.
- **CEP → coordenada pronta não é confiável**: serviços de CEP brasileiros retornam o centróide
  municipal para Manaus (medido: três CEPs diferentes retornaram o mesmo ponto), por isso a cadeia
  decodifica via Correios/ViaCEP + OSM.
- **Escopo**: calibrado e validado para **Manaus/AM**; outras capitais grandes costumam funcionar,
  cidades pequenas podem ter poucas unidades mapeadas.
- **Não é diagnóstico médico**: o app apenas estima gravidade e direciona para o tipo certo de
  unidade. Emergência real: **192 (SAMU)**.

---

## Licença

MIT. Se você planeja outra licença, altere aqui e adicione o arquivo `LICENSE` correspondente.
