Adding a custom field to Redux is actually quite easy. Here's how you do it. Make sure this code is included before your ReduxFramework object is created.

## Hook into the overload filter
Ideally you would call this in your own class, but this is an example where no class is needed. First you run the hook:
```php
<?php
add_filter( "redux/{$YOUR_OPT_NAME}/field/class/edd_license", "overload_edd_license_field_path" ); // Adds the local field
```

## The overload function
Next include your file path wherever it may be. Here's an example.

```php
<?php
public function overload_edd_license_field_path($field) {
    return dirname(__FILE__).'/edd_license/field_edd_license.php';
}
```

This will allow you to override any field type with your own code for you individual opt_name.