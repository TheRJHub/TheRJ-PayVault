# TheRJ-PayVault

[![CI](https://github.com/TheRJHub/TheRJ-PayVault/actions/workflows/ci.yml/badge.svg)](https://github.com/TheRJHub/TheRJ-PayVault/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/TheRJHub/TheRJ-PayVault)

**Offline UPI-style payments that hop across a phone mesh and settle exactly once, protected end-to-end with RSA-OAEP + AES-256-GCM.**

A sender with no internet signs and encrypts a payment. Nearby phones relay the packet without being able to read or change it. When any phone gets connectivity, it uploads the packet, and the Spring Boot backend settles it once, even if several phones deliver it at the same moment.

## Demo

<!-- Uncomment once docs/demo.gif is recorded:
![PayVault demo: inject → gossip ×2 → flush bridges](docs/demo.gif)
-->

Open the dashboard ([run locally](#run-locally) or in Codespaces) and click **Inject into Mesh → Run Gossip Round ×2 → Bridges Upload to Backend**. You'll see the packet spread across the virtual phones, then the balances and the ledger update exactly once.

## Features

- **End-to-end encrypted packets.** Hybrid RSA-OAEP + AES-256-GCM. Relays see only ciphertext, and any tampering fails the GCM tag check.
- **Exactly-once settlement.** An atomic claim on the SHA-256 of the ciphertext drops duplicates before any decryption. A unique DB index is the second line of defence.
- **Replay protection.** A nonce and a signed timestamp inside the encrypted payload; stale packets are rejected.
- **Transactional ledger.** Debit, credit and ledger insert happen in one `@Transactional` call, with optimistic locking on accounts.
- **Mesh simulator + live dashboard.** Virtual phones gossip packets with a TTL; a bridge node uploads them to the backend.
- **Concurrency test.** Three threads deliver the same packet at once; the test asserts exactly one settlement.

## Tech stack

Java 17 · Spring Boot 3.3 · Spring Data JPA · H2 · Thymeleaf · JUnit 5 · Maven Wrapper · GitHub Actions

## Run locally

Requires **JDK 17+**. No database or Maven install needed.

```bash
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

Open **http://localhost:8080** and use the dashboard buttons in order: Inject → Gossip → Gossip → Flush Bridges.

Or open it in **GitHub Codespaces** with the badge above and run the same command.

## Tests

```bash
./mvnw test
```

The key test is `IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`. Tests also cover the encryption round trip and rejection of tampered ciphertext.

## How it works

```
Sender (offline) ──encrypt──▶ MeshPacket ──gossip──▶ relays ──▶ bridge (gets 4G)
                                                                   │ POST /api/bridge/ingest
                                                                   ▼
                hash ciphertext → claim hash (exactly once) → decrypt + verify → freshness check → settle
```

Full design, API reference, file walkthrough and threat model: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**. Known limits of the concept: [Limitations](docs/ARCHITECTURE.md#limitations).

## Roadmap

- [ ] Replace the in-memory idempotency map with Redis (`SET NX EX`)
- [ ] PostgreSQL instead of H2, with Flyway migrations
- [ ] Load the RSA private key from a KMS / Vault instead of generating it at startup
- [ ] Authenticate bridge nodes (mTLS or signed node certificates) and rate-limit ingestion
- [ ] Android client that builds packets on-device and relays them over BLE
- [ ] Docker image and a hosted demo

## License

[MIT](LICENSE)
