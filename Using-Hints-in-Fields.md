Hints may be used within fields, displaying a small question mark icon after (or before) the field title. 

![Hints](https://f.cloud.github.com/assets/3412363/2279395/d65c9d6a-9f6d-11e3-9459-94fe1acb3fb7.png)

See the little question mark icon above?  When a user moves their mouse over the icon (or clicks in, optionally), a tooltip will display with additional information you provide.  How do it all work?  Please continue reading.

###A little housework
There are some settings you must specify in the `setArguments` section of the `sample-config.php` file (or whatever you have chosen to name your config file).  The `hints` array.  Should these not be specified, Redux will use the default settings (explain below).  The hints array contains several settings, and a few setting arrays so that the hints feature may be customized as desired.  Each will be explained as we go.

Here is what the default settings would look like:

```
'hints' => array(
    'icon'              => 'icon-question-sign',
    'icon_position'     => 'right',
    'icon_color'        => 'lightgray',
    'icon_size'         => 'normal',

    'tip_style'         => array(
        'color'     => 'light',
        'shadow'    => true,
        'rounded'   => false,
        'style'     => '',
    ),
    'tip_position'      => array(
        'my' => 'top left',
        'at' => 'bottom left',
    ),
    'tip_effect' => array(
        'show' => array(
            'effect'    => 'slide',
            'duration'  => '500',
            'event'     => 'mouseover',
        ),
        'hide' => array(
            'effect'    => 'slide',
            'duration'  => '500',
            'event'     => 'click mouseleave',
        ),
    ),
);
```
I know that code must seem a little intimidating, be really, it is not.  We'll start at the top.

**NOTE:**  These settings are **global**, which means they will apply to all tool-tips on any given panel.
***
##Arguments
| **Name**       | **Type**                 | **Default**        | **Description**            |
|----------------|--------------------------|--------------------|----------------------------|
| icon           | string                   | 'icon-question-sign' | The icon from the Elusive Icon pack that represents the object where the tool-tip will appear,  This happens when the user mouses over (or clicks, if set) the icon. |
| icon_position  | string                   | 'right'  | Choose between `right` or `left.`  The hint icon will appear either to the left of the field title, or to the far right.
| icon_color     | hex string               | 'lightgray' | This argument sets the color of the hint icon.
| icon_size      | string                   | 'normal' | Choose between `normal` (16px) or `large` (18px).  There are the only two sizes that work well with the feature.  Anything else is too small or too big.
| tip_style           | Array                   |  | An array containing the color, shadow, rounded and style properties for the tool-tip.  See the [Tool-tip Style options](https://github.com/ReduxFramework/ReduxFramework/wiki/Using-Hints-in-Fields#wiki-tool-tip-styling-options) below.
| tip_position        | Array                   |  | An array containing the `my` and `at` options, which determines in the placement of the tool-tip in relation to the hint icon.  See the [Tool-tip Positioning](https://github.com/ReduxFramework/ReduxFramework/wiki/Using-Hints-in-Fields#wiki-tool-tip-position-options) section below.
| tip_effect          | Array                   |  | An array containing the `show` and `hide` arrays.  Both arrays contain the tool-tip effect properties.  These include `effect`, `duration`, and `event` for both `` and `show`.  See the [Tool-tip Effects Options](https://github.com/ReduxFramework/ReduxFramework/wiki/Using-Hints-in-Fields#wiki-tool-tip-effect-options) below.

***
###Tool-tip Styling Options
| **Name**       | **Type**                 | **Default**        | **Description**            |
|----------------|--------------------------|--------------------|----------------------------|
| color           | string                  | 'light' | This argument accepts the following colors: `cream`(default), `light`, `dark`, `red`, `green`, `blue`
| shadow         | bool                  | false | When set, this flag determines if a shadow will appear behind the tool-tip.
| rounded           | bool                  | false | When set, this flag determines if the corners of the tool-tip will be rounded. 
| style           | string                  | '' | The argument accepts the following styles, which determines the style in which the tool-tip will be displayed:  `bootstrap`, `tipsy`, `youtube`, `jtools`, `cluetip`, and `tipped`

###Tool-tip Position Options
| **Name**       | **Type**                 | **Default**        | **Description**            |
|----------------|--------------------------|--------------------|----------------------------|
| icon           | string                   | 'icon-question-sign' | The icon from the Elusive Icon

###Tool-tip Effect Options
| **Name**       | **Type**                 | **Default**        | **Description**            |
|----------------|--------------------------|--------------------|----------------------------|
| icon           | string                   | 'icon-question-sign' | The icon from the Elusive Icon
