## General Notes

Throughout this and other pages, `$this->mp` will be referenced. It assumes that, per the [instantiating page](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Instantiating) you have assigned an instance of the core MinistryPlatform object to a local class property.

## Getting the Config Object

`$config = $this->mp->makeConfiguration();`

You can optionally pass a specific Application to this method. So, to retrieve all of the Portal configuration settings you you would do:

`$config = $this->mp->makeConfiguration("PORTAL");`

## Get all values for the specified Application Code

`$config->getConfig();`

Now we have the configuration settings, which is a [Stored Procedure](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Stored-Procedures) result.

## Get a specific value

`$config->getConfigValue("DefaultContactID");`

## Updating Configuration Values & Changing the Application Code

You can easily change the Application Code after the object is instantiated.

`$config->setApplicationCode("MYCUSTOMAPP");`

You can also retrieve updated configuration settings, which would be useful if you change the stored procedure name, the application code, or if you know values have changed in the database.

`$config->updateConfigurationSettings();`

## Customizing the stored procedure

If you have a custom stored procedure for retrieving configuration settings [like ours!](https://github.com/BlackpulpDesigns/MinistryPlatform/blob/master/src/stored_procedures/api_blackpulp_GetConfigurationSettings.sql), you can set it after initializing the object.

`$config->setStoredProcedure('api_blackpulp_GetConfigurationSettings');`

_If you happen to install and use the Stored Procedure we wrote, the COMMON config keys will always be retrieved in addition to whatever application code you specify. The two data sets will be merged, so if you have created an Application-specific override of a certain value you'll only get one instance of that key. "COMMON" will be the one that is left off._