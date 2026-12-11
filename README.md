![Shopping Agent — professional portfolio](assets/shopping-agent-banner.png)

# Shopping Agent | مساعد التسوق الذكي

**Academic AI engineering project · Project Lead & Sole Developer: Muataz Adam Fallatah**

[Portfolio case study](https://www.muatazfallatah.sa/en/projects/shopping-agent) · [LinkedIn](https://www.linkedin.com/in/muataz-fallatah)

## Overview

Shopping Agent is a bilingual product discovery assistant that translates Arabic and English natural-language requests into structured catalog searches. It helps users identify products matching their specifications, preferences and budgets, using retrieved product data rather than relying on generated product claims alone.

The functional core has been implemented and deployed. Public search access is restricted, and broader authorized Saudi catalog coverage remains unfinished. This repository is a documentation-only engineering showcase, not a runnable application or unrestricted live demo.

## My contribution

I led and independently implemented the project's software and AI engineering work, including the Next.js interface, n8n orchestration, language model integration, retrieval, validation, ranking, session management and request protection.

## Selected implemented capabilities

| Component | Engineering contribution |
| --- | --- |
| Universal intent intelligence | Extract categories, brands, specifications and budgets across supported product categories. |
| Search planning | Convert structured requirements into catalog search plans. |
| Product and price integrity | Check available prices, currencies and product requirements. |
| Adaptive retrieval and ranking | Retrieve and order catalog results by relevance. |
| Conversation context | Preserve search context for follow-up requests. |
| Security and fallback | Validate inputs, limit requests and handle incomplete data or failed searches. |

## Architecture at a glance

![Conceptual shopping agent architecture](assets/architecture.svg)

This diagram describes public-facing functional responsibilities, not the actual deployment topology or workflow configuration. See [Architecture overview](docs/architecture-overview.md).

## Interface preview

![Arabic interface preview](assets/interface-preview.webp)

Existing portfolio screenshot of the Arabic landing interface. It is not evidence of a successful live product search or unrestricted access.

## Technology stack

| Layer | Technologies used |
| --- | --- |
| Web interface | Next.js, React, TypeScript |
| AI and orchestration | Groq, n8n, REST APIs, Webhooks |
| Catalog and state | Channel3, n8n Data Tables, Upstash Redis |
| Deployment and development | Vercel, Hugging Face Spaces, Git, GitHub |

## Evidence and status

The project development dossier reports a successful core search test against the deployed workflow, a passing Next.js production build and TypeScript check after a development patch, and rejection of an unauthenticated webhook request. These are reported development checks, not independent security certification or a comprehensive evaluation.

Saudi-market filtering is implemented, but qualifying Saudi offers were not returned in the documented provider tests. Authorized local catalog expansion, further comparison refinements and final QA remain open. No verified accuracy, latency, usage or commercial metrics are claimed.

## Documentation

- [Project overview](docs/project-overview.md)
- [Architecture overview](docs/architecture-overview.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Capabilities and limitations](docs/capabilities-and-limitations.md)
- [Publication and ownership notice](NOTICE.md)

## Publication boundaries

Only selected documentation and public-facing visual material are included. Source code, workflow exports, prompts, ranking implementation, private endpoint details, credentials and demonstration access information are excluded. No open-source license is granted by this repository. Academic and third-party rights remain applicable.
