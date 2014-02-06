If you are receiving the error "Fatal error: Call to undefined function wp_get_current_user()" while writing your code, fear not, the fix is quite simple.

### "To fight the bug, we must understand the bug" - Sky Marshal Tehat Meru
The most common reason for this error message comes from the use of the Wordpress function `current_user_can` before the Wordpress file `pluggable.php` has been properly loaded.  Research of the issue turns up several posts in the Wordpress Codex and other Wordpress related forums.  Some insist it is a Wordpress bug, some suggest sloppy developer coding.  In either case, the problem persists and must be dealt with by the developer.

But what does `current_user_can` have to do with `wp_get_current_user`, you might be asking.  It's all about the order of execution (or thread order, if you prefer).  Wordpress loads `capabilities.php` first, where the function `current_user_can` exists.  `current_user_can` then calls the function `wp_get_current_user`, which exists in `pluggable.php`.  But if `pluggable.php` is not loaded, the call to `wp_get_current_user` fails, and the error we are dealing with appears.  So, why doesn't Wordpress simply load `pluggable.php` with `capabilities.php`?  If you can find an answer to that question, we'd like to be the first to know!  This is why many consider it a Wordpress bug, and not a coding issue.  For whatever reasons, the Wordpress developers have decided upon this particular order of execution, so using any Wordpress capability function that depends on `pluggable.php` until Wordpress has fully initialized is not an option.

Some users on the Wordpress site have suggested editing the `capabilities.php` and including the `pluggable.php` from there.  **DO NOT DO THIS, IT IS BAD!**  Any changes made to the core Wordpress code will be wiped out when Wordpress updates itself, a major upgrade is offered, or upon re-installation of Wordpress itself. 

### "The only good bug, is a DEAD bug!"
Originally, we here at Redux attempted to fix this issue by loading the `pluggable.php` at the start of our code if it was determined `wp_get_current_user` wasn't loaded.  Truth be told, it's a band-aid solution that doesn't fix the problem.  It's also caused other plugins that do not adhere to Wordpress coding standards to rebel.  In other words, it's caused more problems than it's solved.  The solution is to use a hook into the Wordpress action `init`.  Consider the following:

This is an example of a page of PHP code that will not work, producing the "Call to undefined function wp_get_current_user()" error.

```
<?php

?>

```