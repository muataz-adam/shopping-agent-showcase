# Capabilities and limitations

## Implemented according to the development dossier and portfolio case study

- Arabic and English requests, structured intent extraction, search planning and catalog retrieval.
- Product and price checks, budget/currency handling and adaptive ranking.
- Persistent session context, follow-up handling and fallback responses.
- Request protection and Saudi-market preference/filtering logic.

## Reported development evidence

The November 30, 2026 dossier reports successful core search against the deployed workflow, successful production build and TypeScript checks, and an HTTP 403 response to an unauthenticated webhook request. These checks are historical and were not independently reproduced for this showcase. Some demo, quota, concurrency and emergency-control integration checks were deferred.

## Limitations and remaining work

- Public search access is restricted. The interface image is a preview only.
- Saudi-market filtering is implemented, but documented provider tests did not retrieve qualifying Saudi offers. Direct Saudi retailer integrations and authorized feed access are not confirmed.
- Broader catalog integration, comparison polish and final QA remain ongoing.
- No independently validated performance, accuracy, usage, revenue or savings metrics are available for publication.

The showcase does not contain a runnable application, original workflows or private demonstration credentials.

[Return to showcase](../README.md)
