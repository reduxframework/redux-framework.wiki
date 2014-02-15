So you have this really cool Theme or Plugin.  And of course you love Redux because - let’s face it - who doesn’t?  You understand how the Redux plug-in works, but the concept of a theme or plugin installing another plugin escapes you, or perhaps you don’t really care for [TGM](http://tgmpluginactivation.com/) or any of its variations.  What are you to do?
 
You've come to the right place.  Embedding Redux into your theme or plugin is as easy as 1, 2, 3.  You might be wondering, what if your client also installs the Redux plugin?  Will it conflict?  The answer is no.  Even better, the Redux plug-in will **always** supersede your theme’s require of Redux.  This means your clients could - hypothetically - receive updates to Redux without any theme update from you.  Pretty cool, eh?

Let's begin, shall we?

## Step 1: Get the Source
There are a variety of methods in which to acquire the Redux Framework source code.  Please refer to the [Getting Started] guide. We’ll go over a few more advanced git methods. It’s important for you to choose a name for the folder Redux will be contained within now, as it may be difficult to alter it later. You can place redux in any folder, in any path (such as ~/admin or ~/framework). Just make sure you’ve decided where it should go.

### Cloning the Repository Using Git
Installation through Git allows you to ensure that you always have the latest version of Redux. Our master branch is designed to be our most stable, up-to-date code, so grabbing it will result in the best possible experience for your customers. If you aren’t familiar with Git, this method can be a bit daunting, so we recommend that beginners read [Git Immersion](http://gitimmersion.com/). For those who might want a more thorough understanding of Git, another great resource is [Pro Git](http://www.git-scm.com/book). Moving on, here is how you would clone the master branch of Redux from your Linux command line:

```
cd my-project
git clone https://github.com/ReduxFramework/ReduxFramework.git ReduxFramework
```

This will clone the repo into a folder called ReduxFramework. Feel free to move this anywhere, just remember where you stored it. Once this is done, you may move on to step 2.

### Cloning the Repository as a Git Submodule
Git submodules are a powerful tool which allows you to easily include a third-party project in your own while still treating them as two separate projects. Rather than give you an in-depth explanation as to the benefits and use of submodules, we recommend you take a moment to read through the [submodules page](http://git-scm.com/book/en/Git-Tools-Submodules) in the official Git documentation. Once you’re ready to dive in, the following command will allow you to clone Redux as a submodule:

```
cd my-project
git submodule add https://github.com/ReduxFramework/ReduxFramework.git ReduxFramework
```

This will clone the repo into a folder called ReduxFramework. Unless you want to figure out how to rename a submodule (pain), we’d suggest you choose a folder name before you run this command. Just change the last string, in this case ReduxFramework, to the relative path you desire. Once this is done, you may move on to step 2.

## Step 2: Include the framework and/or sample config file
Simple, elegant, easy:

```php
<?php
if ( !class_exists( 'ReduxFramework' ) && file_exists( dirname( __FILE__ ) . '/ReduxFramework/ReduxCore/framework.php' ) ) {
	require_once( dirname( __FILE__ ) . '/ReduxFramework/ReduxCore/framework.php' );
}
if ( !isset( $redux_demo ) && file_exists( dirname( __FILE__ ) . '/ReduxFramework/sample/sample-config.php' ) ) {
	require_once( dirname( __FILE__ ) . '/ReduxFramework/sample/sample-config.php' );
}
```

Be sure to update the relative path in relation to the file you run this code in May we suggest you place this right in you functions.php file at the top?
 
Now here’s the magic. What if a user has Redux installed all on their lonesome via a plugin? Well guess what, your theme now is using that plugin class, not the embedded version you may have! In other words, it will just work out of the box. The plugin gets included first, so your reference to include your own framework.php will get skipped over. Meaning the plugin can be updated by the user forever, and your theme gets the benefit without you pushing any code! Nifty, huh?!