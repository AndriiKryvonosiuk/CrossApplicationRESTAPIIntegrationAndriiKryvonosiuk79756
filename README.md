# CrossApplicationRESTAPIIntegrationAndriiKryvonosiuk79756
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

- **My deployed application:** [ADD_PUBLIC_APP_URL]
- **Partner's deployed application:** [ADD_PARTNER_PUBLIC_APP_URL]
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
