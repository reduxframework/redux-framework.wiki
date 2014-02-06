Sometimes dynamically generated CSS just isn’t enough. Why query the database each and every time and spit out ugly CSS, when you can generate a static, cacheable file on save? We introduce you to the compiler function baked right into ReduxFramework. Each and every field can have a `compiler` attribute defined. By doing so, a specific hook will fire whenever one of those fields changes. That means you can integrate any compiler you want or generate a static CSS file of your choice for the fields that matter!

Making this magic happen is really quite easy. Let’s start with a field:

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

Notice the `‘compiler’=>true`? That’s what sets the flag. Now let’s hook into the fired hook. Add this to your code somewhere.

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

Now what's nifty is you can also pass the auto-generated output CSS to your compiler function. If you do this, you can compile your stuff within your own CSS file. You can also set the 'output_tag' to false to disable redux from auto-echoing a tag in your header.

The hook only fires when a field with compiler set to true is changed. Now you can integrate LESS, SASS, or anything else you may want. The tools are all in your hands.