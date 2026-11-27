---
name: compliant-web-data-extraction
description: Design maintainable web data collection with browser automation, parsing, retries, export formats, and explicit respect for site policies and access boundaries.
metadata:
  author: Bayazid Habib Siddikee
  category: Automation / Data Engineering
  source_projects: "Tools: Python, httpx, Playwright, Scrapling, Parsel, SQLite, Redis. Source project: Web-Scrapper."
  status: "portfolio skill; adapt and validate per project"
---

# Compliant Web Data Extraction

## Purpose
Collect permitted public web information reliably and transform it into structured datasets or research notes.

## Use when
A workflow needs repeatable page retrieval, browser rendering, structured extraction, screenshots, or multi-format exports.

## Inputs
Target URLs, permission basis, site terms, robots guidance, fields to extract, request budget, and output format.

## Workflow
1. Confirm that collection is permitted and identify rate limits and prohibited content.
2. Prefer documented APIs or feeds when available.
3. Use ordinary HTTP retrieval for static pages and a browser only when rendering requires it.
4. Parse semantic structure and validate extracted fields rather than relying on fragile selectors alone.
5. Add timeouts, bounded retries, exponential backoff, deduplication, and request pacing.
6. Validate URLs and block private, loopback, link-local, and metadata-service destinations to reduce SSRF risk.
7. Export normalized records with source URL and retrieval timestamp.
8. Monitor error rates and stop when access is denied or a challenge indicates the site does not permit automated access.

## Deliverables
Crawler plan, extraction schema, reusable parser, export pipeline, and operational limits.

## Validation
Test malformed pages, duplicate records, transient failures, URL edge cases, and rate-limit responses.

## Guardrails
Do not bypass authentication, paywalls, CAPTCHAs, access controls, or explicit anti-automation restrictions. Do not harvest personal data or overload a site.

## Source project
Web-Scrapper.
