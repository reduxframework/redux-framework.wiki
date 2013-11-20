Customization is important to any developer. We understand! That’s why we have provided you with a few useful hooks to enqueue or dequeue our default CSS files. Interested? Read on!

## Appending CSS
So you want to append some custom CSS to your panel? You can do so by doing this:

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
Think you have a better overall design? You can remove our CSS file completely like so:
```php
<?php
function removePanelCSS() {
  wp_dequeue_style( 'redux-css' );
}
// This example assumes your opt_name is set to redux_demo, replace with your opt_name value
add_action( 'redux/page/redux_demo/enqueue', 'removePanelCSS' );
```

## The Complete Solution
The above functions can also be rolled together into a single function like so:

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

There you have it. Full CSS override. Have fun developers, the power is in your hands!