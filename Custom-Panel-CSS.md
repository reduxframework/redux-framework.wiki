We understand customization is important to any developer.  That’s why we've provided a few useful hooks to enqueue or dequeue our default CSS files.  Interested?  Read on!

## Appending CSS
Let's say you want to append some custom CSS to your panel.  Here is how this is accomplished:

```php
<?php
function addPanelCSS() {
    wp_register_style(
        'redux-custom-css',
        'http://urltomyfile',
        array( 'redux-css' ), // Be sure to include redux-css so it's appended after the core css is applied
        time(),
        'all'
    );  
    wp_enqueue_style('redux-custom-css');
}
// This example assumes your opt_name is set to redux_demo, replace with your opt_name value
add_action( 'redux/page/redux_demo/enqueue', 'addPanelCSS' );
```

## Replacing CSS
If you believe you have a better overall design, it's easy to remove the Redux CSS file completely:
```php
<?php
function removePanelCSS() {
  wp_dequeue_style( 'redux-css' );
}
// This example assumes your opt_name is set to redux_demo, replace with your opt_name value
add_action( 'redux/page/redux_demo/enqueue', 'removePanelCSS' );
```

## The Complete Solution
The above functions may also be rolled together into a single function by doing the following:

```php
<?php
function addAndOverridePanelCSS() {
  wp_dequeue_style( 'redux-css' );
  wp_register_style(
    'redux-custom-css',
    'http://urltomyfile',
    array( 'farbtastic' ), // Notice redux-css is removed and the wordpress standard farbtastic is included instead
    time(),
    'all'
  );	
  wp_enqueue_style('redux-custom-css');
}
// This example assumes your opt_name is set to redux_demo, replace with your opt_name value
add_action( 'redux/page/redux_demo/enqueue', 'addAndOverridePanelCSS' );
```

The power of full CSS override is now in your hands!