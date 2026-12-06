# SQLPage for TerraMaster TOS

SQLPage is a SQL-only web application builder. This repository contains offline TerraMaster packaging materials; no TerraMaster submission has been made.

- Upstream: https://github.com/sqlpage/SQLPage
- Docker image: `lovasoa/sqlpage:v0.42.0`
- License: MIT
- Architectures: `linux/amd64`, `linux/arm64`
- App IDs: `sqlpage-extra-tnas`, `sqlpage-extra-tnas-arm64`
- Container port: `8080`; example host port: `35565`
- Persistent site volume: `./site:/var/www`
- ARM64 runtime evidence: `publish/extra100-sqlpage-runtime-arm64-20261204-fixed.json`

The sample `site/index.sql` is intentionally token-free.
