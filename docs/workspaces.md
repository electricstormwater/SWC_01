# Workspaces

## App Admin

Purpose:

- manage users
- manage roles and permissions
- manage system settings
- inspect logs and platform health

Primary objects:

- users
- roles
- workspace access
- platform settings

## Hydrologic Preparation

Purpose:

- manage datasets
- manage DEMs
- run hydrologic preparation workflows
- perform QA on prep outputs
- support domain creation and maintenance

Primary objects:

- domains
- datasets
- DEMs
- hydrologic preparation artefacts

Likely reused from DWR_UI:

- Datasets
- DEMs
- DEM Tools
- Cat_Delin / Cat_Delin2 concepts
- map overlays and QA views

## Hydrologic Modelling

Purpose:

- create or open projects
- search/select properties or sites
- attach projects to existing domains
- select the domain before hydrologic analysis proceeds
- define outlets
- generate catchments and hydrologic outputs

Primary objects:

- projects
- properties/sites
- domains
- hydrologic analyses

Expected sequence:

1. open or create project
2. confirm property/site
3. select or confirm domain
4. determine whether domain hydrology can be reused
5. define outlets if required
6. run or reuse hydrologic outputs

## Later Workspaces

### Hydrodynamic Modelling

Purpose:

- attach project analyses to the relevant TUFLOW model domain
- configure hydrodynamic runs
- review and manage hydrodynamic results

### Report Preparation

Purpose:

- gather approved outputs
- assemble report-ready content
- track deliverables
