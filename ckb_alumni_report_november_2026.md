## CKBuilders Alumni Report - November 2026

**Name:** Divine Oshione Anesi

**Period Covered:** 11-11-2026 to 12-12-2026


### Overview

- This report documents the Nervos work completed between mid-November and mid-December across five areas:
  * **Fiber Offers**, taken through an eight-phase security, protocol, SDK, CLI, and resolver remediation into a hardened v0.2.0 codebase verified live on CKB testnet against Fiber `v0.10.1` and external wallets
  * **Plimsoll**, extended with mempool-aware and profit-gated keeper execution plus external review documentation
  * **Loavix**, upgraded on production Fiber `v0.10.1` with closed legacy V1 channels, new public V2 routing channels, and standalone connector adoption
  * **Upcoming CKB / Fiber Hackathon Project**, covering the generic CKB, Fiber `v0.10.1`, and browser WASM node engineering while keeping all product and repository details redacted until submission
  * **Hosting Platform**, expanded with catalogued rootless stacks, automated Fiber node configuration reloads, inbound-liquidity alerting, and runner resource isolation

### Fiber Offers

- Completed an eight-phase remediation across the protocol, SDK, CLI, resolver, deployment, and live verification suites (41 merged PRs, 282 commits), advancing from v0.1.0 to the v0.2.0 release candidate:
  * Fixed network-to-currency mapping (`mainnet` -> `Fibb`, `testnet` -> `Fibt`, `dev` -> `Fibd`) and validated signed offers against the merchant node's `node_info.chain_hash`
  * Added a hash-verified UDT and RGB++ asset registry fed by operator configuration and `node_info.udt_cfg_infos`, failing closed on unconfigured token scripts (`ASSET_SCRIPT_NOT_CONFIGURED`)
  * Passed hex `expiry` to `new_invoice` and derived synchronized `expires_at` timestamps from node clock metadata
  * Unified JSON-RPC transport under one client (`FiberRpcClient`) with abort timeouts and structured error classification so permanent RPC failures are no longer masked as transient `503`s
  * Bound every minted invoice description to `(offer_id, resolution_id)` and enforced full payer-side offer and `parse_invoice` verification (`payee_public_key`, amount, currency, `udt_script`, expiry, binding, and `resolver_url`) prior to `send_payment`
  * Added `get_payment` settlement polling (`confirm: true`) so `payOffer` and `FiberRecurringPaymentScheduler` advance state only after confirmed settlement and safely reconcile in-flight attempts on restart
- Hardened offer lifecycle rules, state transitions, and abuse controls across PostgreSQL and file stores:
  * Changed single-use offers to consume on settlement (`invoice_paid` / `invoice_received`), holding while an unpaid invoice is live and releasing automatically on expiry or cancellation
  * Redesigned recurring offers to track cycles and caps per payer-held subscription key (`approval_id`) across PostgreSQL migrations, rejecting forged cycle requests
  * Enforced an atomic compare-and-set resolution transition table (`resolution-rules.js`) and persisted expiry sweeps cleanly across both stores
  * Replaced spoofable `X-Forwarded-*` trust with explicit `RESOLVER_PUBLIC_URL` and `RESOLVER_TRUSTED_PROXY_HOPS` handling, and added rate limiting to operator login, revocation, reads, and QR routes
