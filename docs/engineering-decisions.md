# Engineering decisions

## Structured intent over unstructured recommendations

Combine deterministic extraction and structured language-model output to retain explicit user requirements while interpreting natural-language queries. The objective is a reusable search process across supported catalog categories.

## Catalog-grounded recommendations

Retrieve product data and validate available prices, currencies and requirements before ranking. Missing or incomplete catalog information should be handled explicitly rather than replaced by invented product claims.

## Context-aware follow-ups

Preserve session context to support refinements without requiring users to repeat every constraint. Session persistence and request protection serve different purposes.

## Controlled access and graceful failure

Input checks, request limits and restricted demonstration access reduce exposure to misuse. Empty results and upstream errors have fallback handling. The existence of these controls does not establish complete security coverage.

[Return to showcase](../README.md)
