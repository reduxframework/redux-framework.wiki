Extensions are one of the most powerful features of Redux. You can litterally overload them to do _ANYTHING_.

So, this example will show you how you can add your own custom extension outside of the ReduxCore folder.

First, grab the chunk of code below. **Be sure to rename `register_custom_extension_loader` to something else for your theme**.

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

endif;
```