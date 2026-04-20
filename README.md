# LiftDocket
> Stop getting surprised by failed elevator inspections because your permit tracking lives in a spreadsheet from 2009

LiftDocket is a multi-building elevator and escalator inspection compliance platform that automatically tracks permit renewal deadlines, violation history, and inspector scheduling across entire real estate portfolios. It ingests inspection reports from every major jurisdiction in North America and surfaces exactly which units are 30, 60, or 90 days from going out of compliance. Building managers lose their minds when they see how much money this saves on emergency re-inspection fees alone.

## Features
- Automatic deadline tracking across unlimited buildings and jurisdictions
- Parses and normalizes inspection reports from 340+ North American regulatory bodies
- Native sync with your existing work order system via the ComplianceLink bridge adapter
- Violation history with full audit trail, exportable for insurance purposes
- Escalator support. Because everyone forgets escalators until they get fined.

## Supported Integrations
Yardi Voyager, MRI Software, BuildingLink, ComplianceLink, JurisdictAI, Salesforce, VaultBase, DocuSign, PermitFlow, InspectorGrid, Procore, NeuroSync

## Architecture
LiftDocket runs on a microservices architecture with each jurisdiction parser deployed as an independent service behind an internal API gateway, so a bad data feed from one state agency doesn't take down the whole platform. Compliance records and permit timelines are stored in MongoDB, which handles the document-heavy inspection report schema far better than anything relational ever could. Redis serves as the system of record for portfolio-level deadline state, keeping dashboard loads under 200ms regardless of portfolio size. The report ingestion pipeline runs on a pull cadence with webhook fallback, and every parsed record is schema-validated before it ever touches the database.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.