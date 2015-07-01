## Framework-Agnostic

Within your class method or function, pass your MP credentials as arguments into a new MP instance.

```php
<?php

use Blackpulp\MinistryPlatform\MinistryPlatform;

$wsdl = "https://www.example.com/ministryplatformapi/Api.svc?wsdl";
$guid = "My Domain GUID";
$password = "My MP API Password";
$server_name = "www.example.com";

// If you have a User ID that will be performing operations, you can pass that into the MP library. 
$mp = new MinistryPlatform($wsdl, $guid, $password, $server_name, $user_id = 0);

?>
```