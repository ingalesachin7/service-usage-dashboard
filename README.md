# Service Usage Dashboard

A dependency-free Node.js dashboard for an operations lead with about 10 minutes each morning.

## Run

Requires Node.js 18+.

    npm start

Open http://localhost:3000.

Run tests with:

    npm test

## Included

- GET /api/usage
- Requests, error rate, average p95, and spend KPIs
- Service filter, date range, and search
- Automatic deterioration callout
- Data-handling tests

## Data quality decisions

1. Removed the exact duplicate payments-api row on 2026-10-12.
2. Normalized service names to lowercase, including Payments-API.
3. Reclassified the 2026-10-19 Payments-API row as web-gateway because its traffic and latency match that service and web-gateway was missing that day. This is an explicit inference.
4. Kept missing p95 values missing and excluded them from averages.
5. Excluded the negative $-130.28 search cost from spend totals.
