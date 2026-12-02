# Waycor Architecture

**Course:** BU-COS209 Innovation in Web Design and Development
**Team:** Quantum (Team 7)

## 1. Architectural layers and steps

Every request to the Waycor backend passes through five layers in this order: Routes, Middleware, Controller, Model, Database.

### Searching for a location (FR-1, FR-2)

`GET /api/search?q=wra`

| Step | Layer | What happens |
| --- | --- | --- |
| 1 | Routes | The request is matched to the search controller. |
| 2 | Middleware | `validateSearch` trims the query and rejects an empty one. |
| 3 | Controller | Receives the query and calls the search model. |
| 4 | Model | Looks through aliases, official names and office names, ignoring case. If there is no exact match, it looks for close spellings. |
| 5 | Database | PostgreSQL returns the matching rows, including the parent building for an office. |
| 6 | Controller | Sends `200 OK` with the location, entrance note and Last Verified date, or spelling suggestions, or a "no result found" message. |

### Submitting an anonymous report (FR-5, FR-6)

`POST /api/reports`

| Step | Layer | What happens |
| --- | --- | --- |
| 1 | Routes | The request is matched to the report controller. |
| 2 | Middleware | The rate limiter and `validateReport` run. The issue type must be valid, the description at most 500 characters and the photo at most 5 MB in a supported format. |
| 3 | Controller | Receives the valid request, passes the photo to the Media component to compress and upload it, and calls the report model. |
| 4 | Model | Runs `INSERT INTO update_reports` with status `Pending`. If the report has a photo or is the third independent report for that location, the location is marked `Update Under Review`. Public location data is not changed. |
| 5 | Database | PostgreSQL stores the row and creates its ID. |
| 6 | Controller | Sends `201 Created` with a confirmation. |

A 600-character description is stopped at step 2 with a 400. A source sending reports too quickly is stopped at step 2 with a 429. In both cases the database is never touched.

## 2. Components of the backend

| Component | Requirements | What it does in Waycor |
| --- | --- | --- |
| Search | FR-1, FR-2 | Finds a building or office from an abbreviation (`SCLT`, `CIT`, `BBS`, `WRA`, `SAT`), a nickname or an office name. Returns suggestions or a "no result" message when nothing matches. |
| Locations | FR-3 | Serves each location page: official name, parent building, entrance note, optional photo, status, temporary venue notices and Last Verified date. |
| Directions | FR-4 | Returns the verified walking steps and estimated time from a chosen Primary Anchor (for example the Amphitheatre) to a destination. Offers the nearest anchor or a report option when no route exists. |
| Reporting | FR-5, FR-6 | Accepts reports without login, rate-limits repeat submissions, saves them as `Pending` and puts reports with photos or 3+ independent submissions at the top of the queue. |
| Admin and verification | FR-7 | Admin login, review states (Pending, Needs More Information, Under Review, Verified, Rejected), editing of locations and routes, required verification source, automatic `last_verified_at` refresh, spam rejection and removal of sensitive photos. |
| Media | FR-3, FR-5 | Checks the 5 MB limit and image format, compresses entrance and report photos and stores them. |
| Shared concerns | All | Validation, error handling, logging, and keeping reporter identity off public pages. |

## 3. Technology choices and why

**Modular monolith.** Waycor is an MVP with five features and a small student team, so one app split into modules (Search, Locations, Directions, Reporting, Admin) is the simplest thing to build and deploy. Microservices would add network failures and deployment work that Waycor does not need yet.

**Node.js with Express.** The team is using JavaScript, and Node.js lets us use it on the server as well as in the web pages, so one language covers the whole project and time goes into the features. Express is the most widely used Node.js framework and has plenty of documentation. It leaves the structure to us, which is why the layers above are defined by the team.

**PostgreSQL.** Waycor's data is relational. A `Location` points to a parent `Location` (an office to its building), aliases belong to a location, routes connect an anchor to a destination and reports belong to a location. PostgreSQL also covers the PRD's specific needs:
- Case-insensitive search with `ILIKE`, and typo-tolerant matching with the `pg_trgm` extension, for FR-1 and FR-2. No separate search engine is needed for a campus-sized dataset.
- Transactions, so approving a report updates the route, the verification source and `last_verified_at` together or not at all (FR-7).
- It is free and widely documented. The cost is that we host it and write migrations.

**Managed hosting platform (e.g. Render).** The app deploys from GitHub with HTTPS built in, so the team does not patch a server. Free plans can sleep, which would slow the first load on slow 3G, so the plan limits must be checked before the pilot.

**Cloud image storage (e.g. Cloudinary or Cloudflare R2).** Entrance and report photos are stored outside our server, compressed and optional, so pages stay text-first and load within 3 seconds on slow 3G.

**Hosted login service for admins (e.g. Clerk or Auth0).** Only administrators log in, so authentication is bought rather than built. It is hard to get right and the admin accounts control what the public sees. Our `Admin` table only stores the provider's user ID and role (refining the conceptual `credentials` field from the PRD). No passwords are stored in PostgreSQL.

**Built by us.** Search, route handling and the moderation queue are written by the team, because the alias search and the verified-report workflow are what make Waycor different.