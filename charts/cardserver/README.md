# CardServer Helm Chart

This Helm chart deploys the **CardServer** suite of microservices using the [BJW-S app-template / common helm template library](https://bjw-s-labs.github.io/helm-charts/).

## Overview

The suite consists of the following components:

| Component | Description | Port | Probes |
|---|---|---|---|
| `aiplayer` | AI Bot Player daemon consuming game moves via Redis | N/A (worker) | N/A |
| `cdc-publisher-service` | Couchbase Change Data Capture (CDC) publisher to Redis | N/A (worker) | N/A |
| `domain-command-service` | Reactive command service for mutations and gameplay events | 8081 | Liveness, Readiness, Startup (/actuator/health) |
| `domain-query-service` | Reactive query service for game status, users, and booms | 8080 | Liveness, Readiness, Startup (/actuator/health) |
| `gameengine` | Core game rules and engine daemon | N/A (worker) | N/A |
| `sse-stream-service` | Server-Sent Events (SSE) streaming service for live game updates | 8082 | Liveness, Readiness, Startup (/actuator/health) |

## Dependencies

- **BJW-S Common Chart** (`v5.4.0`): The base library that powers resource generation.
- **Redis**: Shared messaging and cache backend.
- **Couchbase**: Document database for user and game data.
- **OpenID Connect / Keycloak**: Identity and access management provider.

## Installing the Chart

```bash
# Build chart dependencies if necessary
helm dependency build charts/cardserver

# Install the chart with a release name
helm install cardserver ./charts/cardserver
```

## Configuration

The `values.yaml` file exposes configuration options for the suite:

### Shared Configuration (`configMaps.config`)

| Key | Description | Default |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | Active Spring Boot profile | `production` |
| `REDIS_HOST` | Hostname of the Redis instance | `redis` |
| `REDIS_PORT` | Port of the Redis instance | `6379` |
| `COUCHBASE_HOST` | Couchbase connection host/DNS name | `couchbase-main.couchbase.svc.cluster.local.` |
| `COUCHBASE_BUCKETNAME` | Couchbase bucket name | `cardserver` |
| `AUTH_ISSUER_URI` | OpenID Connect issuer URL | `https://auth.odee.net/realms/cardserver` |
| `AUTH_JWK_SET_URI` | OpenID Connect JWK set URL | `https://auth.odee.net/realms/cardserver/protocol/openid-connect/certs` |

### Shared Secrets (`secrets.credentials`)

| Key | Description | Default |
|---|---|---|
| `COUCHBASE_USERNAME` | Couchbase credentials username | `cardserver` |
| `COUCHBASE_PASSWORD` | Couchbase credentials password | `cardserver` |

### Ingress

Ingress can be enabled and customized via `ingress.main.enabled: true` in `values.yaml`.
