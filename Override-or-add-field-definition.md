Redux already supports built-in as well as custom extensions,
but sometimes it would be nice to add or replace a field type definition

let's say you've created your own field type 'subsection' and placed it at `/wp-content/template/admin/redux-extensions/subsection/` and it contains at least `field_subsection.php`

We need to tell Redux to pick up that field definition, so we add a WordPress filter declaration.

In functions.php
```php
$opt_name = 'reduxstrap';

function modify_subsection_file_location( $field ) {
	return get_template_directory() . '/admin/redux-extensions/subsection/field_subsection.php';
}

add_filter( 'redux/' . $opt_name . '/field/class/subsection', 'modify_subsection_file_location' );
```
what we are doing here is telling Redux to fire up a field definition class defined in a custom file

note: change $opt_name to reflect the name of the options variable that you're using.