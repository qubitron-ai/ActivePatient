# Expose only the app URL to the outside world

The API (and Swagger) stay internal; only the frontend app is reachable from the internet.

## What was changed

1. **Frontend (`InsuranceClaims/src/services/api.js`)**  
   The app now uses a **relative API URL** (`/api` on the same host). So when users open the app at your public URL, all API calls go to `https://your-public-host/api` and are proxied to the backend. Swagger is never requested from outside.

2. **API CORS (`Program.cs`)**  
   CORS allows both `http://localhost:5173` (dev) and the origin taken from `client:AppUrl` in `appsettings.json`. When you set the public app URL there, the API will accept requests from that origin.

3. **Reverse proxy config (`nginx-expose-app-only.conf`)**  
   Use this with nginx so that:
   - **/** → frontend (e.g. `http://127.0.0.1:5173`)
   - **/api** → backend (e.g. `https://127.0.0.1:7233`)
   - **/swagger** → not exposed (returns 404 from outside)

## Setup steps

1. **Set the public app URL** in `InsuranceClaimsAPI/.../appsettings.json`:
   ```json
   "client": {
     "AppUrl": "http://YOUR-PUBLIC-IP-OR-DOMAIN/login?userId=..."
   }
   ```
   Use `https://` if you add SSL later.

2. **Run the app and API** (unchanged):
   - Frontend: `cd InsuranceClaims && npm run dev` (or build and serve on 5173)
   - API: run the .NET app (listening on https://localhost:7233)

3. **Install and run nginx** (on the same machine):
   - Copy `nginx-expose-app-only.conf` into your nginx `conf.d` or include it from the main `nginx.conf`.
   - Reload nginx.
   - Open the firewall for port 80 (and 443 if you use HTTPS).

4. **Use only the public URL**  
   External users open `http://YOUR-PUBLIC-IP` (or your domain). They get the app; `/api` is proxied; Swagger is not exposed.

## Optional: bind API to localhost only

To make sure the API is not directly reachable from the network, in `InsuranceClaimsAPI/.../Properties/launchSettings.json` (or your hosting config) set the application URL to `https://localhost:7233` (no `0.0.0.0`). Then only nginx (on the same machine) can reach it.
