Extensions are one of the most powerful features of Redux. You can literally overload any part of Redux and do _ANYTHING_ with them. So, this example will show you how you can add your own custom extension outside of the ReduxCore folder.

## So let's get started.

* Grab the code below, name it `loader.php`, `extension-loader.php`, or something like that.
* Rename `register_custom_extension_loader` to something else for your theme. Don't forget to update the if statement, function name, and hook reference to this function.
* Inside your hook reference update `redux_demo` to match your opt_name.
* Place your new php file inside a directory of your choosing.
* Create an` extensions` folder next to your php file and add your extensions just like inside ReduxCore/extensions
* Require your new php file in your `function.php` or equivalent file.

### The Code

```php
<?php
if (!function_exists('register_custom_extension_loader')) :
	
	function register_custom_extension_loader($ReduxFramework) {
    	$path = dirname( __FILE__ ) . '/extensions/';
		$folders = scandir( $path, 1 );		   

	    foreach($folders as $folder){

	    	if ($folder === '.' or $folder === '..' or !is_dir($path . '/' . $folder) ) {
	    		continue;	
	    	} 
			$extension_class = 'ReduxFramework_Extension_' . $folder;

            if( !class_exists( $extension_class ) ) {
                $class_file = apply_filters( 'redux-extensionclass-load', $path . '/' . $folder . '/extension_' . $folder . '.php', $extension_class ); // REMOVE LATER
                $class_file = apply_filters( 'redux/extension/'.$ReduxFramework->args['opt_name'].'/'.$folder, $path . $folder . '/extension_' . $folder . '.php', $class_file );

                if( $class_file ) {
                    /** @noinspection PhpIncludeInspection */
                    require_once( $class_file );
					/** @noinspection PhpUnusedLocalVariableInspection */
					$extension = new $extension_class( $ReduxFramework );
             	}
            }
            		   		
	    }    
	}
	add_action('redux/extensions/redux_demo/before', 'register_custom_extension_loader');
	// Replace redux_demo with your opt_name
endif;
```



There you go! Go crazy.