# Postman API tests

[![API tests (Newman)](https://github.com/Veronika181/postman-api-tests/actions/workflows/newman.yml/badge.svg)](https://github.com/Veronika181/postman-api-tests/actions/workflows/newman.yml)

Postman collections with automated tests for the [Czechitas practice API](https://czechitas-api.vercel.app), run from the command line with **Newman** and in **GitHub Actions**. While testing I found four bugs in the API; they are written up in [BUGS.md](BUGS.md) and covered by tests.

📊 **Latest reports** (published by CI after every run on `main`):
[regression](https://veronika181.github.io/postman-api-tests/) ·
[data-driven](https://veronika181.github.io/postman-api-tests/data-driven.html) ·
[known bugs](https://veronika181.github.io/postman-api-tests/known-bugs.html)

## What it covers

| Suite | What it checks |
|---|---|
| **Regression** (`npm test`) | Math: positive, negative, mixed, zero, decimal and scientific-notation input; missing and non-numeric parameters return 400 with a clear message. Quotes: JSON Schema, unique IDs, random quote is one of all quotes, invalid IDs return 400. Lecturers: JSON Schema, lookup by ID, unknown ID returns 400. Every response under 3 s. |
| **Data-driven** (`npm run test:data`) | One request, ten cases from [`data/add-cases.csv`](data/add-cases.csv): expected result or expected error per row. |
| **Known bugs** (`npm run test:bugs`) | Correct behaviour for the four bugs in [BUGS.md](BUGS.md). Fails until the API is fixed, so CI runs it separately and does not fail the build. |

## Techniques shown

- `pm.test` assertions on status, body, headers and response time
- JSON Schema validation (`pm.response.to.have.jsonSchema`)
- chaining requests with collection variables (all quotes → random quote)
- `pm.sendRequest` in a pre-request script
- data-driven runs with a CSV file (`newman run -d`)
- environments and variables instead of hard-coded URLs
- HTML reports (htmlextra) and JUnit XML for CI

## Run locally

Requires Node.js 20+.

```bash
npm ci
npm test            # regression suite
npm run test:data   # data-driven suite
npm run test:bugs   # known bugs (expected to fail)
```

Reports are written to `reports/`. The collections can also be imported into Postman together with `environments/czechitas.postman_environment.json`.

## Repository layout

```
collections/   # tested collections (regression + known bugs, data-driven)
environments/  # base URL
data/          # CSV for the data-driven run
course/        # my original Czechitas course collections and documentation
challenge/     # 30 Days of Postman challenge collections
```

## Related

- [rest-assured-api-tests](https://github.com/Veronika181/rest-assured-api-tests): API tests in Java with REST Assured
- [Portfolio](https://veronika181.github.io/)
