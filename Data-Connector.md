# Setup

To install the custom connector:

1. Download the `CloudCompli.mez` file from the latest [release](https://github.com/cloudcompli/power-bi-adk/releases).
2. Place this file in `Documents\Power BI Desktop\Custom Connectors`.
3. Restart PowerBI if it's already open.

# Usage

The Query Parameters field may or may not be filled out depending on the dataset selected. For example, the `BMPs` dataset does not support any parameters, whereas the `Program Deficiencies` requires a `program` option. When specifying options, they must be written in JSON notation.

For example, for the `Program Deficiencies` dataset, you might specify all Construction deficiencies with the query parameter:

```
{"program":"construction"}
```

For simplicity, the data connector also includes a `Construction Deficiencies` dataset that is equivalent to the `Program Deficiencies` one here but does not require a custom parameter.

### Advanced Usage: Very Large Queries

In the event of very large queries that return back an error ("Maximum query limit reached for data set"), you can also specify parameters that increase the maximum query size beyond the default of 20 queries of 1000 records. For `Program Deficiencies` for the  `construction` program, as example, if you exceed this cap, you can increase the records per query and/or the maximum queries:

```
{"program":"construction", "RecordsPerQuery":2000, "MaxQueries": 50}
```

**NOTE:** This is not recommended though unless you are actually exceeding the default query size, which is already fairly large, and it may lead to significant resource consumption on your computer, as well as the API possibly throwing back an error in the event that your client is flagged as overburdening the CloudCompli API.

# Datasets

#### `BMPs`

* **Properties:**
  * *None*
* **Returns:** Table of all BMP types

#### `CASWRCB Industrial Facilities`

#### `CASWRCB Industrial Facilities - Counties`

#### `CASWRCB Industrial Facilities - Cities`

#### `CASWRCB Industrial Facilities - Region Boards`

#### `CASWRCB Industrial Facilities - SICs`

#### `CASWRCB Industrial Facilities - Receiving Waters`

#### `CASWRCB Wastewater Facility Permits`

#### `CASWRCB Wastewater Facility Permits - Counties`

#### `CASWRCB Wastewater Facility Permits - Cities`

#### `CASWRCB Wastewater Facility Permits - Types`

#### `CASWRCB Wastewater Facility Permits - Waste Types`

#### `CASWRCB Wastewater Facility Permits - Threat Codes`

#### `CASWRCB Wastewater Facility Permits - Complexity Codes`

#### `CASWRCB Wastewater Facility Permits - Fee Codes`

#### `CASWRCB Wastewater Facility Permits - Pretreatment Codes`

#### `CASWRCB Wastewater Facility Permits - Reclamation Codes`

#### `Constituents`

#### `Construction Deficiencies`

#### `Construction Locations`

#### `Deficiency Levels`

#### `Education Interactions`

#### `Enforcement Levels`

#### `Enforcements`

#### `Flow Meters`

#### `Flow Records`

#### `Industrial Deficiencies`

#### `Industrial Locations`

#### `Investigations`

#### `Location Tags`

#### `Monitoring Locations`

#### `Monitoring Records`

#### `Municipal Field Activities Deficiencies`

#### `Municipal Field Activities`

#### `Municipal Fixed Assets Deficiencies`

#### `Municipal Fixed Assets`

#### `Post-Construction Deficiencies`

#### `Post-Construction Locations`

#### `Programs`

#### `Program Deficiencies`

* **Properties:**
  * **[REQUIRED]** `program` (string) from the `key` in the `Programs` dataset
  * **[OPTIONAL]** `MaxQueries` (int)
  * **[OPTIONAL]** `RecordsPerQuery` (int)
  * **[OPTIONAL]** `ErrorOnAdditionalRecords` (boolean)
* **Returns:** Table of all deficiencies

#### `Program Locations`

#### `Report Definitions`

#### `Reports`

#### `Users`

#### `Weather Hydstra Observations Stations`
