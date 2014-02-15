Extensions are one of the most powerful features of Redux.  Any part of Redux can be overloaded to do _ANYTHING_ with extensions.  This example will demonstrate how to add your own custom extension outside of the ReduxCore folder.

## Getting started

* Grab the code below.  Name it `loader.php`, `extension-loader.php`, or something similar.
* Rename `register_custom_extension_loader` to something different for your theme.  Don't forget to update the if statement, function name, and hook reference to the new function name.
* Inside the hook reference, update `redux_demo` to match the `opt_name` you've set.
* Place the new php file inside a directory of your choosing.
* Create an` extensions` folder next to the loader php file and add your extensions exactly as shown inside the ReduxCore/extensions directory.
* Require the new php file in your `function.php` (or equivalent) file.

### The Code

```php
<?php
if (!function_exists('register_custom_extension_loader')) :
	function register_custom_extension_loader($ReduxFramework) {
		$path = dirname( __FILE__ ) . '/extensions/';
		$folders = scandir( $path, 1 );		   
		foreach($folders as $folder) {
			if ($folder === '.' or $folder === '..' or !is_dir($path . $folder) ) {
				continue;	
			} 
			$extension_class = 'ReduxFramework_Extension_' . $folder;
			if( !class_exists( $extension_class ) ) {
				// In case you wanted override your override, hah.
				$class_file = apply_filters( 'redux/extension/'.$ReduxFramework->args['opt_name'].'/'.$folder, $path . $folder . '/extension_' . $folder . '.php', $class_file );
				if( $class_file ) {
					require_once( $class_file );
					$extension = new $extension_class( $ReduxFramework );
				}
			}
		}
	}
	// Modify redux_demo to match your opt_name
	add_action('redux/extensions/redux_demo/before', 'register_custom_extension_loader');
endif;
```

An there you have it!