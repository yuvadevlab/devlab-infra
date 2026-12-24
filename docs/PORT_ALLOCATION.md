# Ecosystem Port Allocation Registry

Canonical port registry for all local development servers, container bindings, and services across the Yuva DevLab ecosystem.

---

## 1. Port Allocation Strategy

To avoid collisions during parallel local development and multi-container environments:
- **`3000 – 3099`**: Web Frontend Applications (Next.js / Vite)
- **`4000 – 4099`**: Core Backend APIs (NestJS / Node.js)
- **`6000 – 6099`**: Storybook & Interactive Component Showcases
- **`8000 – 8099`**: AI Gateways & Python Quantitative Compute Services

---

## 2. Authoritative Allocation Table

| Port | Service Name | Repository | Runtime | Archetype |
| :--- | :--- | :--- | :--- | :--- |
| **`3000`** | `devlab-portal-web` | `devlab-portal` | Node 24 | Web Frontend |
| **`3001`** | `finai-web` | `fin-ai` | Node 24 | Web Frontend |
| **`3002`** | `devlab-ai-studio-web` | `devlab-ai-studio` | Node 24 | Web Frontend |
| **`3003`** | `quant-ai-web` | `quant-ai` | Node 24 | Web Frontend |
| **`3030`** | `ui-docs` | `devlab-shared` | Node 24 | Web Frontend |
| **`4000`** | `devlab-portal-api` | `devlab-portal` | Node 24 | HTTP API |
| **`4001`** | `finai-api` | `fin-ai` | Node 24 | HTTP API |
| **`4002`** | `devlab-ai-studio-api` | `devlab-ai-studio` | Node 24 | HTTP API |
| **`4003`** | `quant-ai-api` | `quant-ai` | Node 24 | HTTP API |
| **`6005`** | `ui-storybook` | `devlab-shared` | Node 24 | Web Frontend |
| **`8002`** | `devlab-ai-studio-gateway` | `devlab-ai-studio` | Node 24 | WebSocket / SSE Gateway |
| **`8003`** | `quant-ai-engine` | `quant-ai` | Python 3.12 | HTTP API / Compute Engine |

---

## 3. Next Available Ports

- **Web Frontend:** `:3004`
- **Core Backend API:** `:4004`
- **Gateway / Python Engine:** `:8004`

---

## 4. Invariant Rule

Before creating any new service or modifying local development server configuration, check this file and `catalog/services.yaml` to claim the next unallocated port number in the corresponding range.
