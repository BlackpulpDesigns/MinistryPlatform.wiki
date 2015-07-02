## General Notes

Throughout this and other pages, `$this->mp` will be referenced. It assumes that, per the [instantiating page](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Instantiating) you have assigned an instance of the core MinistryPlatform object to a local class property.

## Our approach to contact matching

Blackpulp has been blessed to work with many churches. Each church has had their own approach to finding contacts. A common phrase we hear is "Name + 2 pieces of information". In general, this has proven true. However, what we've also found is that those two additional pieces of information vary depending on the church - and even the application. This class attempts to take this into consideration and provides a tremendous amount of flexibility - even allowing you to specify your own "matching" stored procedure.

## Instantiating

The only two required fields for this class are First Name and Last Name. Beyond that, there's an optional array. This can contain any key=>value pairs you wish. Here's an example, with an e-mail address and phone number provided.

```php

$firstname = "Blackpulp";
$lastname = "Designs";
$optional_fields = [
  'Email_Address' => 'hello@blackpulp.com',
  'Phone' => '877-565-7645'
];

$contact_search = $this->mp->findContact($firstname, $lastname, $optional_fields);
```

## Finding Matches

`$matches = $contact_search->getMatches();`

This will return a StoredProcedureResult object, so you can interact with it just like any other Stored Procedure Result (see [Stored Procedures](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Stored-Procedures) for more info).

## Working with Matches

### Get the number of Matches

`$matches->getNumberOfMatches();`

### Authenticate the Matched Contact

If there is exactly one match and that match has a user account, you can authenticate them and obtain and instance of the MinistryPlatform/User object directly from this class. If there are multiple (or no) matches, an exception will be thrown. If there is one match but that contact has no user account, a different exception will be thrown.

`$matches->getUserAndAuthenticate();`

## Customizations

If you've written your own custom stored procedure for matching contacts, you can easily override the default MP standard by invoking setStoredProcedure();

```php
$contact_search = $this->mp->findContact($firstname, $lastname, $optional_fields);
$contact_search->setStoredProcedure("api_MyCustom_FindMatchingContact");
$matches = $contact_search->getMatches();
```
