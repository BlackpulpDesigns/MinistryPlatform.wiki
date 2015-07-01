## General Notes

Throughout this and other pages, `$this->mp` will be referenced. It assumes that, per the [instantiating page](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Instantiating) you have assigned an instance of the core MinistryPlatform object to a local class property.

## Authenticating
Simply pass the username and un-hashed password to the authenticate() method.

```php

$username = "Ken";
$password = "Password";
$user = $this->mp->authenticate($username, $password);
```

*You should store the returned user object in your cache/session to access additional details related to the user in future HTTP Requests*.

Additional methods available from the authenticated user's object:

### Security Roles
Fetch the Security Roles for the authenticated user

```php
  $security_roles = $user->getRoles();
```

### User Info
Retrieve various data from the API's "GetUserInfo()" method. $info is returned as a StoredProcedureResult object and can be interacted with in the same way as a [Stored Procedure](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Stored-Procedures).
```php
  $info = $user->getInfo();
```

Interact with the table data returned to the `$info` object.

```php
$info->getTables();
$user_info = $info->getTable(0);
$contact_info = $info->getTable(1);
$prefixes = $info->getTable(2);
$suffixes = $info->getTable(3);
$genders = $info->getTable(4);
$marital_statuses = $info->getTable(5);
```