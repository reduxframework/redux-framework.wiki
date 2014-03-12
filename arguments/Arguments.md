### Moved to: http://docs.reduxframework.com/category/redux-framework/arguments/

Redux comes with a variety of arguments, or options to set for your project.  The following list details each configurable argument.

## opt_name
Default: `redux_demo`

The variable where data is stored in the database.  Also the global variable name.

## global_variable
Default: empty

Sets a different name for the global variable, in place of the `opt_name` variable.

## display_name
Default: `$theme->get('Name')`

Name that appears at the top of the options panel.

## display_version
Default: `$theme->get('Version')`

Version number that appears at the top of the options panel.

## menu_type
Default: `menu`

Options: `menu` or `submenu`

Specifies whether or not the admin menu is displayed.

## allow_sub_menu
Default: `true`

Specified whether or not the sections below the admin menu are displayed.

## menu_title
Default: `Sample Options`

Label displayed when the admin menu is available.

## page_title
Default: `Sample Options`

Title used on the panel page.

## google_api_key
Default: empty 

[Get a Google Developer API Key](https://developers.google.com/fonts/docs/developer_api) 

Key used to request Google Webfonts. Google fonts are omitted without this.

## dev_mode
Default: `false`

Enables or disables the developer mode.

## customizer
Default: `true`

Enables or disables basic Wordpress customizer support.


## page_priority
Default: `null`

Sets where the menu appears in the admin area.

## page_parent
Default: `themes.php`

For a full list of options, visit: http://codex.wordpress.org/Function_Reference/add_submenu_page#Parameters

## page_permissions
Default: `manage_options`

Sets the permission required to access the options panel.

## menu_icon
Default: empty

Specify a custom URL to an icon.

## last_tab
Default: empty

Forces the the panel to open at the specified tab.

## page_icon
Default: `icon-themes`

Icon displayed in the admin panel next to the menu title.

## page_slug
Default: `_options`

Page slug used to denote the options panel.

## save_defaults
Default: `true`

Saves the default values on load to the database before save changes is clicked.

## default_show
Default: `false`

Enables or disables whether or not the field's default value is displayed.

## default_mark
Default: empty

The symbol to print by the field's title if the default value is shown.

## transient_time
Default: `60 * MINUTE_IN_SECONDS`

The amount of time to assign transient values.

## output
Default: `true`

Global shut-off for the framework's dynamic CSS output.  Google fonts output will also be disabled.

## output_tab
Default: `true`

Allows dynamic CSS to be generated for customizer and google fonts, but stops the dynamic CSS from printing to the page head.

## update_notice
Default: `true`

Set whether or not Redux will display an admin notice when a new build is ready for download.  This feature is only available when `dev_mode` is set to `true`.

## intro_text
Text to be displayed above the options panel.  Optional.

## footer_text
Text to be displayed below the options panel.  Optional.