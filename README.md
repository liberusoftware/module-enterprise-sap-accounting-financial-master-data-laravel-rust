# Liberu Accounting Financial Master Data — Laravel Rust

> The authoritative package boundary for accounting counterparties and setup data. It owns customer/supplier parties, catalog items and services, tax profiles, payment terms, addresses, bank-detail references, lifecycle state, and scoped duplicate detection. It never imports the host application's `App\\` models.

[Product reference](https://github.com/liberusoftware/project-enterprise-sap-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the planned Rust module for the **Enterprise SAP Laravel** product. It is intended to provide a reusable Rust capability crate in the product workspace, with a clear public boundary that can be composed by the product host and reused without depending on host-specific implementation details.

## Planned capability scope

- The authoritative package boundary for accounting counterparties and setup data. It owns customer/supplier parties, catalog items and services, tax profiles, payment terms, addresses, bank-detail references, lifecycle state, and scoped duplicate detection. It never imports the host application's `App\\` models.

## Integration direction

- Keep domain rules, validation, and capability-specific persistence within this module.
- Expose explicit actions, queries, policies, and integration contracts for the host application.
- Keep tenant and actor context explicit across requests, jobs, and persistence operations.
- Add migrations, API routes, and web delivery only where this capability requires them.
- Keep optional API behavior aligned with Liberu's shared API contract and avoid coupling the module to a particular presentation layer.

## Repository status

This is a public module skeleton. It currently documents the intended capability boundary; implementation code, migrations, tests, and CI have not yet been added. The listed scope describes planned behavior, not shipped functionality.

## Related projects

- [Product application reference](https://github.com/liberusoftware/project-enterprise-sap-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
