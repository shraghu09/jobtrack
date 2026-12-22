# Trackly frontend

Responsive React/Vite frontend for the Job Application Tracker Spring Boot API.

## Application preview

![Trackly dashboard screenshot](./trackly-dashboard.png)

*Dashboard preview shown with sample data.*

## Run locally

```sh
npm install
npm run dev
```

By default, Vite proxies `/api` requests to `http://localhost:8080`, and the frontend calls `/api/v1`. To use another backend URL, set `VITE_API_BASE_URL` in a local `.env` file (for example, `http://localhost:8080/api/v1`). `.env` is ignored by Git.

## Backend integration

- Applications use the API's search, status/location filters, sorting, pagination, status updates, and status history.
- Dashboard charts use the dashboard summary and statistics endpoints; application activity uses actual status-history responses.
- Interview listings are assembled from the per-application interview endpoint because the backend has no global interview listing route.
- Follow-up status is the backend's `PENDING`/`COMPLETED`; interview status and follow-up type are not exposed by the API and are not represented as editable fields.
- Analytics are derived only from tracked applications and backend dashboard statistics. Conversion rates reflect current application status.
- Authentication uses the backend access and refresh tokens. The access token is attached as a Bearer token and refreshed after an authorized API response returns `401`.

The backend currently does not configure CORS. The Vite proxy handles local development; a separately hosted frontend needs its origin enabled by the backend or a same-origin reverse proxy.
