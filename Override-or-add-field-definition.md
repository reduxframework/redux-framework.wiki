Redux already supports built-in extensions, as well as custom extensions.  But wouldn't it also be nice to add or replace a field type definition?

Let's say you've created a new field type titled 'subsection' and placed it in `/wp-content/template/admin/redux-extensions/subsection/`.  Let's also assume the file `field_subsection.php` exists in the same location.  Redux needs to be instructed to acknowledge the new field definition.  To this end, we'll add a WordPress filter declaration, as follows:

In functions.php
```php
$opt_name = 'reduxstrap';

function modify_subsection_file_location( $field ) {
	return get_template_directory() . '/admin/redux-extensions/subsection/field_subsection.php';
}

add_filter( 'redux/' . $opt_name . '/field/class/subsection', 'modify_subsection_file_location' );
```
What we've done here is tell Redux to fire up a field definition class, defined in a custom file.

**Note:**  You'll need to change `$opt_name` to reflect the name of the options variable you're using.