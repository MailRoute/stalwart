# MailRoute build of Stalwart 0.16.27

This branch is upstream [`v0.16.27`](https://github.com/stalwartlabs/stalwart/releases/tag/v0.16.27)
plus the commits below. It is the source of the Stalwart server MailRoute runs
(AGPL-3.0; offered here as required by section 13).

| Commit | Change |
|---|---|
| store: build against FDB 7.3 (`fdb-7_3`) | our FoundationDB clusters run 7.3.x; upstream builds against the 7.4 client API |
| Redis: client certificate (mutual TLS) and custom CA via environment | `STALWART_REDIS_TLS_CERT` / `_KEY` / `_CA`: present a client certificate to Redis/Valkey and Sentinel that require one (`tls-auth-clients yes`), for single, cluster and Sentinel stores. Unset = upstream behaviour. |

Build (community edition, no enterprise features):

    cargo build -p stalwart --release --no-default-features --features "s3,mysql,foundationdb,redis,rocks"

Rebased 2026-11-27 from `mailroute/0.16.24` onto `v0.16.27`: both commits applied unchanged (the
FDB 7.3 line now sits next to upstream's `rust-s3` 0.38). 0.16.26+ builds with
`target-cpu=x86-64-v2`.
