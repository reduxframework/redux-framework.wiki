Redux comes with a variety of options. Here you will find the details for each configurable argument.

# TOC
* [[opt_name|Arguments#opt_name]]
* [[global_variable|Arguments#global_variable]]
* [[display_name|Arguments#display_name]]
* [[display_version|Arguments#display_version]]
* [[menu_type|Arguments#menu_type]]
* [[allow_sub_menu|Arguments#allow_sub_menu]]
* [[menu_title|Arguments#menu_title]]
* [[page|Arguments#page]]
* [[google_api_key|Arguments#google_api_key]]
* [[dev_mode|Arguments#dev_mode]]
* [[customizer|Arguments#customizer]]
* [[page_priority|Arguments#page_priority]]
* [[page_parent|Arguments#page_parent]]
* [[page_permissions|Arguments#page_permissions]]
* [[menu_icon|Arguments#menu_icon]]
* [[last_tab|Arguments#last_tab]]
* [[page_icon|Arguments#page_icon]]
* [[page_slug|Arguments#page_slug]]
* [[save_defaults|Arguments#save_defaults]]
* [[default_show|Arguments#default_show]]
* [[default_mark|Arguments#default_mark]]
* [[transient_time|Arguments#transient_time]]
* [[output|Arguments#output]]
* [[output_tab|Arguments#output_tab]]
* [[domain|Arguments#domain]]
* [[footer_credit|Arguments#footer_credit]]
* [[footer_text|Arguments#footer_text]]
* [[intro_text|Arguments#intro_text]]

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

## page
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
placeholder

## last_tab
placeholder

## page_icon
placeholder

## page_slug
placeholder

## save_defaults
placeholder

## default_show
placeholder

## default_mark
placeholder

## transient_time
placeholder

## output
placeholder

## output_tab
placeholder

## domain
placeholder

## intro_text
placeholder

## footer_text
placeholder

## footer_credit
placeholder
