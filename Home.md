# API Gateway (.NET / Ocelot) — Wiki

Welcome to the documentation of the **API Gateway** proof of concept built with ASP.NET Core and [Ocelot](https://github.com/ThreeMammals/Ocelot).

This POC was developed and run on **Google App Engine (Flexible)** while working as a **Software Architect at [Grupo Prominente](https://grupoprominente.com/) (UNX Digital)** for the client **[Apex America](https://apexamerica.com/)**. It demonstrates how a single **API Gateway** can act as the central entry point of a platform, handle authentication, and route traffic to internal microservices running on a private network.

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph External [External / Internet]
        C1[External client]
        C2[Authenticated user]
    end

    subgraph GCP [Google Cloud Platform]
        IAP{{Google IAP / OIDC}}
        GW[API Gateway<br/>Ocelot .NET]

        subgraph Private [Private network / VPC]
            SVC[Notification service]
            AUTH[Authentication service]
            MS[Other microservices]
        end
    end

    C1 --> IAP
    C2 --> IAP
    IAP -->|validated token| GW
    GW --> AUTH
    GW --> SVC
    GW --> MS
```

### Key idea

- The gateway is the **only** service reachable from the internet for the platform's public surface.
- Internal microservices sit on a **private network** (GCP VPC) and are never exposed directly.
- In production this setup also **improved the latency** of requests made against the downstream microservices.

---

## How it works

1. A request arrives at the gateway under the `/gateway` path base (external or from an authenticated user).
2. The gateway relies on **JWT bearer authentication** (OIDC tokens validated through Google IAP infrastructure in GCP).
3. **Ocelot** matches the request against the `Routes` defined in `ocelot.{Environment}.json`.
4. The gateway proxies the request to the matching **downstream microservice** on the private network.
5. Each environment (dev / local / testing / production) can declare different downstream endpoints.

### Routing example

| Upstream (public) | Downstream (private) |
|-------------------|----------------------|
| `POST /api/auth` | Authentication service |
| `POST /api/EmailNotification` | Notification service |
| `GET /api/test` | Test / smoke-service |

---

## Configuration

Routes are declared **per environment**:

| File | Purpose |
|------|---------|
| `ocelot.json` | Default / example routes |
| `ocelot.Development.json` | Local development |
| `ocelot.Local.json` | Local sandbox |
| `ocelot.Testing.json` | QA / testing |
| `ocelot.Production.json` | Production (private VPC) |

A route maps an upstream path to a downstream host and path:

```json
{
  "UpstreamPathTemplate": "/api/EmailNotification",
  "UpstreamHttpMethod": [ "Post" ],
  "DownstreamScheme": "https",
  "DownstreamHostAndPorts": [{ "Host": "<downstream-service>" }],
  "DownstreamPathTemplate": "/api/EmailNotification"
}
```

---

## Running Locally

```bash
# Build (requires .NET 10 SDK)
dotnet build apex-apigateway-ocelot.sln -c Release

# Run
dotnet run --project apex-apigateway-ocelot
```

The gateway listens on `http://localhost:5000` and serves under `/gateway`.

> When testing locally, set `DownstreamHostAndPorts` on the routes you care about to a local endpoint, since the committed per-environment routes point to the client's sandbox/GCP services.

---

## Deployment (GCP)

`app.yaml` deploys the gateway to **Google App Engine Flexible** in **Production** mode:

- `ASPNETCORE_ENVIRONMENT: Production`
- Binds to the private production VPC (`gcp-apps-prod-vpc`)
- Non-prod networks are provided as commented-out templates

```bash
gcloud app deploy app.yaml
```

---

## Migration

The original source targeted **.NET Core 3.1** (Ocelot 16 / JwtBearer 3.1), which reached end of life. This repository migrates it to **.NET 10**:

- `netcoreapp3.1` → `net10.0`
- Ocelot `16.0.1` → `25.0.0`
- JwtBearer `3.1.20` → `10.0.3`

**Removed:** `MMLib.SwaggerForOcelot` — its Swashbuckle 10.x integration cannot construct `SwaggerGenerator` on .NET 10 and blocked startup. The Ocelot routing and JWT auth remain the core of the gateway.

---

**Attribution:** the idea and business context of this project belong to the client engagement — they are not the author's. It was produced while working as a Software Architect at **Grupo Prominente (UNX Digital)** for **Apex America** and is published under the [MIT License](https://github.com/Patricio-Montes/api-gateway-net/blob/main/LICENSE) for demonstration and educational purposes only.
