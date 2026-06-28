# FX Rate Aggregator Platform

`fx-platform` is a production-grade foreign exchange rate aggregation system that pulls real-time FX rates from multiple liquidity providers, normalizes data, and serves them via REST, gRPC, and WebSocket. It's built as a Java Spring Boot monorepo with Kafka for event streaming, Redis for caching and Pub/Sub, and PostgreSQL (TimescaleDB) for 1-hour rolling rate history. The system aggregates 65+ currency pairs using TWAP calculation, outlier detection, and confidence scoring, with a React dashboard for real-time monitoring. Supports both real data (Frankfurter API) and realistic mock adapters (Reuters, Bloomberg, Bank Feed) for development and testing.

## Quick Start

See [docker-compose.yml](docker-compose.yml) for local development setup. See [prompt.md](prompt.md) for full architecture and implementation details.

## Modules

- `fx-common`: Shared DTOs and constants
- `fx-ingestion-service`: Data adapter layer
- `fx-aggregation-service`: Rate aggregation and windowing
- `fx-rate-api`: REST, gRPC, and WebSocket APIs
- `fx-rate-dashboard`: React monitoring dashboard
