## General Notes

Throughout this and other pages, `$this->mp` will be referenced. It assumes that, per the [instantiating page](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Instantiating) you have assigned an instance of the core MinistryPlatform object to a local class property.

## CoreTools Development

When launching a CoreTool from MinistryPlatform, tons of information comes across via query params. These are used to both authenticate the user and provide information about the page, selection of records, and other useful things. Which values are populated - or which you find useful - are going to depend on the nature of your tool.

## Initializing

Instantiating the CoreTool Base class is as simple as:

`$core_tool = $this->mp->makeCoreTool();`

Behind the scenes, here's what happens.

* All query parameters are stored into class properties
* The current MP User is authenticated and available via `$core_tool->getUser()`
* The current selection of records (if there is one) will be retrieved and available via `$core_tool->getSelection()`. It's returned as a [StoredProcedureResult](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Stored-Procedures). 

At this point, whatever the nature of your tool, you should have sufficient data in scope to be able to work with the main Library classes. Enjoy!