# Changelog

## 0.2.1 - Unreleased

- Changed the reported `c2paSpecificationVersion` from 2.4.0 to 2.5.0: `c2pa-sbr.json` follows the published C2PA
    2.5 OpenAPI document, and `info.version` of `openapi.yaml` equals it, as the specification requires
- Added `GET /v1`: the API base answers with the discovery document of `/.well-known/c2pa-soft-binding-resolution`,
    so the API address resolves as a link; `/v1/` redirects to it
- Changed the conformance runner to harness 1.1.1, with the discovery checks always on
- Updated all locked dependencies, GitHub Actions, git hooks, uv 0.13.10 and the Docker base image
    `python:3.14-slim`, which clears the findings of `uv audit`

## 0.2.0 - 2026-10-13

- Added matching on 256-bit Version 0 Meta-Codes; a query may hold only a Meta-Code, and shorter units are still
    ignored, as IEP-0020 requires
- Changed the score to the best single unit: 100 for an equal Instance-Code, up to 99 for a Semantic-, Content- or
    Data-Code, and up to 85 for a Meta-Code, the same rule as iscc-c2pa-store
- Added documentation of the public instances, release deploys and mainnet rate limits

## 0.1.0 - 2026-10-13

- Added the query, fetch and service routes of the C2PA Soft Binding Resolution API for `io.iscc.v0`, reporting
    version 2.4.0 of the C2PA OpenAPI document
- Added search through the ISCC Discovery Protocol: only declarations whose gateway URL is a manifest address
    (`…/manifests/{manifestId}`) serving a C2PA Manifest Store become matches
- Added a per-match `endpoint` for stateless manifest fetches, and HEAD on every GET route
- Added the landing page with an in-browser file check (c2pa-web) against the C2PA trust list
- Added the container image, CI with the C2PA conformance harness, release promotion of tested images and the
    documentation site
