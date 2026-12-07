# Oruki signed model catalog

This repository distributes public, editorial model metadata used by Oruki. It complements Oruki's direct discovery from model providers. Catalog entries do not imply that a model is installed, compatible with a local runtime, or available through a cloud account.

## Published files

- [`catalog/models-v1.json`](catalog/models-v1.json): UTF-8 JSON, schema version 1.
- [`catalog/models-v1.sig`](catalog/models-v1.sig): Base64 Ed25519 signature of the **exact JSON bytes**.

The currently trusted Ed25519 public key is `UBQqZmOQ+NReB5n0oyManqdL9f8VUXMmoQVlUjuoSeU=`. The private key is held separately and is never stored in this repository, CI, or the app bundle.

The initial catalog is version 1. It contains verified metadata for the official Amazon Ergo family and its MXFP4, MXFP8, and BF16 weight repositories. Oruki currently lists these weights as downloadable without claiming a verified compatible local runtime or cloud route.

## Publication rules

1. Validate schema and repository metadata. Do not add credentials, personal information, local paths, model weights, or unverified compatibility claims.
2. Increment `catalog_version` strictly for each published change. Never modify a published version in place.
3. Sign the final JSON bytes using the corresponding private Ed25519 key outside GitHub.
4. Verify the signature with the trusted public key before publication.
5. Commit the JSON and signature **together** on `main`; do not force-push or rewrite published history.
6. Verify both public HTTPS URLs return HTTP 200 and that their bytes validate against the trusted public key.

Oruki accepts a new catalog only after signature and schema checks and rejects a lower catalog version. If the two URLs temporarily serve different commits, Oruki retains its last valid cached catalog and retries later. To correct a published mistake or restore older content, publish a newly signed catalog with a **higher** version number. Key rotation requires an app release that trusts the new public key; changing this repository alone cannot rotate trust.

Public endpoints:

- https://raw.githubusercontent.com/davidoliva-git/oruki-catalog/main/catalog/models-v1.json
- https://raw.githubusercontent.com/davidoliva-git/oruki-catalog/main/catalog/models-v1.sig
