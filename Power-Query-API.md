# Setup

To install the custom connector:

1. Download the `CloudCompli.mez` file from the latest [release](https://github.com/cloudcompli/power-bi-adk/releases).
2. Place this file in `Documents\Power BI Desktop\Custom Connectors`.
3. Restart PowerBI if it's already open.

# Connection Configuration

The first step is to define a connection query object. The `Instance` is the URL of your instance, ignoring `https://` and not including anything after the `/`. For example, if your dashboard is located at `https://example.compli.cloud/dashboard`, then your instance would be `example.compli.cloud`. The `Token` is a token for your API Client as configured in `Admin > App Settings > API Clients`.

#### Query: `Connection`
```
= [
    Instance="INSTANCE.compli.cloud",
    Token="TOKEN"
]
```

Once you have set this up, you will then use it to call CloudCompli library functions like:

#### Query: `Constituents`
```
CloudCompli.GetConstituents(Connection)
```

By convention, all CloudCompli Query Builder API functions accept a first parameter of `Connection`.

# API Functions

## General

#### `CloudCompli.GetBmps(Connection)`

#### `CloudCompli.GetBmpsTable(Connection)`

#### `CloudCompli.GetConstituents(Connection)`

#### `CloudCompli.GetConstituentsTable(Connection)`

#### `CloudCompli.GetDeficiencyLevels(Connection)`

#### `CloudCompli.GetDeficiencyLevelsTable(Connection)`

#### `CloudCompli.GetLocationTags(Connection)`

#### `CloudCompli.GetLocationTagsTable(Connection)`

#### `CloudCompli.GetPrograms(Connection)`

#### `CloudCompli.GetProgramsTable(Connection)`

#### `CloudCompli.GetProgramDeficiencies(Connection)`

#### `CloudCompli.GetProgramDeficienciesTable(Connection)`

#### `CloudCompli.GetProgramLocations(Connection)`

#### `CloudCompli.GetProgramLocationsTable(Connection)`

#### `CloudCompli.GetReportDefinitions(Connection)`

#### `CloudCompli.GetReportDefinitionsTable(Connection)`

#### `CloudCompli.GetReports(Connection)`

#### `CloudCompli.GetReportsTable(Connection)`

#### `CloudCompli.GetUsers(Connection)`

#### `CloudCompli.GetUsersTable(Connection)`

## Program: Construction

#### `CloudCompli.GetConstructionDeficiencies(Connection, optional options)`

#### `CloudCompli.GetConstructionDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetConstructionLocations(Connection, optional options)`

#### `CloudCompli.GetConstructionLocationsTable(Connection, optional options)`

## Program: Education

#### `CloudCompli.GetEducationInteractions(Connection, optional options)`

#### `CloudCompli.GetEducationInteractionsTable(Connection, optional options)`

## Program: Enforcements

#### `CloudCompli.GetEnforcementLevels(Connection)`

#### `CloudCompli.GetEnforcementLevelsTable(Connection)`

#### `CloudCompli.GetEnforcements(Connection, optional options)`

#### `CloudCompli.GetEnforcementsTable(Connection, optional options)`

## Program: Flow

#### `CloudCompli.GetFlowMeters(Connection)`

#### `CloudCompli.GetFlowMetersTable(Connection)`

#### `CloudCompli.GetFlowRecords(Connection, optional options)`

#### `CloudCompli.GetFlowRecordsTable(Connection, optional options)`

## Program: Industrial

#### `CloudCompli.GetIndustrialDeficiencies(Connection, optional options)`

#### `CloudCompli.GetIndustrialDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetIndustrialLocations(Connection, optional options)`

#### `CloudCompli.GetIndustrialLocationsTable(Connection, optional options)`

## Program: Investigations

#### `CloudCompli.GetInvestigations(Connection, optional options)`

#### `CloudCompli.GetInvestigationsTable(Connection, optional options)`

## Program: Monitoring

#### `CloudCompli.GetMonitoringLocations(Connection)`

#### `CloudCompli.GetMonitoringLocationsTable(Connection)`

#### `CloudCompli.GetMonitoringRecords(Connection, optional options)`

#### `CloudCompli.GetMonitoringRecordsTable(Connection, optional options)`

## Program: Municipal Field Activities

#### `CloudCompli.GetMunicipalFieldActivityDeficiencies(Connection, optional options)`

#### `CloudCompli.GetMunicipalFieldActivityDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetMunicipalFieldActivityLocations(Connection, optional options)`

#### `CloudCompli.GetMunicipalFieldActivityLocationsTable(Connection, optional options)`

## Program: Municipal Fixed Assets

#### `CloudCompli.GetMunicipalFixedAssetDeficiencies(Connection, optional options)`

#### `CloudCompli.GetMunicipalFixedAssetDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetMunicipalFixedAssetLocations(Connection, optional options)`

#### `CloudCompli.GetMunicipalFixedAssetLocationsTable(Connection, optional options)`

## Program: Post-Construction

#### `CloudCompli.GetPostconstructionDeficiencies(Connection, optional options)`;

#### `CloudCompli.GetPostconstructionDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetPostconstructionLocations(Connection, optional options)`

#### `CloudCompli.GetPostconstructionLocationsTable(Connection, optional options)`

## Program: California State Water Board

#### `CloudCompli.GetCaswrcbIndustrialFacilities(Connection, optional options)`

#### `CloudCompli.GetCaswrcbIndustrialFacilitiesTable(Connection, optional options)`

#### `CloudCompli.GetCaswrcbIndustrialFacilitiesAttribute(Connection, attribute)`

#### `CloudCompli.GetCaswrcbIndustrialFacilitiesCounties(Connection)`

#### `CloudCompli.GetCaswrcbIndustrialFacilitiesCities(Connection)`

#### `CloudCompli.GetCaswrcbIndustrialFacilitiesRegionBoards(Connection)`

#### `CloudCompli.GetCaswrcbIndustrialFacilitiesSics(Connection)`

#### `CloudCompli.GetCaswrcbIndustrialFacilitiesReceivingWaters(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermits(Connection, optional options)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsAttribute(Connection, attribute)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsTable(Connection, optional options)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsCounties(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsCities(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsTypes(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsWasteTypes(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsThreatCodes(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsComplexityCodes(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsFeeCodes(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsPretreatmentCodes(Connection)`

#### `CloudCompli.GetCaswrcbWastewaterFacilityPermitsReclamationCodes(Connection)`

## Program: Weather

#### `CloudCompli.GetWeatherHydstraObsStations(Connection)`

#### `CloudCompli.GetWeatherHydstraObsStationsTable(Connection)`