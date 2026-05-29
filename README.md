# AflaDesk
> Stop losing $200k grain loads to rejected aflatoxin tests you could have caught three silos ago

AflaDesk automates the entire aflatoxin and mycotoxin testing workflow at country grain elevators — from sample intake through lab result ingestion, USDA grade calculation, and FDA-compliant rejection documentation. When a load fails, it doesn't wait for three people to argue in a doorway: it generates the rejection notice, flags the grower account, routes the load to alternative disposition, and triggers any basis contract holds automatically. Grain elevators have been running on software from 2003 and that ends now.

## Features
- Automated sample intake queue with chain-of-custody tracking from pit to lab
- Ingests lab results from 14 certified mycotoxin testing instruments with sub-second parse times
- Full USDA grade calculation engine with official factor tables baked in — no spreadsheets
- FDA audit trail generation on every rejected load, exportable in 21 CFR Part 11 format
- Native basis contract hold triggers wired directly to grower account ledgers. No manual step.

## Supported Integrations
Neogen Acumedia ROSA, Romer Labs AgraStrip, GIPSA Official Grain Inspection API, AgriEdge Excelsior, FarmLogs, Bushel Farm, Proagrica, DTN ProphetX, NeuroGrade Cloud, VaultBase Compliance Ledger, Salesforce Agribusiness, QuickBooks Enterprise

## Architecture
AflaDesk is built as a set of focused microservices — intake, lab-sync, grade-engine, and disposition-router — communicating over an internal event bus with guaranteed delivery. All transactional load data lives in MongoDB because the document model maps cleanly onto the chaotic reality of how grain tickets actually look in the field. Redis handles long-term audit log storage since retrieval patterns are read-heavy and regulators don't like waiting. The grade engine runs as a pure stateless function that can be invoked in under 40ms, which matters when you have a line of semis backed up to the highway.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.