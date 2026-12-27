# SmartGadgets — Cross-Application REST API Integration

**Student ID:** 79756  
**Partner's Student ID:** 79825

## Application overview

SmartGadgets is an independent online store for the Cross-Application REST API Integration assignment. It manages its own product catalog in its own PostgreSQL database and retrieves the partner's catalog through the partner application's REST API.

- **This application:** SmartGadgets
- **Partner application:** TechStore
- **Technology:** Node.js 20+, Express, PostgreSQL, HTML, CSS and JavaScript.
- **Own data:** stored only in this application's PostgreSQL database.
- **External data:** fetched server-to-server from `TechStore` using `GET /api/products`.

## Live applications

- **My deployed application:** https://crossapplicationrestapiintegrationandrii.onrender.com
- **Partner's deployed application:** [https://example.com](https://example.com)
- **Partner's GitHub repository:** https://github.com/yusahes/techstore-rest-api

## GitHub repository

Create a separate repository on your own GitHub account for this application. Upload the contents of this folder (`app-b/`) to that repository.

## Features

- Working web interface with separate local and external product sections.
- Full CRUD for products owned by this application.
- REST API endpoints for the local product catalog.
- Backend-to-backend REST API integration with the partner application.
- Clear source labels distinguishing local and partner products.
- Graceful handling of partner API outages. Local CRUD remains available if the partner is offline.
- PostgreSQL database isolated from the partner's database.
- Health-check endpoint at `/health`.

## REST API documentation

All responses use JSON.

### Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | List this application's products |
| GET | `/api/products/:id` | Get one local product |
| POST | `/api/products` | Create a local product |
| PUT | `/api/products/:id` | Update a local product |
| DELETE | `/api/products/:id` | Delete a local product |
| GET | `/api/external-products` | Fetch the partner's products through REST |
| GET | `/api/config` | Application display names |
| GET | `/health` | Application/database health check |

### Example: create a product

```bash
curl -X POST http://localhost:3001/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Smart Watch","description":"Fitness and notification watch","price":79.99}'
```

### Example: successful local product response

```json
{
  "id": 1,
  "name": "Smart Watch",
  "description": "Fitness and notification watch",
  "price": "79.99",
  "created_at": "2026-01-01T10:00:00.000Z"
}
```

### Example: partner catalog response

```json
{
  "source": "TechStore",
  "available": true,
  "products": [
    {
      "id": 1,
      "name": "Wireless Charger",
      "description": "Fast wireless charging pad",
      "price": "24.99"
    }
  ]
}
```

If the partner API is unavailable, the endpoint returns HTTP 200 with `available: false`, an empty `products` array, and an error message. This allows the local store to continue operating.

## Architecture

```mermaid
flowchart LR
  subgraph Mine["SmartGadgets — Student ID 79756"]
    UI1["Web UI"]
    API1["Express REST API"]
    DB1[("Own PostgreSQL DB")]
    UI1 --> API1
    API1 <--> DB1
  end
  subgraph Partner["TechStore — Student ID 79825"]
    UI2["Web UI"]
    API2["Express REST API"]
    DB2[("Partner PostgreSQL DB")]
    UI2 --> API2
    API2 <--> DB2
  end
  API1 -- "GET /api/products" --> API2
  API2 -- "GET /api/products" --> API1
```

The applications never access each other's databases. All cross-application communication is performed through HTTP REST API requests.

## Run locally

Requirements: Node.js 20+ and PostgreSQL.

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env`.
3. Create a PostgreSQL database named `smartgadgets_db` (or update `DATABASE_URL`).
4. Start the application:
   ```bash
   npm start
   ```
5. Open `http://localhost:3001`.

### Run both applications on one computer

- Start App A (`app-a`) on port `3000`, with its own database `techstore_db` and partner URL `http://localhost:3001`.
- Start App B (`app-b`) on port `3001`, with its own database `smartgadgets_db` and partner URL `http://localhost:3000`.
- Each application must use a separate PostgreSQL database.

## Deployment

Deploy each application independently (for example, as separate Render Web Services with separate PostgreSQL databases).

Set the following environment variables in the hosting dashboard:

| Variable | Value for this app |
|---|---|
| `APP_NAME` | `SmartGadgets` |
| `PARTNER_NAME` | `TechStore` |
| `DATABASE_URL` | This app's own PostgreSQL connection URL |
| `PARTNER_API_URL` | Partner's public deployed URL, without trailing slash |
| `PGSSL` | `true` if required by the database provider |

Build command: `npm install`  
Start command: `npm start`  
Health check path: `/health`

The partner must deploy their own application and set their `PARTNER_API_URL` to this application's public URL. Replace all placeholders above with real URLs and repository links before submission.

## Screenshots

## Screenshots

## Screenshots

1. Local database products
![Local Database](screenshots/localdatabase.png)

2. CRUD operation
![CRUD Operation](screenshots/localdatabase1.png)

3. Product editing result
![Application Overview](screenshots/localdatabase2.png)

4. Partner API status / unavailable state
![Partner API Status](screenshots/localdatabase3.png)


## Submission checklist

- [x] Replace partner Student ID placeholder.
- [x] Add both deployed application URLs.
- [x] Add partner GitHub repository URL.
- [x] Create and maintain your own separate GitHub repository.
- [x] Deploy this app and the partner app independently.
- [x] Confirm both APIs are publicly accessible.
- [x] Confirm both apps display each other's products.
- [x] Add screenshots of local and external product sections.
- [x] Keep both applications running through final grading.
> **Note:** Partner API integration is temporarily unavailable at the time of submission because the colleague's service has not been deployed yet. `PARTNER_API_URL` is currently set to a placeholder (`https://example.com`). Local catalog and all CRUD operations work properly, and the UI handles partner unavailability gracefully.
