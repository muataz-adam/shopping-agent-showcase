# Architecture overview

![Conceptual architecture](../assets/architecture.svg)

## Functional responsibilities

| Layer | Responsibility |
| --- | --- |
| Web application | Collect bilingual requests and present results. |
| Workflow orchestration | Coordinate intent understanding and search planning. |
| Catalog retrieval | Obtain candidate product information through Channel3. |
| Validation and ranking | Check available data against requirements and prioritize relevant candidates. |
| Response and context | Generate a structured response and retain context for follow-up requests. |

Next.js and n8n coordinate the application flow. Groq supports language processing. n8n Data Tables support persistent session context; Upstash Redis supports request protection. These roles are distinct.

The diagram deliberately excludes infrastructure topology, private routes, exact workflow ordering, security configuration, prompts and ranking internals. It does not imply additional retailer integrations.

[Return to showcase](../README.md)
