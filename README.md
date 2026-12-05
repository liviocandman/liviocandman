## Lívio Candman — Full Stack & Backend Product Engineer

Construo produtos web, APIs resilientes e automações com IA aplicada — do banco relacional e filas assíncronas à interface em produção. Atualmente aprofundando arquitetura de sistemas agênticos.

### Sistemas Públicos em Destaque

| Projeto | Problema & Decisão Arquitetural | Stack & Qualidade |
| :--- | :--- | :--- |
| **[Caderno](https://github.com/liviocandman/rss-feed-reader)** | Arquivo RSS *self-hosted* em perímetro local, coleta resiliente e UI empacotada no JAR. | Java 25, Spring Boot 4, PostgreSQL, Flyway, **ArchUnit**, **Playwright**, Docker |
| **[Scribo](https://github.com/liviocandman/scribo-whiteboard)** · [Live](https://scribowhiteboard.netlify.app) | Quadro colaborativo multiusuário em tempo real. | TypeScript, React 19, Canvas 2D, Express 5, Socket.IO, **Redis Pub/Sub**, 100 testes Vitest |
| **[Explore Space](https://github.com/liviocandman/explore-space)** · [Live](https://sse3d.vercel.app) | Simulador orbital 3D com efemérides SPICE/NASA e assistente astronômico com LLM. | Next.js 16, Three.js/R3F, **Python/FastAPI**, PostgreSQL, Upstash Redis, **Gemini 2.5 Flash** |

### Produtos em Produção & Sistemas Privados (Insurtech e Varejo)

Parte relevante da minha engenharia recente está em repositórios privados comerciais:

- **SegHub (Insurtech · CRM Multi-Workspace):** arquitetura full-stack em **Laravel 13 + React 19/Inertia**, autenticação com **Passkeys/Passport**, assistente de IA integrado via **MCP (`laravel/mcp`)** e CI com Pest, Larastan e Vitest.
- **Motor de Automação de Cotações (Insurtech):** processamento assíncrono de fluxos críticos com idempotência e auditoria em **Fastify 5, BullMQ, PostgreSQL e Redis**, coberto por testes unitários, *smoke* e E2E.
- **[CATY FIT](https://catyfit.com) (Cliente em Produção):** e-commerce *headless* em **Next.js 16 + Sanity CMS** (+280 produtos, automação com Playwright).

### Stack por Responsabilidade

- **Aplicação & APIs:** TypeScript, Node.js (Fastify/Express), React 19 / Next.js, Astro, Python (FastAPI/Django), Java 25 (Spring Boot 4), PHP 8.3 (Laravel 13)
- **Dados, Mensageria & Tempo Real:** PostgreSQL (RLS, Triggers, Flyway), Redis (Pub/Sub, cache, filas BullMQ), WebSockets (Socket.IO)
- **IA Aplicada & Integrações:** Google Gemini API, Model Context Protocol (MCP), engenharia de contexto para agentes
- **Qualidade & Entrega:** Playwright (E2E), Vitest, JUnit, ArchUnit, Pest/Larastan, Docker, GitHub Actions
