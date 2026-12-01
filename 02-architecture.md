# Waycor Architecture 2

**Course:** BU-COS209 Innovation in Web Design and Development
**Team:** Quantum (Team 7)

## 1. Shape of the system

**Decision: a modular monolith.** Waycor is one Node.js and Express app, deployed as a single unit, split into modules for Search, Locations, Directions, Reporting and Admin verification. All modules share one PostgreSQL database.

**Why this fits Waycor:**
- The MVP has five features and a small team, so one app is the quickest thing to build, run and debug. A problem in search or reporting can be traced in one codebase.
- The modules are closely tied to the same data. Reports point to locations, routes point to anchors and destinations, and approving a report edits a location or route. Splitting these into separate services would mean network calls between pieces that currently just share a database transaction.
- Waycor's traffic is mostly students reading location pages and searching, with occasional reports and admin updates. Nothing in the PRD needs one part to scale separately from the rest.
- The modules keep their own code, so if Search ever needs to scale on its own (for example during orientation week), it can be pulled out later.

**Why not a plain monolith or microservices:** a plain monolith with no module boundaries would get tangled as the data rules grow (verification sources, review states, notice expiry). Microservices would add deployment work and failure points that a campus MVP does not need.

**The trade-off we accept:** the app scales as one unit, and we have to keep the module boundaries ourselves. Express does not enforce them.

## 2. Database and hosting

**Decision: PostgreSQL.**

**Why PostgreSQL for Waycor:**
- The data is relational. An office points to its parent building through `parent_location_id`, aliases belong to a location, a route connects an anchor to a destination, and reports belong to a location.
- Search can run inside the database. `ILIKE` gives case-insensitive matching for `wra` and `WRA`, and the `pg_trgm` extension handles small spelling mistakes (FR-1, FR-2), so a separate search engine is not needed for a campus-sized dataset.
- Transactions keep verification safe. When an admin approves a report, the location or route update, the verification source and `last_verified_at` are saved together or not at all (FR-7).
- Review states and the five report statuses fit simple constrained columns, which makes the moderation queue a normal query: photo or three or more independent reports first.

**How we plan to host it:**
1. Use a managed PostgreSQL instance on the same platform as the Express app (for example Render), so we do not install, secure or patch a database server ourselves.
2. Put the connection string in a `DATABASE_URL` environment variable. It is never committed to GitHub.
3. Only the Express app connects to the database. Students' phones never reach it directly.
4. Keep all queries in the model layer, so the database could be swapped later without touching routes or controllers.
5. Create the tables (Location, Alias, LandmarkRoute, UpdateReport, Admin) through migration files kept in the repository, so every teammate and the hosted copy have the same schema.
6. Before the pilot, check the plan's storage limit, backup options and whether the free tier expires or sleeps, since a sleeping database or app would slow the first load on a slow connection.

**What this costs us:** we write and run migrations, and we are responsible for checking that backups exist. The initial buildings, aliases, routes and entrance notes also have to be entered and verified by someone before the pilot, which is still an open question in the PRD.

## 3. Build and buy

| Capability | Decision | Reason |
| --- | --- | --- |
| Alias and office search | Build | This is the main thing Waycor offers. The abbreviations and office-to-building mapping are specific to Babcock. |
| Landmark-based directions | Build | Routes are hand-verified from Primary Anchors. Nothing off the shelf knows Babcock's shortcuts and entrances. |
| Location pages, notices and Last Verified date | Build | These are Waycor's own data and rules. |
| Anonymous reporting and moderation queue | Build | The prioritising rules (photo or 3+ independent reports) and the "never auto-publish" rule are specific to Waycor. |
| Admin verification workflow | Build | Required verification source, review states and automatic `last_verified_at` refresh. |
| Rate limiting on reports | Build, using an existing Express library | A few lines of configuration. We choose the limits, and the library handles the counting. |
| Admin login | Buy: a hosted auth provider (e.g. Clerk or Auth0) | Only admins log in, but these accounts control what the public sees, so login should not be written by us. The `Admin` table stores the provider's user ID rather than raw passwords (refining the PRD's conceptual `credentials` attribute). |
| Photo storage | Buy: cloud object storage (e.g. Cloudinary or Cloudflare R2) | Safer and cheaper than keeping files on our own server. Photos are limited to 5 MB and compressed. |
| Hosting and PostgreSQL | Buy: managed platform (e.g. Render) | Less to run for a small team, with HTTPS and logs built in. |
| Map and directions service (e.g. Google Maps) | Do not buy | The PRD names Google Maps mismatches (wrong routes, outdated pins) as part of the problem, and live GPS is out of scope for the MVP. |
| Email service | Not needed for the MVP | Nothing in the PRD requires sending email. |