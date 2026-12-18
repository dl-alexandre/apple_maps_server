# Changelog

## 0.3.1 (2026-12-18)

### Security

- Raise the minimum Req, JOSE, Mint and HPAX versions to exclude releases with known advisories.

## 0.3.0 (2026-06-10)

- Narrowed token-generation `rescue` to expected error types so programmer errors propagate.

## 0.2.0 (2026-06-09)

- Coordinated version bump across all packages; added missing documentation

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-04-13

Initial release.

### Added
- ES256 JWT signing from an Apple Maps `.p8` private key, with the
  `iss` / `iat` / `exp` / `scope: "server_api"` claim set Apple requires.
- `GET /v1/token` access-token exchange.
- `AppleMapsServer.TokenCache` — supervised GenServer that caches the
  access token until ~60 s before expiry.
- Endpoints: `search/2`, `search_autocomplete/2`, `geocode/2`,
  `reverse_geocode/2`, `directions/3`, `etas/3`.
- Optional response decoding (`decode: true`) into `AppleMapsServer.Place` /
  `AppleMapsServer.Coordinate` structs.
- `AppleMapsServer.Error` with status-aware messages.
- Bypass-driven unit tests for auth, HTTP envelope, caching, and decoding.
