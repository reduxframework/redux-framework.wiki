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

***
##Arguments
| **Name**       | **Type**                 | **Default**        | **Description**            |
|----------------|--------------------------|--------------------|----------------------------|
| icon           | string                   | icon-question-sign | The icon from the Elusive Icon pack that represents the object where the tooltip will appear,  This happens when the user mouses over (or clicks, if set) the icon. |
| icon_position  | string                   | right  | Choose between `right` or `left.`  The hint icon will appear either to the left of the field title, or to the far right.