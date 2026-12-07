# Technical Overview

## Purpose

This document summarises the technical areas involved in the Ghost Clothing e-commerce website for portfolio review. It describes the implementation at a feature level; it is not a substitute for source-code inspection.

## Application areas

1. **Customer accounts** — registration, login, email verification and password-reset code flows.
2. **Shopping workflow** — guest checkout, cart and checkout functionality.
3. **Payments** — PayFast integration.
4. **Store administration** — product management, including sizes and colours.
5. **Communications** — SMTP-based welcome email and customer-support contact paths.
6. **Customer support** — server-side AI API integration with WhatsApp and telephone fallback.
7. **Operations** — scheduled cron task and server configuration/hardening.

## Technology

- PHP 8.3
- MySQL
- HTML, CSS and JavaScript
- PayFast
- SMTP
- Server-side AI API integration

## Portfolio boundaries

This repository intentionally contains documentation only. The production application's source code, live database, customer data, credentials and private business configuration are not included.

The feature descriptions in this document are based on the developer's project account. Detailed implementation claims, code samples, architecture diagrams and local setup instructions should only be added after the relevant source material has been reviewed and sanitised.

## Evidence to add

- Approved storefront screenshots
- Redacted product-management screenshots
- Redacted checkout/payment-flow screenshots
- A high-level architecture diagram, if it can be documented accurately
