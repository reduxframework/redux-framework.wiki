Most of the time, options for your theme or plugin will be set via the options panel.  But what if you have a need to update an option someplace else?  Perhaps an option would need to be changed behind the scenes, based on certain conditions, can it be done?

You better believe it!

===Setting it all up===
The Redux core includes a function titled `set`, which allows one to change any option on the fly.  But to access this function we need to make one small change to your config file (sample-config.php by default, and what we'll use in this example).

In the sample-config.php file, toward the bottom is the line `new Redux_Framework_sample_config();`.  This is where the sample-config creates an object itself.  We'll need to assign this object to a global variable.

Replace this line:
```
new Redux_Framework_sample_config();
```

with these lines:
```
global $sampleReduxFramework;

$sampleReduxFramework = new Redux_Framework_sample_config();
```