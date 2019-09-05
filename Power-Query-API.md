# Setup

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

#### `CloudCompli.GetBmps(Connection)`

#### `CloudCompli.GetBmpsTable(Connection)`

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

#### `CloudCompli.GetConstituents(Connection)`

#### `CloudCompli.GetConstituentsTable(Connection)`

#### `CloudCompli.GetConstructionDeficiencies(Connection, optional options)`

#### `CloudCompli.GetConstructionDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetConstructionLocations(Connection, optional options)`

#### `CloudCompli.GetConstructionLocationsTable(Connection, optional options)`

#### `CloudCompli.GetDeficiencyLevels(Connection)`

#### `CloudCompli.GetDeficiencyLevelsTable(Connection)`

#### `CloudCompli.GetEducationInteractions(Connection, optional options)`

#### `CloudCompli.GetEducationInteractionsTable(Connection, optional options)`

#### `CloudCompli.GetEnforcementLevels(Connection)`

#### `CloudCompli.GetEnforcementLevelsTable(Connection)`

#### `CloudCompli.GetEnforcements(Connection, optional options)`

#### `CloudCompli.GetEnforcementsTable(Connection, optional options)`

#### `CloudCompli.GetFlowMeters(Connection)`

#### `CloudCompli.GetFlowMetersTable(Connection)`

#### `CloudCompli.GetFlowRecords(Connection, optional options)`

#### `CloudCompli.GetFlowRecordsTable(Connection, optional options)`

#### `CloudCompli.GetIndustrialDeficiencies(Connection, optional options)`

#### `CloudCompli.GetIndustrialDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetIndustrialLocations(Connection, optional options)`

#### `CloudCompli.GetIndustrialLocationsTable(Connection, optional options)`

#### `CloudCompli.GetInvestigations(Connection, optional options)`

#### `CloudCompli.GetInvestigationsTable(Connection, optional options)`

#### `CloudCompli.GetLocationTags(Connection)`

#### `CloudCompli.GetLocationTagsTable(Connection)`

#### `CloudCompli.GetMonitoringLocations(Connection)`

#### `CloudCompli.GetMonitoringLocationsTable(Connection)`

#### `CloudCompli.GetMonitoringRecords(Connection, optional options)`

#### `CloudCompli.GetMonitoringRecordsTable(Connection, optional options)`

#### `CloudCompli.GetMunicipalFixedAssetDeficiencies(Connection, optional options)`

#### `CloudCompli.GetMunicipalFixedAssetDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetMunicipalFixedAssetLocations(Connection, optional options)`

#### `CloudCompli.GetMunicipalFixedAssetLocationsTable(Connection, optional options)`

#### `CloudCompli.GetMunicipalFieldActivityDeficiencies(Connection, optional options)`

#### `CloudCompli.GetMunicipalFieldActivityDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetMunicipalFieldActivityLocations(Connection, optional options)`

#### `CloudCompli.GetMunicipalFieldActivityLocationsTable(Connection, optional options)`

#### `CloudCompli.GetPostconstructionDeficiencies(Connection, optional options)`;

#### `CloudCompli.GetPostconstructionDeficienciesTable(Connection, optional options)`

#### `CloudCompli.GetPostconstructionLocations(Connection, optional options)`

#### `CloudCompli.GetPostconstructionLocationsTable(Connection, optional options)`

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

#### `CloudCompli.GetWeatherHydstraObsStations(Connection)`

#### `CloudCompli.GetWeatherHydstraObsStationsTable(Connection)`