- Formalized the protocol specification, post-quantum cryptography, and browser portability:
  * Authored the normative v1 specification (`docs/spec-v1.md`), five revisions of language-agnostic conformance vectors (237 checks), JSON Schemas, an OpenAPI description, and an independent Python verifier checked against ~14,000 mutated offers
  * Fixed RFC 8785 canonical JSON serialization (`__proto__` safety and lexicographic key sorting), strict Ed25519 key-type validation, uppercase Bech32m decoding, and strict URL normalization grammar
  * Moved `@fiber-offers/protocol` and `@fiber-offers/sdk/browser` to pure-JS cryptography, bundled with esbuild and verified in an isolated context without Node globals, raising minimum Node engines to `^22.20.0 || >=24.5.0`
  * Added post-quantum hybrid signatures (Ed25519 + ML-DSA-65 / FIPS 204) for offers, revocations, and subscriptions alongside `X25519MLKEM768` TLS curve preference
  * Found and blocked malformed ML-DSA-65 keys (`t1 = 0`, which otherwise verify zeroed signatures in both noble and OpenSSL) and small-order Ed25519 points across both implementations
  * Submitted the v1 specification and conformance suite for community review (`nervosnetwork/fiber` discussion #1833)
- Improved resolver availability, authorization boundaries, and operational observability:
  * Added signed `fallback_resolvers` with automatic SDK failover across resolver outages (`5xx` / timeout) with `409 INVOICE_REQUEST_INPROGRESS` retry backoff
  * Added scoped named operator keys (`read`, `manage`, `admin`), revocable database-backed sessions, and an operator offer `disable`/`enable` switch independent of the lifecycle key
  * Locked down anonymous read routes (`/offers`, resolutions list, reconciliation exports, `/diagnostics`, `/topology`), gated `/demo/*` routes behind `RESOLVER_DEMO_MODE`, and required fail-closed production startup guards
  * Hardened webhook delivery against SSRF and redirect bypasses using post-DNS-resolution IP filtering, and added scrypt-stretched AES-256-GCM secret encryption with lossless key rotation
  * Supported method-scoped Fiber Biscuit bearer tokens (`FIBER_RPC_TOKEN`), request-ID tracing (`AsyncLocalStorage` + JSON line logs), Prometheus `/metrics`, per-asset inbound-liquidity checks (`FIBER_MIN_INBOUND_CKB`), and `age` post-quantum encrypted `pg_dump` backups with transactional restore tests
- Automated live Fiber `v0.10.1` validation, CI gates, and external-wallet verification:
  * Added Docker-free local Fiber management (`scripts/local-fiber.js`: `install`, `init`, `start`, `stop`, `status`, `fund`, `channel`, `setup`) and UDT channel planning/execution fixtures (`scripts/fiber-direct-channel-fixture.js`)
  * Expanded the SDK-driven live testnet E2E suite to 16 cases (including `payment-failed` confirmation via `cancel_invoice`, two-replica concurrency, fallback failover, hybrid PQ, tamper rejection, and access control), passing 16/16 on Fiber `v0.10.1` + PostgreSQL (`docs/evidence/live-fiber-run.json`)
  * Added GitHub Actions test, security audit, Docker Compose image/stack workflows, GHCR provenance publishing, and a scheduled weekly upstream Fiber RPC compatibility check (`7/7` passing on `v0.10.1`)
  * Prepared the `0.2.0` packages, `CHANGELOG.md`, `docs/releases/v0.2.0.md`, and `.github/workflows/release.yml` gated on clean-tree live E2E evidence
  * Hosted the live testnet merchant on `fiber-offers.leothatguy.me` with monitored public channels (`CkbaNode-1` and `Loavix`) and settled two live multi-hop testnet payments from an independent third-party browser WASM wallet (`@fiber-pay/react` routed via `CkbaNode-1`), recording the verified preimage/receipt transcript in `docs/evidence/outside-wallet-hosted-run.json`

### Plimsoll

- Merged the config-pinning `mint-authority` testnet deployment (`#11`, `3f360b0`) and updated the hand-built distroless keeper image on production (`660abfd`).
- Hardened the liquidation keeper (`#13`):
  * Added a conservative minimum-profit floor (`--min-profit` / `PLIMSOLL_KEEPER_MIN_PROFIT`, defaulting to `0`) so unprofitable liquidations are skipped before spending the tick budget
  * Added mempool tx-pool awareness (`get_live_cell` with and without `include_tx_pool`) to skip vaults already being spent by an in-flight transaction rather than racing
  * Expanded the keeper unit test suite from 60 to 78 passing tests
- Authored `docs/review-brief.md` (`#12`) covering reading order, design decisions, security history, testnet evidence, and known limitations for external reviewers.

### Loavix

- Upgraded the production Fiber node to `v0.10.1`, resolving channel script dependencies dynamically by `type_id`.
- Closed the seven legacy V1 channels cleanly on-chain (blocks 23,291,272 to 23,291,292) and opened three 1,000 CKB public V2 channels across Fiber's official testnet nodes (`CkbaNode-1`, `CkbaNode-2`) and the hosted Fiber Offers merchant node to bridge multi-hop testnet routing liquidity.
- Merged the standalone `fiber-node-connector` integration PR (`#3`) and retired the in-repo connector runner image.

### Upcoming CKB / Fiber Hackathon Project

- *Product concept, domain, repository name, and public endpoints remain withheld until hackathon submission; only generic CKB and Fiber Network engineering milestones are listed below.*
- Designed, built, and deployed a full-stack Fiber Network application on CKB testnet pairing Rust backend/worker services with an embedded in-browser `@nervosnetwork/fiber-js` (`v0.10.1`) WASM node.
- Ran dedicated Fiber protocol test harnesses on CKB public testnet establishing end-to-end viability of browser WASM wallets as payment receivers:
  * Verified autonomous browser node acceptance of private `one_way: true` channels opened from a native `fnn v0.10.1` node, sequential and batched 20-payment zero-fee settlement, fail-fast rejection when offline, reload persistence with immediate settlement on reopen, latency scaling across 100-500 ms simulated RTT, and cooperative on-chain L1 channel closure returning earned balances minus fees
- Built a CKB self-splitting cell transaction builder and recently-spent outpoint tracker so concurrent wallet-funding transactions avoid UTXO contention without waiting on block confirmation per transaction.
- Hardened browser-to-native Fiber channel lifecycle management across page reloads and network interruptions, including automatic WASM node boot, peer reconnection on page visibility/network resume, shutting-down and closed channel state synchronization, and verification across desktop browsers and physical mobile Safari.

### Hosting Platform

- Onboarded Fiber Offers (`fiber-offers.leothatguy.me`) and the hackathon stack onto the single-host Ansible platform as catalogued, rootless Docker Compose deployments behind TLS with Nginx `X-Request-Id` propagation, precompressed static asset delivery, and daily read-only drift checks.
- Fixed Fiber deployment roles across projects to enable channel auto-accept where required and restart `fnn` reliably on configuration changes, verified by role policy and drift fixture tests.
- Added hourly Fiber inbound-liquidity checks (`fiber:inbound-check`) integrated into host monitoring and drift validation.
- Added optional host swap configuration, cgroup memory/CPU limits, and parkable self-hosted GitHub Actions runners in isolated accounts to keep CI operational when hosted runners were temporarily locked.

### Key Learnings

- Hybrid post-quantum cryptography still requires explicit public-key validation:
    - an ML-DSA-65 public key whose polynomial vector `t1` is zero verifies forged zero-vector signatures under standard FIPS 204 verification in both pure-JS libraries and OpenSSL
    - Ed25519 small-order behavior differs across OpenSSL 3.0 and 3.5 unless strict validation is specified and tested explicitly
    - pairing Ed25519 with ML-DSA-65 and cross-checking 237 conformance vectors and ~14,000 mutations against an independent Python/OpenSSL verifier caught edge cases unit tests missed

- Live Fiber `v0.10.1` behavior diverges from typical JSON-RPC mocks in subtle operational ways:
    - `new_invoice` leaves invoices non-expiring unless `expiry` is supplied, and accepts UDT scripts outside the node's whitelist unless the resolver enforces its registry
    - `open_channel` right after `connect_peer` fails until peers exchange `Init` messages, and Biscuit auth failures return JSON-RPC error `-32999` over HTTP `200` rather than HTTP `401`
    - automated unfunded RPC compatibility workflows and live SDK-driven testnet suites catch regressions before users encounter them

- Public testnet reachability depends on connected hub selection, not just open channels:
    - newer testnet WSS bootnodes can sit in disconnected components isolated from the main 191-node `CkbaNode-1` hub graph
    - testing end to end with an independent third-party browser WASM wallet immediately exposed routing assumptions local two-node channels hide

- Concurrent CKB funding transactions cannot share a single hot wallet UTXO safely:
    - tracking recently spent outpoints in flight and pre-splitting change outputs into parallel spendable cells eliminates mempool double-spend conflicts during bursty funding

- Keepers benefit from mempool awareness and conservative profitability gates before signing transactions:
    - inspecting `get_live_cell` with `include_tx_pool` and gating execution on a lower-bound collateral profit floor avoids wasting fees on raced or underwater liquidations

### Environment

- Projects: Fiber Offers, Plimsoll, Loavix, hosting platform, and an upcoming CKB/Fiber hackathon project
- Target network: CKB testnet, Fiber `v0.10.1` (`fnn` and `@nervosnetwork/fiber-js` browser WASM)
- Stacks: Node.js (`^22.20.0 || >=24.5.0`, ESM + TypeScript), Rust, Python verifier (`cryptography` / OpenSSL), PostgreSQL 16, Redis 7, Ansible + rootless Docker + Nginx
- Verification status: Fiber Offers over 445 unit/integration tests passing (0 skipped in CI), 237 conformance vector checks, 7/7 upstream Fiber RPC compatibility checks, and 16/16 live testnet E2E cases; Plimsoll keeper at 78 tests
- Public live surfaces: `fiber-offers.leothatguy.me`, `nervosnetwork/fiber` discussion #1833, Plimsoll testnet deployment and keeper, Loavix testnet backend (hackathon URL withheld until submission)

