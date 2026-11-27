# Cryptography

## In practice

A service distributing downloadable archives can publish a SHA-256 checksum through a trusted channel. A client can hash the downloaded bytes with `node:crypto` and compare the result with the published digest to detect corruption or unexpected changes.
