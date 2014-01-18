Starting from ground zero with a framework is never fun, but let’s see if we can ease your pain. There are several different ways in which you can start using Redux Framework. So let’s get going…

# [Video Tutorials](http://reduxframework.com/video-tutorials/)
A walkthrough of Redux Framework and it's features. Warning, it's 16 mins long.
[![An Intro to Redux](https://secure-b.vimeocdn.com/ts/461/355/461355693_960.jpg)](https://vimeo.com/84469698)

<iframe src="//player.vimeo.com/video/84469698" width="100" height="75" frameborder="0" title="An Intro to Redux" webkitallowfullscreen="" mozallowfullscreen="" allowfullscreen=""></iframe>

# Online Demo
Don’t have the stomach to dive right into code? Want us to prove it’s worth your time? Check out the [online demo of Redux](http://demo.reduxframework.com/wp-admin)… We promise, it will not disappoint!

===


# Step 1: Installing the Framework Plugin
There are a few ways you can install the Redux Framework into your WordPress instance, plugin, or theme. Choose which one best serves you, and then move onto step two.

## Install from WordPress.org
By installing as a WordPress.org plugin you can ensure you and your users always have the most stable version. We suggest you using something like the [TGM Plugin Activation](http://tgmpluginactivation.com/) to activate the plugin in your theme/plugin. Your users will thank you for sure.

**[Download from Wordpress.org](http://wordpress.org/plugins/redux-framework/)**

## Install from the Github Repository
Need to be on the cutting edge? Have a bug we recently fixed and you’re waiting to see if it worked? May we suggest using out Github Repo? Our master branch is designed to be our most stable, up-to-date code, so grabbing it will result in the best possible experience. Our deploy to WordPress.org may be behind 3-5 days from the master branch. If you decide to go this way, there are a few ways in which you can install Redux.

### Github Method 1: Install Using GitHub Master Branch Zip Archive
This is by far the easiest. Just install the zip as a plugin within your WordPress instance. It’s the same as WordPress.org, but with newer code. You’ll still get update notifications. Those will be coming from WordPress.org. If you want to update to a new version of the Github repo, you’ll need to re-install the plugin with a fresh copy.

### Github Method 2: Cloning the Repository Using Git
If you want to stay with the trends, we suggest Git. It will allow you to pull updates from the repo any time you want. There are a few great GUI tools available to make using Git easier. May we suggest Github for Windows, Github for Mac, or SourceTree as fine free utilities? There are many more. But if you want want to be a cool kid, like us, then you need to use a command line git client. Of course, to do so, there’s a bit of a learning curve. If you aren’t familiar with Git, this method can be a bit daunting, so we recommend that beginners read Git Immersion. For those who might want a more thorough understanding of Git, another great resource is Pro Git. Moving on, here is how you would clone the master branch of Redux from your  command line if you are using Linux/Unix:

**NOTE**: *Because Linux is the most popular server distro (and the one we recommend), these guides are told from the point of view of a Linux user. However, the same commands generally apply to all operating systems.*

```
cd my-project
git clone https://github.com/ReduxFramework/ReduxFramework.git
```

This will clone the repo into a folder called ReduxFramework. Place this within your plugin directory which is usually located at: `~/wp-content/plugins/`. Once this is done, you may move on to step 2.

===

# Step 2: Initialize with a New Config File
In order for your new options panel to appear you need to initialize it. The first time working with a new system can be daunting, so we’ve included a sample config file that outlines many of the configurations possible with Redux. If you want the easiest way to get started, this is a great reference! Before we get started, **it is strongly recommended that you never modify the sample-config.php file itself**. Editing it directly will result in a loss of your config should you ever update Redux. Rather, you should copy this file elsewhere and make your modifications there. You have been warned! Once you have **copied the sample-config.php file to a new location**, or decided to throw all caution to the wind and use the sample-config.php file where it resides, you’re ready to require your config file.

**NOTE**: *The sample-config.php file is located at: ReduxFramework/sample/sample-config.php.*
**NOTE**: *Don’t forget to update the path so that it matches the path to your copy!*

```php
<?php
require_once(dirname(__FILE__).'/sample/sample-config.php');
```

Now all you need to do is login to your admin panel and you should see an Options menu appear at the bottom of the WordPress menu!

===

# Step 3: Using the Saved Option Values
So your panel is all nice and neat, and yea it looks perfect… So how do you start using saved values in your theme or plugin? Here’s the magic. We understand the frustrations that come with working through a new system. That’s why we’ve done our best to outline the most common use cases to simplify the process of getting your new project live! Read on!
 
To get started using Redux need to define an `opt_name`. This is a key component in the use of Redux, so don’t forget it! The opt_name variable is how Redux could be used by multiple plugins and themes at once without causing conflicts. For the purposes of this example, let’s say the value of this variable is `test_theme`. Now, if you want to access the data saved by your control panel, you simply need to reference the value from the `$test_theme` global variable. In its default configuration, Redux automagically creates an array of your options and sets it to a variable defined by your opt_name! Pretty cool huh?
 
But what if you don’t want your variable to be your opt_name? Your wish is our command! There’s another argument which can be defined called `global_variable`. When set, this overrides the default name used in creation of the global variable!
 
**NOTE**: *You can also disable the creation of the global variable by setting global_variable to false, but why would you want to do that?*
 
You can use this variable without anything else within your functions.php files and other files, provided your code is not within another function. If if is, PHP has this little annoying limitation where you have to define that variable as global for the function. You can see an example of how to do that below. Essentially, you have to do a `global $test_theme;` within the function before you try to use the variable.
 
Now because WordPress template files (header, footer, archive, etc) are run within a function, you have to massage that variable like we just mentioned. Here’s a full example of what you could do within a function to get your values.

```php
<?php
// Due to a limitations of variables and functions, you must globally define
// variables inside functions.
global $redux_demo; // This is your opt_name.
print_r($redux_demo);
```

# There you go. That’s it!
Start using Redux in your own theme or plugin today. We hope you love it.

## Want a deeper integration?
Do you desire to embed Redux within your theme/plugin? Hop over to the advance configuration area and learn more.

[Learn how to Embed Redux into your theme/plugin](embed)