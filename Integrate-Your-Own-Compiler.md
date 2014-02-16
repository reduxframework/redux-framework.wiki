Sometimes dynamically generated CSS simply isn’t enough.  Why query the database each and every time to spit out ugly CSS when a static, cacheable file could be generated on save?  We'd like to introduce you to the compiler function, baked right into ReduxFramework.  Each and every Redux field has a `compiler` attribute defined.  By setting this attribute to `true`, a specific hook will fire whenever one of those fields changes.  This means it's possible to integrate any compiler you'd like, or generate a static CSS file of your choice for the fields that matter!

Creating this magic is really quite easy.  Let’s begin with a field:

```php
<?php
array(
	'id'=>'text',
	'type' => 'text',
	'title' => __('Test Compiler', 'redux-framework-demo'),
	'subtitle' => __('This is to test the compiler hook.', 'redux-framework-demo'),
	'desc' => __('Each time this field is set, a flag is set. On save, that flag initates a compiler hook!', 'redux-framework-demo'),
	'compiler' => true,
	'default' => 'Test Compiler'
	),
```

Notice the `‘compiler’ => true` statement?  This is what sets the compiler flag.  Now we need to hook into the fired hook.  Add this snippet to your code:

```php
<?php
/**
   This is a test function that will let you see when the compiler hook occurs. 
   It only runs if a field	set with compiler=>true is changed.
**/
function testCompiler($options, $css) {
	echo "<h1>The compiler hook has run!";
	print_r($options); //Option values
	print_r($css); //So you can compile the CSS within your own file to cache
}
//add_filter('redux/options/redux_demo/compiler', 'testCompiler', 10, 2);
// This hook assumes your opt_name is redux_demo. Replace with your own. 
// Also the ', 2' is needed in the declaration to get the $css array. 
// You can remove '10, 2' if this is not necessary for you.
```

What's nifty about this is the ability to pass auto-generated CSS output to your compiler function.  If you do this, you're able to compile settings within your own CSS file.  Setting the 'output_tag' to false disabled Redux from auto-echoing a tag into the page header.

The hook only fires when a field with `compiler => true` is set.  Now it's simple to integrate LESS, SASS, or anything else you want.