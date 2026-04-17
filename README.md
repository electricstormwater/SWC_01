# SWC_01

Planning-first rebuild for Storm Water Consulting's modelling platform.

This project is intended to replace ad hoc growth with a structured platform that supports:

- app administration
- hydrologic preparation
- hydrologic modelling
- later hydrodynamic modelling
- later report preparation

The current `DWR_UI` codebase remains the live reference system.
`SWC_01` is the clean-slate architecture and implementation space.

## Principles

- plan domain objects before coding workflows
- separate business/work objects from modelling objects
- treat reusable model domains as first-class platform entities
- build workspace-specific UX instead of one overloaded interface
- only reuse code from `DWR_UI` when it clearly fits the new architecture

## Initial Structure

- `docs/` planning and architecture
- `frontend/` future frontend application(s)
- `backend/` future backend services
- `infra/` deployment and environment setup
- `schemas/` shared schemas and structured object definitions
