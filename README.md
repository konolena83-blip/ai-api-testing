# ai-api-testing

API regression for the public [Swagger Petstore v3](https://petstore3.swagger.io/)
(`https://petstore3.swagger.io/api/v3`, OpenAPI: `https://petstore3.swagger.io/api/v3/openapi.json`).

## What it covers

`collections/petstore-collection.json` — Postman collection v2.1 with the full lifecycle of a pet:

| # | Request | Endpoint | Expected (per OpenAPI) |
|---|---------|----------|------------------------|
| 1 | Create pet | `POST /pet` | 200, body matches `Pet` |
| 2 | Get pet | `GET /pet/{petId}` | 200, same data as created |
| 3 | Update pet | `PUT /pet` | 200, body matches `Pet` with new data |
| 4 | Get pet after update | `GET /pet/{petId}` | 200, changes persisted |
| 5 | Delete pet | `DELETE /pet/{petId}` | 200 (Pet deleted) |
| 6 | Verify deletion | `GET /pet/{petId}` | 404 (Pet not found) |

Every response is checked for:
- status code documented in the OpenAPI spec;
- `Pet` schema (`id`, `name`, `photoUrls` required; `status` in `available | pending | sold`);
- data consistency: the response equals what was sent (id, name, status, category, photoUrls, tags);
- response time below 5 s.

### Test data

- `baseUrl` is a collection variable (default `https://petstore3.swagger.io/api/v3`).
- `petId` and all pet data are generated in the pre-request script of **Create pet** — unique for every run, nothing hard-coded.
- The collection cleans up after itself: **Delete pet** removes the pet, and **Verify deletion** deletes it again as a fallback if it still exists. Temporary collection variables are cleared at the end.

Requests depend on each other, so run them in order, as a whole collection.

## How to run

### Postman
1. Import `collections/petstore-collection.json`.
2. Open the collection → **Run** → keep the default order → **Run Swagger Petstore v3 - Pet CRUD regression**.

### newman (CLI)

Requires [Node.js](https://nodejs.org/) 18+.

```bash
npm install -g newman newman-reporter-htmlextra

newman run collections/petstore-collection.json \
  --reporters cli,junit,htmlextra \
  --reporter-junit-export results/junit.xml \
  --reporter-htmlextra-export reports/report.html
```

Another environment:

```bash
newman run collections/petstore-collection.json --env-var baseUrl=https://my-host/api/v3
```

## CI (GitHub Actions)

Workflow `.github/workflows/newman.yml` — **API regression (Newman)**.

- **When it runs:** on push to `main` that changes `collections/**` or the workflow itself, and manually
  (Actions → API regression (Newman) → Run workflow).
- **What it does:** Node 20 + `newman@6` run the collection with the `cli`, `json` and `htmlextra` reporters.
- **Artifacts** (on the run's Summary page, kept 14 days, uploaded even when assertions fail):
  - `newman-report` — `newman-report.json`, machine-readable results;
  - `newman-html-report` — `index.html`, the htmlextra report.
- **GitHub Pages:** on `main` a separate job `Publish report to GitHub Pages` publishes the latest HTML report,
  also when assertions fail (the run itself still turns red):
  **https://konolena83-blip.github.io/ai-api-testing/**

  Pages must be enabled once: repository **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Project structure

```
collections/   Postman collections
results/       machine-readable run results (JUnit etc.), not committed
reports/       HTML reports, not committed
```
