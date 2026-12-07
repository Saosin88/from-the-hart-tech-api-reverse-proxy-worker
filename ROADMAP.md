# API Gateway — Known Constraints

> For what the gateway does: `README.md` (routing, auth, CORS, caching). Conventions: `AGENTS.md`.

## Current state (one paragraph)

A single Cloudflare Worker in front of Auth (GCP Cloud Run), Projects and Storage (AWS Lambda Function URLs), and Identity. It verifies the ID token, forwards it to the backend as `X-From-The-Hart-Authorization`, and signs AWS subrequests with SigV4. Routing is prefix-based off `apiEndpointsMap` in `src/routes.ts`; per-service behaviour (caching, token validation, Turnstile, cacheability) is configured there too. CORS and method gating live in `src/response-headers.ts` and are configured in `src/config.ts`.

## Known constraints (not defects)

- **CORS is method-gated at the gateway, not only on preflight.** `allowedMethods` doubles as a request filter, so removing a method there makes it unreachable rather than merely unavailable to browsers. Keep the list aligned with each service's real surface.
- **GET/HEAD bodies are discarded, and SigV4 signs the empty-body hash.** `addAwsSignatureToRequest()` drops any body on GET/HEAD and sets `x-amz-content-sha256` to the empty-string hash so the signature matches what is actually forwarded. If GET/HEAD bodies are ever forwarded instead, the real body hash must be signed — otherwise SigV4 fails with `SignatureDoesNotMatch`.
- **The storage CDN origin sends no CORS headers.** The CloudFront cache policy sets `headers_config { header_behavior = "none" }` and has no `ResponseHeadersPolicy`, so signed object responses carry no `Access-Control-Allow-Origin`. Browser `fetch()` of a signed file URL will be blocked; `<img>`, `<video>`, and top-level navigation still work. See `from-the-hart-storage/ROADMAP.md` item 8.

## Where the full reasoning lives

| What | Where |
|---|---|
| Storage API surface being proxied | `from-the-hart-storage/specs/storage-v2/design.md` §5 |
| Storage roadmap (downloads, content-type trust, trash purge, move-to-root) | `from-the-hart-storage/ROADMAP.md` items 8–13 |
| CORS, security headers, method gating | `src/response-headers.ts`, `src/config.ts` |
| Routing and per-service config | `src/routes.ts` |
