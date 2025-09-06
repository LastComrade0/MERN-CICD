1) Naming & Versions (consistency first)

Node.js version (one choice for all places): e.g., “Node 18 LTS”.

Image naming convention:

Backend image: registry/mern-todo/server (tagged by branch/commit).

Frontend image: registry/mern-todo/client (tagged by branch/commit).

Tagging strategy:

Feature branches: feature-<name>-<shortsha>

Dev branch: dev-<shortsha>

Main: latest and prod-<shortsha>

2) Service boundaries (what runs where)

server service (Express API)

Responsible for API routes and DB connectivity.

Exposes one port (backend port).

Depends on MongoDB (Atlas in cloud; optional local mongo for dev).

client service (React UI)

Built once, served as static assets.

Communicates with server via API base URL.

mongo service (optional, local only)

Only for offline/local dev if you want it.

Not used in cloud (Atlas will be used instead).

3) Environment variables (who needs what)

Server service needs:

PORT (backend listen port).

MONGODB_URI (Atlas connection string).

CORS_ORIGIN (client URL).

NODE_ENV (development, staging, production).

Client service needs:

API_BASE_URL (public URL to backend /api).

Build-time only; not secret.

Local secrets handling:

Backend: /server/.env (gitignored).

Frontend: /client/.env.local (public values only).

CI/CD secrets handling:

Store backend secrets in repo secrets and host environment settings.

Frontend build-time var set in CI or host build settings.

4) Health checks (how compose knows services are ready)

Server health:

HTTP GET to /healthz should return a simple OK payload and 200 status.

Client health:

HTTP GET to the root path returns the built index page (200).

Compose should declare these checks so:

client waits for server to be healthy (in local dev flow).

CI can validate containers started successfully.

5) Networking (how services find each other)

One user-defined bridge network for all services (local).

Hostnames by service name:

Client calls server using http://server:<port> inside the compose network (local).

For browser access during local dev, client uses http://localhost:<server-port> (thus the need for CORS_ORIGIN).

In cloud:

Client references server via the deployed public URL (e.g., https://api.example.com).

6) Build strategy (what each image contains)

Server image (Express):

Base: Node LTS.

Install production dependencies only for runtime image.

Include app source (excluding dev-only files).

Start the Node process with a single command.

Expose the backend port.

Client image (React):

Build static assets (once).

Serve with a lightweight static server (any equivalent is fine).

No secrets in the image (only public config baked at build time).

7) Volumes & persistence (local only)

Optional named volume for local Mongo data (if you use the mongo service).

No persistence needed for client/server containers in local dev (stateless).

In cloud (Atlas): DB persistence is managed by Atlas.

8) Ports (local developer ergonomics)

Server container port mapped to a local port (choose a fixed one to avoid clashes).

Client container port mapped to a local port (different from server).

Document these in README so you don’t forget which is which.

9) Compose profiles (optional, but clean)

Define a local profile that brings up client, server, and (optionally) mongo.

Define a dev profile that uses Atlas instead of local mongo.

No prod compose needed if you deploy to a platform that runs images directly; otherwise you can have a minimal prod compose for a VM deployment scenario.

10) Environments mapping table (write this into your README)
Environment	Client URL (browser)	Server URL (public)	DB	Notes
Local	http://localhost:<client>	http://localhost:<server>	Local Mongo or Atlas	CORS_ORIGIN set to client URL
Dev (cloud)	https://dev-frontend.xyz	https://dev-api.xyz	Atlas (dev database)	CI pushes images with dev-* tags
Prod	https://app.xyz	https://api.xyz	Atlas (prod database)	CI pushes latest/prod-* tags
11) Registry & image lifecycle (how CI/CD will use this)

Registry choice: GitHub Container Registry or Docker Hub.

Push policy:

On PR/feature: build and push images with branch/sha tags (or skip push if you prefer speed).

On dev: build and push dev-tagged images, optionally auto-deploy to dev environment.

On main: build and push latest and prod-<sha> tags, trigger deploy to prod environment.

Retention:

Keep only the latest N images per branch to avoid clutter (configure in registry if supported).

12) Security & secrets (avoid common leaks)

Do not bake MONGODB_URI into images.

Inject MONGODB_URI at runtime via environment variables (CI and host).

Keep dev vs prod URIs separate (MONGODB_URI_DEV, MONGODB_URI_PROD).

Ensure the frontend’s public API URL is the only thing embedded at build time.

13) Rollback plan (when a release goes wrong)

Keep previous image tags (e.g., prod-<previous-sha>).

Document a manual rollback step:

Re-deploy previous image tag in your host.

Confirm health checks pass.

Create a short checklist for post-rollback verification (API, UI, DB connectivity).

14) Documentation artifacts to create today (no code)

/ops/docker-notes.md:

Node version, image names, tagging rules, ports, health checks, envs per service.

/ops/compose-plan.md:

Services list, dependencies, networks, optional mongo for local, profiles (local, dev), and which env file each service reads.

README additions:

Port matrix (who listens where).

Environment mapping table (above).

One paragraph “how CI/CD will build and deploy images.”