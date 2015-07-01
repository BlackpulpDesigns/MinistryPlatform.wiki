## General Notes

Throughout this and other pages, `$this->mp` will be referenced. It assumes that, per the [instantiating page](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Instantiating) you have assigned an instance of the core MinistryPlatform object to a local class property.

## Stored Procedures
Pass the Stored Procedure name and an array of parameters to the storedProcedure method.

### Execute Stored Procedure 
```

$sp = "api_blackpulp_FindMatchingContact";

$params = [
      "FirstName" => "Ken",
      "LastName" => "Mulford",
      "EmailAddress" => "ken@blackpulp.com",
      "Phone" => "863-555-1212",
      "DOB" => "01/01/1975"
    ];

$result = $this->mp->storedProcedure($sp, $params);
```

Once you have the StoredProcedureResult object ($result in the above example), you can examine it a bit further.

### Retrieve Stored Procedure Results

Return the Raw XML data (so you can manually access $raw->NewDataSet->Table... though you really would never want to do that)
`$result->getRaw();`

Access array representations of all tables returned in the dataset (so you never have to deal with iterating over `$raw->NewDataSet->Table` ever again!

`$result->getTables();`

Access the array representation of a specific table in the dataset
`$result->getTable(0);`