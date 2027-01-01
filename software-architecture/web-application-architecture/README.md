# Web Application Architecture

This is a sequential learning roadmap for understanding browser-based applications from an architecture and integration perspective, not a frontend framework tutorial.

| Module | Scope | Status |
| --- | --- | --- |
| [Foundations](01-foundations/README.md) | Browser runtime, document/script entry points, ES Modules, SPA/MPA, events, application initialization, composition root and dependency injection. | Documented foundation; some browser lifecycle and initialization topics remain to revise. |
| [Frontend–Backend Integration](02-frontend-backend-integration/README.md) | HTTP requests/responses, API adapters, centralized HTTP clients, asynchronous communication, serialization, content negotiation, contracts, mapping, OpenAPI and compatibility. | Completed — ten foundational chapters documented. |
| [State and Navigation](03-state-and-navigation/README.md) | Client state vs server state, state management, synchronization, browser memory and storage, cookies, session/local storage, routing and navigation. | Planned — not yet studied as a dedicated module. |
| [Security](04-security/README.md) | Authentication, authorization, sessions, cookies, tokens, same-origin policy, CORS, XSS, CSRF and secure client/server boundaries. | Planned — not yet studied as a dedicated module. |
| [Resilience and Performance](05-resilience-and-performance/README.md) | Error handling, timeouts, retries and backoff, idempotency, caching, invalidation, data freshness, lazy loading and performance trade-offs. | Planned — not yet studied as a dedicated module. |
| [Testing and Observability](06-testing-and-observability/README.md) | Unit, integration, contract and end-to-end tests; browser debugging, structured logging, monitoring and error reporting. | Planned — not yet studied as a dedicated module. |
| [Rendering and UI Architecture](07-rendering-and-ui-architecture/README.md) | CSR, SSR, SSG, hydration, reusable components, design systems and accessibility (WCAG). | Planned — awareness-level study. |
| [Build and Deployment](08-build-and-deployment/README.md) | Bundling, build tools, configuration, environment-specific settings, feature flags, CDN and static hosting. | Planned — not yet studied as a dedicated module. |

## Learning method

1. Discuss one concept using simple, technology-independent examples.
2. Connect it to architectural responsibilities and design principles.
3. Confirm understanding; ask whether to document the concept.
4. Document the material using small chapters and interview revision questions.
5. Obtain confirmation before moving to the next concept.

Last completed module: [Frontend–Backend Integration](02-frontend-backend-integration/README.md). [2-Minute Recap](02-frontend-backend-integration/00-quick-recap.md). The next learning module has not yet been selected.

General networking belongs under system design; general design principles and patterns belong under software engineering. This section explains their application to web architecture rather than duplicating entire foundational chapters.

[Software Architecture](../README.md)
