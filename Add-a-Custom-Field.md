Adding a custom field to Redux is quite simple.  It is important the following code is included before the ReduxFramework object is created.

## Hook into the overload filter
Ideally, this call would be made in your own class.  In this example, no class is needed.  First, run the hook:
```php
<?php
add_filter( "redux/{$YOUR_OPT_NAME}/field/class/edd_license", "overload_edd_license_field_path" ); // Adds the local field
```

## The overload function
Next, include the file path, wherever it may be.  Here's an example.

```php
<?php
public function overload_edd_license_field_path($field) {
    return dirname(__FILE__).'/edd_license/field_edd_license.php';
}
```

This allows any field type to be overridden with your own code using your individual opt_name.