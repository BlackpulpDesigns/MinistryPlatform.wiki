## Laravel 5.x

_This assumes you followed the install instructions in the readme and have added the Service Provider to your config/app.php file and ran vendor:publish to generate the mp.php config file._

Within a Controller, simply inject the MinistryPlatform object into your constructor like so.

```php

use Blackpulp\MinistryPlatform\MinistryPlatform;

class MyController extends Controller {

  protected $mp;

  public function __construct(MinistryPlatform $mp) {
    $this->mp = $mp;
  }

```

The Service Provider will use the credentials you stored in your .env file (or the config file) behind the scenes.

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

Now you have an MP instance and you can do fun things like `$mp->authenticate($user, $pass)`!