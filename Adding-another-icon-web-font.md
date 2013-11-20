We use Elusive Icon baked into our panel. Why do we do that? A good friend of mine @aristath designs the icon pack. As a result, we can get any icon we want in it. However, I know that it may not match everyone's needs.

That's why it's super easy to add a new icon pack. Here's how you do it.

```php
<?php
function newIconFont() {
	// Uncomment this to remove elusive icon from the panel completely
	//wp_deregister_style( 'redux-elusive-icon' );
	//wp_deregister_style( 'redux-elusive-icon-ie7' );

    wp_register_style(
        'redux-font-awesome',
        '//netdna.bootstrapcdn.com/font-awesome/4.0.3/css/font-awesome.css',
        array(),
        time(),
        'all'
    );	
    wp_enqueue_style( 'redux-font-awesome' );
}
// This assumes your opt_name is redux_demo
add_action( 'redux/page/redux_demo/enqueue', 'newIconFont' );
```

Then to use the icon, you can do so like this:
```php
<?php
$sections[] = array(
	'title' => __('Home Settings', 'redux-framework-demo'),
	'header' => __('Welcome to the Simple Options Framework Demo', 'redux-framework-demo'),
	'desc' => __('Redux Framework was created with the developer in mind. It allows for any theme developer to have an advanced theme panel with most of the features a developer would need. For more information check out the Github repo at: <a href="https://github.com/ReduxFramework/Redux-Framework">https://github.com/ReduxFramework/Redux-Framework</a>', 'redux-framework-demo'),
    'icon' => 'fa fa-bell-o',
    // 'submenu' => false, // Setting submenu to false on a given section will hide it from the WordPress sidebar menu!
	'fields' => array(
```

That's it! You're good to go!