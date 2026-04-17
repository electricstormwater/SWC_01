# Domain Model

## Core Objects

### Work Item

A top-level record representing a piece of work the business chooses to undertake.

Examples:

- client job
- internal domain build
- model maintenance
- future report update or extension

### Project

A client-facing job record.

Represents:

- commission/job number
- client context
- development proposal
- delivery status

### Property / Site

The physical development site or property footprint associated with a project.

For now this may remain embedded in the project object if that keeps the model simpler.

### Domain

A reusable spatial/model extent.

A domain can:

- contain one or more TUFLOW models
- be nested inside another domain
- contain child domains
- overlap other domains
- be reused by many projects
- be built proactively before a client project exists

### Hydrologic Analysis

Project-specific hydrologic work.

Examples:

- outlet definition
- catchment delineation
- flow path derivation
- hydrologic output generation

### Hydrodynamic Model Asset

The actual TUFLOW model package and supporting artefacts associated with a domain.

Examples:

- model files
- version metadata
- scenario metadata
- readiness/validation status

## Key Relationships

- a `Work Item` may create a `Project`
- a `Work Item` may create a `Domain`
- a `Project` may use one or more existing `Domains`
- a `Project` may create a new `Domain`
- a `Domain` may be created without any current client project
- a `Domain` may contain child `Domains`
- a `Hydrologic Analysis` belongs to a `Project`
- a `Hydrologic Analysis` may be linked to one or more `Domains`
- a `Hydrodynamic Model Asset` belongs to a `Domain`

## Initial Modelling Principle

The reusable technical asset is the `Domain`.

The client/business record is the `Project`.

The operational trigger is the `Work Item`.
