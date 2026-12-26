# Realtech Fab ERP

> **Portfolio case study** · Windows desktop business software · C# / WPF

An ongoing ERP project for aluminium fabrication workflows. The goal is to replace disconnected spreadsheets and manual records with a cohesive desktop experience for day-to-day business operations.

## Project at a glance

| Area | Implementation |
| :--- | :--- |
| Desktop application | C# and Windows Presentation Foundation (WPF) |
| Supporting surfaces | Separate administration, viewer and mobile components |
| Data layer | SQL migrations and Supabase integration |
| Distribution | Windows executable and installer build workflow |
| Quality | Dedicated test projects and implementation in active development |

## Implemented areas (source reviewed)

| Workflow | Examples |
| :--- | :--- |
| Accounting | Purchase and credit bills, invoices, journals, vouchers, ledgers, trial balance, reconciliation |
| Fabrication projects | Measured estimates, quotations, indents, deliveries, workshop job sheets, project expenses |
| Operations | Master material catalogue, search, attendance, overtime, payroll, advances, opportunities pipeline |
| Documents | Printable PDF business documents |
| Resilience | Local offline store and queue, synchronization recovery, access-control logic |

The codebase includes tests for accounting, numbering, printable output, offline handling, process locking and package integrity. Those tests have not been run as part of this portfolio review; deployment, performance and statutory compliance are not asserted.

## Example workflow (fictional data)

A fabrication team records a supplier bill, links the expense to a sample project, prepares an estimate and workshop sheet, and queues a local draft if the network is unavailable.

## Design priorities

- Organize everyday fabrication workflows in a single application, with inventory, purchasing, quotations and reporting as core product goals.
- Provide clear, readable business interfaces and reliable entry workflows.
- Keep business records and client-specific configuration separate from anything distributed as a public portfolio.
- Design for maintainability as the application and supporting surfaces evolve.

## Publication status

This repository is a **case study**, not a downloadable production ERP or an open-source release. The original installation package and customer-specific source are not included. A standalone demonstration will need its own sample data, configuration and security review before it can be distributed.

No customer records, authentication credentials, private endpoints, API tokens, configuration files, or proprietary production assets are included here.

---

Built and documented by [Mohd Faizan](https://github.com/mohdfaizaan) · Independent developer
