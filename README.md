<div align="center">

# Rodeus Labs

**Independent risk monitoring for on-chain lending.**

[rodeuslabs.com](https://rodeuslabs.com)

</div>

Rodeus monitors configured Kamino RWA lending markets on Solana and makes data freshness, validation coverage, oracle availability, position risk, and liquidation evidence visible.

## Public repositories

- [`rodeus-app`](https://github.com/rodeus-labs/rodeus-app) — web monitoring interface
- [`rodeus-api`](https://github.com/rodeus-labs/rodeus-api) — on-chain monitoring engine and HTTP API
- [`rodeus-sdk`](https://github.com/rodeus-labs/rodeus-sdk) — typed client for public monitoring endpoints

## Current status

- Ten configured Kamino RWA markets are monitored.
- Validation is partial and expands only when eligible live-debt samples exist.
- Unknown values remain unknown; unavailable oracle mappings and historical gaps are disclosed.
- Auction and capital-layer concepts are research directions, not live products.

Rodeus Labs is independent and is not endorsed by or affiliated with Kamino Finance. Data may be delayed, incomplete, or unavailable and is not financial advice.
