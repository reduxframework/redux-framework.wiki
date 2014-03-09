One of Redux's most underrated features is the ability to update a CSS file on your server dynamically using compiler output.  In other words, it's possible to update a single CSS's file contents when a user changes any given option.  It's one step above using Redux's `output` feature which updates the CSS within the actual page.  Yes, we give you *both* options!  This article covers the compiler output option.

###Setting up the compiler_action function
For purposes of this article, we're going to use the sample-config.php file that comes with the Redux installation.  If you are using a different config file, you'll need to update it as needed.

Included with the sample-config is a function titled `compiler_action`.  The contents of this function are commented out by default.  They will need to be uncommented so it looks like the following:
```php
<?php
function compiler_action($options, $css) {
    global $wp_filesystem;

    $filename = dirname(__FILE__) . '/style.css';
    
    if( empty( $wp_filesystem ) ) {
        require_once( ABSPATH .'/wp-admin/includes/file.php' );
        WP_Filesystem();
    }

    if( $wp_filesystem ) {
        $wp_filesystem->put_contents(
            $filename,
            $css,
            FS_CHMOD_FILE // predefined mode settings for WP files
        );
    }
}
?>
```
Please note the second line of the code block that sets the `$filename` variable.  It's the path (not URL) to a file called `style.css` which is assumed is in the same directory as your config file.  If the CSS file you wish to update is located someplace else, you'll need to update the path statement on that line accordingly.  Nothing else in the provided code block needs to (or should) be changed.  Of course, if addition code is required to manipulate the CSS output, it should be put in there as well.

 