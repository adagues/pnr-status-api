# PNR Status API — Product Context

## Vision

A lightweight REST API that retrieves and normalizes PNR (Passenger Name Record) data from multiple GDS sources, returning a unified JSON response with flight status, passenger details, and ticketing information.

## Domain Glossary

| Term | Definition |
|------|-----------|
| **PNR** | Passenger Name Record — the core booking object in any GDS containing itinerary, passengers, ticketing, and remarks. |
| **Record Locator** | The 6-character alphanumeric reference to a PNR, called **Record Locator** in Amadeus (e.g., `XYZABC`), **Confirmation Number** in Sabre, **PNR Locator** in Travelport. Format: `[A-Z0-9]{6}`. |
| **GDS** | Global Distribution System — centralized reservation platforms (Amadeus 1A, Sabre 1S, Travelport/Galileo 1G). |
| **Cryptic Commands** | Native GDS command language. Amadeus example: `RT{locator}` to retrieve a PNR, `DO` to display itinerary. |
| **Segment** | A single flight leg within an itinerary (e.g., CDG→LHR on AF1234). |
| **SSR** | Special Service Request — passenger-specific requests (meals, wheelchair, infant). |
| **OSI** | Other Service Information — free-text notes in the PNR. |
| **ARNK** | Arrival Unknown — surface segment (ground transport between flights). |
| **e-Ticket** | Electronic ticket with a 13-digit number (e.g., `057-1234567890`). |
| **Coupon Status** | Status of each flight coupon: `OPEN`, `USED`, `VOID`, `RFND`, `EXCH`. |
| **Codeshare** | A flight operated by one airline but sold under another's flight number. |
| **IROPS** | Irregular Operations — disruptions (cancellations, delays, diversions). |

## Booking Status Codes (Industry Standard)

| Code | Meaning |
|------|---------|
| `HK` | Confirmed |
| `HL` | Waitlisted |
| `HX` | Cancelled by airline |
| `UC` | Unable to confirm |
| `UN` | Airline unable |
| `NO` | No action taken |
| `TK` | Schedule change — confirm or reject |
| `SS` | Sold (pending confirmation) |

## Flight Status Values

| Status | Description |
|--------|-------------|
| `SCHEDULED` | Normal, on time |
| `DELAYED` | Delayed (includes estimated new time) |
| `BOARDING` | Gate open, boarding in progress |
| `DEPARTED` | Airborne |
| `ARRIVED` | Landed at destination |
| `CANCELLED` | Flight cancelled |
| `DIVERTED` | Diverted to alternate airport |

## Target Users

- **Travel Management Companies (TMCs)** — need real-time PNR status for corporate traveler dashboards
- **Online Travel Agencies (OTAs)** — post-booking status pages
- **Airline Ops teams** — monitoring tools for IROPS management
- **Corporate travel platforms** — duty of care & traveler tracking

## Non-Functional Requirements

- Response time: < 200ms for cached data, < 2s for GDS fetch
- Support JSON responses only (no XML)
- API versioning via URL path (`/v1/`)
- Rate limiting: 100 req/s per API key
- Mock GDS layer for development/demo (no real GDS credentials needed)

## Tech Stack Preferences

- **Language:** Python 3.12+
- **Framework:** FastAPI
- **Testing:** pytest with async support
- **Data validation:** Pydantic v2
- **Documentation:** Auto-generated OpenAPI/Swagger

## Out of Scope (for this demo)

- Real GDS connectivity (mock data only)
- Authentication/authorization (no API keys in demo)
- Database persistence (in-memory only)
- Frontend/UI
