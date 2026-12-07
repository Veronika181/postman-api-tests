# Bug reports: Czechitas API

Found while testing https://czechitas-api.vercel.app. Each bug has an automated test in the **Known bugs** folder of the collection. The tests describe the correct behaviour, so they fail until the bug is fixed (`npm run test:bugs`).

---

## BUG-1: `GET /hlasky/{id}` returns the quote with the next ID

**Severity:** Major. The endpoint returns wrong data without any error.

**Steps**
1. `GET /api/czechitas/hlasky/all` and note the quote with `"id": 1`.
2. `GET /api/czechitas/hlasky/1`

**Expected:** the quote with `"id": 1` ("Quality is free, but only to those who are willing to pay heavily for it." — DeMarco and Lister).
**Actual:** the quote with `"id": 2` (Benjamin Franklin). `GET /hlasky/0` returns the quote with `"id": 1`.

**Likely cause:** the endpoint uses the ID as a zero-based array index, while `/all` numbers quotes from 1.

---

## BUG-2: The last quote cannot be retrieved; `GET /hlasky/25` returns 500

**Severity:** Major. One record is unreachable and the server crashes.

**Steps:** `GET /api/czechitas/hlasky/25` (there are 25 quotes, IDs 1–25).

**Expected:** 200 with the quote with `"id": 25`.
**Actual:** 500 with an HTML error page instead of JSON. `GET /hlasky/26` correctly returns 400 "Your ID is too high or too low", so the range check is off by one. Probably the same cause as BUG-1.

---

## BUG-3: `POST /hlasky/create` returns 500

**Severity:** Major. The endpoint is listed in the course collection but cannot be used.

**Steps**
```http
POST /api/czechitas/hlasky/create
Content-Type: application/json

{ "quote": "Testing shows the presence, not the absence of bugs. — Edsger W. Dijkstra" }
```

**Expected:** 201 with the created quote, or 400 with a validation message if the body is not what the API expects.
**Actual:** 500 with an HTML error page.

---

## BUG-4: `GET /lektori/all` contains a duplicate ID

**Severity:** Minor. Clients that look lecturers up by ID get the wrong person.

**Steps:** `GET /api/czechitas/lektori/all`

**Expected:** every lecturer has a unique `id`.
**Actual:** IDs are `0, 1, 2, 3, 0`; two lecturers share `"id": 0`.
