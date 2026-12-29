# Ecosystem Port Allocation Registry

Canonical port registry for all local development servers, container bindings, and services across the Yuva DevLab ecosystem.

---

## 1. Slot-Based Allocation Formula

Every app/service is assigned a two-digit **slot (`XX`)** so all four port bands align automatically:

- **`30XX`**: Web Frontend Applications & Documentation Sites (Next.js / Vite)
- **`40XX`**: Core Backend APIs (NestJS / Node.js)
- **`60XX`**: Storybook & Isolated Component Showcases
- **`80XX`**: Standalone Services (e.g. AI Gateways, Compute Engines)

---

## 2. Authoritative Allocation Table

| Slot | Repository | Web / Docs (`30XX`) | API (`40XX`) | Storybook (`60XX`) | Service (`80XX`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`00`** | `yuvaraj-portfolio` *(standalone)* | **`:3000`** | — | **`:6000`** | — |
| **`01`** | `devlab-portal` | **`:3001`** | **`:4001`** | **`:6001`** | — |
| **`02`** | `devlab-ai-studio` | **`:3002`** | **`:4002`** | **`:6002`** | **`:8002`** (`ai-gateway`) |
| **`03`** | `fin-ai` | **`:3003`** | **`:4003`** | **`:6003`** | — |
| **`04`** | `quant-ai` | **`:3004`** | **`:4004`** | **`:6004`** | **`:8004`** (`quant-engine`) |
| **`50`** | `devlab-shared` *(tooling)* | **`:3050`** (`ui-docs`) | — | **`:6050`** (`ui-storybook`) | — |

---

## 3. Next Available App Slot

- **Slot `05`:** Web `:3005` · API `:4005` · Storybook `:6005` · Service `:8005`

---

## 4. Invariant Rule

Before creating any new service or modifying local development server configuration, check this file and `catalog/services.yaml` to claim the next unallocated slot number (`XX`).
