# Public API

SimSoar provides a read-only versioned JSON API for approved public data.

## Endpoints

- `GET /api/v1`
- `GET /api/v1/flights?page=1&limit=25`
- `GET /api/v1/flights/{id}`
- `GET /api/v1/pilots?page=1&limit=25`
- `GET /api/v1/rankings?page=1&limit=25`

List responses contain `data` and `pagination`. The maximum page size is 100. Timestamps use ISO 8601 and distances use kilometers.

## Privacy

Only approved public records are returned. Detailed flight routes are simplified to a bounded number of points. Protected account and operational fields are never part of the public contract.

## Rate limits

Responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`. Requests beyond the current window receive HTTP 429 and `Retry-After`. Clients must back off and must not attempt to bypass limits.

The v1 API does not require an API key. Consumers should tolerate additive response fields and use the versioned endpoint path.
