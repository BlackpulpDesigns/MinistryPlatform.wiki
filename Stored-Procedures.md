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

### Get the number of tables returned
`$result->getTableCount();`

### Get all tables

Access array representations of all tables returned in the dataset (so you never have to deal with iterating over `$raw->NewDataSet->Table` ever again!

`$result->getTables();`

### Access the array representation of a specific table in the dataset
`$result->getTable(0);`

### Access a key/value pair from a specific table in the dataset

When a stored procedure table returns an array of arrays, sometimes you just need the first two fields of data as a key => value pair.

For example, an array that contains a Prefix_ID and Prefix_Name would ideally provide an a value of $prefixes[Prefix_ID] => Prefix_Name. This is precisely what this method will do. Please note that it will ignore and discard any additional fields that may be in the array.

```php
$table_array_key = 0;
$result-> getTableKeyValuePair($table_array_key);
```