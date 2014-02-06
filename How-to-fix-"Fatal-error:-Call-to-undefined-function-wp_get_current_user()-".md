If you are receiving the error "Fatal error: Call to undefined function wp_get_current_user()" while writing your code, fear not, the fix is quite simple.

### "To fight the bug, we must understand the bug" - Sky Marshal Tehat Meru
The most common reason for this error message comes from the use of the Wordpress function [current_user_can](http://codex.wordpress.org/Function_Reference/current_user_can) before the Wordpress file [pluggable.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/pluggable.php) has been properly loaded.  [Research of the issue](https://www.google.com/search?q=Call+to+undefined+function+wp_get_current_user&ie=utf-8&oe=utf-8&aq=t&rls=org.mozilla:en-US:official&client=firefox-a&channel=sb) turns up several posts in the [Wordpress Codex](http://codex.wordpress.org/) and other Wordpress related forums.  Some insist it is a Wordpress bug, some suggest sloppy developer coding.  In either case, the problem persists and must be dealt with by the developer.

But what does [current_user_can](http://codex.wordpress.org/Function_Reference/current_user_can) have to do with [wp_get_current_user](http://codex.wordpress.org/Function_Reference/wp_get_current_user), you might be asking.  It's all about the order of execution (or thread order, if you prefer).  Wordpress loads [capabilities.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/capabilities.php) first, where the function [current_user_can](http://codex.wordpress.org/Function_Reference/current_user_can) exists.  [current_user_can](http://codex.wordpress.org/Function_Reference/current_user_can) then calls the function [wp_get_current_user](http://codex.wordpress.org/Function_Reference/wp_get_current_user), which exists in [pluggable.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/pluggable.php).  But if [pluggable.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/pluggable.php) is not loaded, the call to [wp_get_current_user](http://codex.wordpress.org/Function_Reference/wp_get_current_user) fails, and the error we are dealing with appears.  So, why doesn't Wordpress simply load [pluggable.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/pluggable.php) with [capabilities.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/capabilities.php)?  If you can find an answer to that question, we'd like to be the first to know!  This is why many consider it a Wordpress bug, and not a coding issue.  For whatever reasons, the Wordpress developers have decided upon this particular order of execution, so using any Wordpress capability function that depends on [pluggable.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/pluggable.php) until Wordpress has fully initialized is not an option.

Some users on the Wordpress site have suggested editing the [capabilities.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/capabilities.php) and including the [pluggable.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/pluggable.php) from there.  **DO NOT DO THIS, IT IS BAD!**  Any changes made to the core Wordpress code will be wiped out when Wordpress updates itself, a major upgrade is offered, or upon re-installation of Wordpress itself. 

### "The only good bug, is a DEAD bug!"
Originally, we here at Redux attempted to fix this issue by loading the [pluggable.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/pluggable.php) at the start of our code if it was determined [wp_get_current_user](http://codex.wordpress.org/Function_Reference/wp_get_current_user) wasn't loaded.  Truth be told, it's a band-aid solution that doesn't fix the problem.  It's also caused other plugins that do not adhere to Wordpress coding standards to rebel.  In other words, it's caused more problems than it's solved.  The solution is to use a hook into the Wordpress action [init](http://codex.wordpress.org/Plugin_API/Action_Reference/init).  Consider the following:

Let's say we have a typical `functions.php` file where any given theme or plugin begins to execute:

```php
<?php
/*
Plugin Name: My Cool Plugin
Plugin URI: http://www.mycoolplugin.com
Description: Does some cool stuff!
Author: My Cool Plugins, Inc.
Author URI: http://www.mycoolplugin.com
Version: 1.0
*/

// Add some global locations
define('MCP_VERSION', '1.0');
define('MCP_NAME', 'My Cool Plugin');
define('MCP_PLUGIN_PATH', plugin_dir_path(__FILE__));
define('MCP_PLUGIN_URL', plugin_dir_url(__FILE__));

// This would be the call to your Redux Framework config file
require_once(dirname(__FILE__) . '/config/options.php');

// This would be the call to execute some code for the plugin
require_once "lib/mycoolfunctions.php";
?>
```

Okay?  All looks good so far.  Now let's take a look at mycoolfunctions.php, and demonstrate how to produce the "Call to undefined function wp_get_current_user()" error.

```php
1 <?php
2 
3 // We want to run some code specifically for users who can manage options
4 if (current_user_can('manage_options')) {
5    // Code goes here.
6 }
7 ?>
```

Line 4 will produce the error in question, because although [capabilities.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/capabilities.php) has been loaded by Wordpress, [pluggable.php](https://github.com/WordPress/WordPress/blob/master/wp-includes/pluggable.php) has not.  To be able to run this code, it must be run via the hook discussed earlier.  This is how it's done:

```php
<?php

add_action('init', 'do_cool_stuff');

function do_cool_stuff() {
    // We want to run some code specifically for users who can manage options
    if (current_user_can('manage_options')) {
       // Code goes here.
    }
}

?>
```

The error no longer occurs.  We are now one step closer to a bug free world!