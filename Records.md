## General Page Notes

Throughout this and other pages, `$this->mp` will be referenced. It assumes that, per the [instantiating page](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Instantiating) you have assigned an instance of the core MinistryPlatform object to a local class property.

## Adding/Updating Records

Instantiating a new Record object requires the table name, the primary key's field name, and an array of field=>value pairs.

### Ways to Instantiate a Record

1. Via MinistryPlatform::makeRecord()

```php
$table = "Contacts";
$primary_key = "Contact_ID";
$fields = [
  "Contact_ID"=>606805,
  "Mobile_Phone"=>"863-555-1212"
];

$record = $this->mp->makeRecord($table, $primary_key, $fields);
```

2. Via MinistryPlatform::makeTable()
```php
$table = "Contacts";
$primary_key = "Contact_ID";
$fields = [
  "Contact_ID"=>606805,
  "Mobile_Phone"=>"863-555-1212"
];

$record = $this->mp->makeTable($table, $primary_key)->makeRecord($fields);
```

Note that both methods result in the same resulting Record object. There's not much reason to use the latter method at this point. However, it could be extended to include Page_ID and other useful table-level information.

### Saving Records

Saving is as simple as calling the save method. A new record will be created if the Record's $primary_key value is not an array key in the $record->fields array. Otherwise, the Primary Key will be provided and the record will be updated instead.

`$record->save()`

*Please Note:* When a record is initially created, the Primary Key value is automatically appended to the list of fields for that record. Doing this ensures that if `$record->save()` is called a second time you will not accidentally create another new record. If you must create a second record, create a new instance of the Record object.

### Examples 

*existing* Contact record
```php
  $contact = $this->mp->makeRecord( 
      "Contacts",
      "Contact_ID",
      [
        'Contact_ID' => 10001,
        'First_Name' => 'Ken',
        'Last_Name' => 'Mulford',
        'Display_Name' => 'Mulford, Ken',
        'Contact_Status_ID' => 1,
        'Household_Position_ID' => 1,
        'Company' => 0,
        'Bulk_Email_Opt_Out' => 0,
        'College_Graduation_Year' => 2001
      ]
    );

    // Will call UpdateRecord() because Contact_ID is present in the fields array
    $contact->save();
```

*New* Event record
```php
    $event = $this->mp->makeRecord( 
      "Events",
      "Event_ID",
      [
        'Event_Title' => "Blackpulp Family Reunion",
        'Event_Type_ID' => 8,
        'Congregation_ID' => 1,
        'Meeting_Instructions' => "Bring your own Legos",
        "Description" => "The most funnest thing full of fun ever!!!",
        "Program_ID" => 2064,
        "Primary_Contact" => 10001,
        "Minutes_For_Setup" => 0,
        "Event_Start_Date" => Carbon::now()->addMonth()->toDateTimeString(),
        "Event_End_Date" => Carbon::now()->addMonth()->addHours(2)->toDateTimeString(),
        "Minutes_For_Cleanup" => 0,
        "Cancelled" => 0,
        "Visibility_Level_ID" => 4,
        "Featured_On_Calendar" => 1,
        "Registration_Start" => Carbon::now()->toDateTimeString(),
        "Registration_End" => Carbon::now()->addMonth()->toDateTimeString(),
        "Registration_Active" => 1,
      ]
    );
    
    // Will perform AddRecord() because Event_ID is not present in the fields array
    $event->save();
```

## Recurring Records

Recurring records require an instance of the Record object (see above).

### Instantiating

This will extend the addRecord() example where a new Event record was created.
```php
$series = $event->makeRecurring();
```

At this point, $series represents a RecurringRecord object. Before we can save it though, we have quite a few values to set. Every set() method is chainable.

```php
    $series
      ->setCsvSubTabIds("281")
      ->setPattern(2)
      ->setFrequency(1)
      ->setSubTabSourceRecordId( (int)$event->getId() )
      ->setStartBy( $event_fields['Event_Start_Date'] )
      ->setEndBy( Carbon::now()->addYears(2)->toDateTimeString() )
      ->setEndAfter(0)
      ->setSpecificDay(0)
      ->setSpecificMonth(0)
      ->setOrderDay(0)
      ->setSunday(0)
      ->setMonday(0)
      ->setTuesday(1)
      ->setWednesday(0)
      ->setThursday(0)
      ->setFriday(0)
      ->setSaturday(0);
```

### Creating the Recurrence in MP
Once the RecurringRecord object has been adequately set, you can save the series.
`$series->create();`

### Misc 

Since the Record object is only a property, if you had two separate records that both needed the same series you can update the Record and generate the new series pretty easily.

```php
    $event = $this->mp->makeRecord("Events", "Event_ID", ["Event_ID" => 1000, Event_Title="My First Event"]);    
    $event2 = $this->mp->makeRecord("Events", "Event_ID", ["Event_ID" => 1001, Event_Title="My Second Event"]);

    $series = $event->makeRecurring()
      ->setCsvSubTabIds("281")
      ->setPattern(2)
      ->setFrequency(1)
      ->setSubTabSourceRecordId( (int)$event->getId() )
      ->setStartBy( $event_fields['Event_Start_Date'] )
      ->setEndBy( Carbon::now()->addYears(2)->toDateTimeString() )
      ->setEndAfter(0)
      ->setSpecificDay(0)
      ->setSpecificMonth(0)
      ->setOrderDay(0)
      ->setSunday(0)
      ->setMonday(0)
      ->setTuesday(1)
      ->setWednesday(0)
      ->setThursday(0)
      ->setFriday(0)
      ->setSaturday(0);

    // Creates the recurrence for $event
    $series->create();
    
    // Updates the record and creates the recurrence for $event2
    $series->setRecord($event2);
    $series->create();
```