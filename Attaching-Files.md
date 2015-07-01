## General Notes

Throughout this and other pages, `$this->mp` will be referenced. It assumes that, per the [instantiating page](https://github.com/BlackpulpDesigns/MinistryPlatform/wiki/Instantiating) you have assigned an instance of the core MinistryPlatform object to a local class property.

## Attaching Files

There are a few quirks when sending a file over the SOAP API with PHP. We tried to minimize the issues here. We'll also be looking to simplify the arguments required in the future where we can.

### Instantiate a File
```php

$file_name = "Cute Cat 1001";
$abs_file_path = "/path/to/file/cutecate_1001.png";
$file_description = "This is the description";
$resize_pixels = 0; // per MP's API docs, 0 means it won't be resized.
$file = $this->mp->makeFile(
      $file_name, 
      $abs_file_path,
      $file_description,
      292,
      10001,
      true,
      $resize_pixels
);
```

### Attaching the file

```php
$file->attach();

// Set File as Default Image
$file->makeDefault();

// Or just chain the two methods together
$file->attach()->makeDefault();

```