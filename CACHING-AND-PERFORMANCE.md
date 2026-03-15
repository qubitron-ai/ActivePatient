# Caching, production build, and lazy loading

## 1. Cache-Control on API and static files

### API (InsuranceClaimsAPI)

- **File responses** (images, PDFs) now send `Cache-Control` so browsers can cache them:
  - **Images** (bill photos, insurance cards, profile photos): `public, max-age=3600` (1 hour).
  - **Documents/PDFs**: `public, max-age=1800` (30 minutes).
- **Reference data** endpoints cache on the client for 60 seconds:
  - `GetCodeType`, `GetDistinctState` use `[ResponseCache(Duration = 60, Location = ResponseCacheLocation.Client)]`.
- **Response caching** middleware is enabled in `Program.cs` (`AddResponseCaching()`, `UseResponseCaching()`).

Helper used for file responses: `InsuranceClaimsAPI.Infrastructure.ResponseCacheHelper` (SetImageCache, SetDocumentCache).

### Frontend static files (production)

- Use **nginx** (or similar) to serve the built app and set cache headers. Example: `InsuranceClaims/nginx-prod-cache.conf`.
  - Hashed JS/CSS: `Cache-Control: public, max-age=31536000, immutable`.
  - `index.html`: `no-cache` so users get updates.
- If you serve `dist/` with another server, set long cache for hashed assets and no-cache for `index.html`.

---

## 2. Production build

### Commands (InsuranceClaims)

```bash
cd InsuranceClaims
npm run build          # or npm run build:prod
npm run serve:prod     # serves dist on port 5173 (vite preview)
```

For a real deployment:

1. Run `npm run build`.
2. Serve the `dist/` folder with nginx (see `nginx-prod-cache.conf`), IIS, or any static host.
3. Point the app URL (and API proxy if needed) to that server.

### Build optimizations (vite.config.js)

- **manualChunks**: Vendor code is split (e.g. MUI, charts) so shared chunks can be cached separately.
- **chunkSizeWarningLimit**: 600 to allow slightly larger chunks where it helps.

---

## 3. Lazy loading

- **Routes**: All main routes are loaded with `React.lazy()` so only the current route’s chunk is loaded first. Login, Register, Dashboard, Admin pages, etc. are lazy.
- **Suspense**: A single `<Suspense fallback={<PageLoader />}>` wraps routes so users see “Loading...” while a chunk loads.
- **Prefetch on login**: On the login page, after 1.5s the app prefetches the Dashboard and AdminDashboard chunks so post-login navigation is faster.

---

## Summary

| Area              | What was added |
|-------------------|----------------|
| **API file cache**| Cache-Control on bill/insurance/profile/vault/ledger file endpoints (images 1h, PDFs 30m). |
| **API response cache** | Response caching middleware; [ResponseCache] on GetCodeType, GetDistinctState. |
| **Production build** | `build:prod`, `serve:prod` scripts; manualChunks in Vite; nginx-prod-cache.conf. |
| **Lazy loading**     | All routes lazy; Suspense + PageLoader; prefetch of Dashboard/AdminDashboard on login. |
