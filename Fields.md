* [Border](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#border)
* [Button Set](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#button-set)
* [Checkbox](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#checkbox)
* [Color](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#color)
* [Color Gradient](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#color-gradient)
* [Date](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#date)
* [Divide](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#divide)
* [Editor](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#editor)
* [Image Select](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#image-select)
* [Info](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#info)
* [Media](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#media)
* [Multi Text](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#multi-text)
* [Password](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#password)
* [Radio](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#radio)
* [Select](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#select)
* [Slider](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#slider)
* [Sorter](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#sorter)
* [Spacing](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#spacing)
* [Switch](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#switch)
* [Text](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#text)
* [Textarea](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#textarea)
* [Typography](https://github.com/ReduxFramework/ReduxFramework/wiki/Fields#typography)


***
##Border
Control for setting border properties.

![Border Field](https://f.cloud.github.com/assets/1557390/1563931/a79da478-5068-11e3-9431-2fbb4571edc5.png)

###Arguments
| Name        | Type   | Default  | Description.                                |
|-------------|--------|----------|---------------------------------------------|
| type        | string | 'border' | Controls the field type.                    |
| id          | string |          | Must be unique to all other options.        |
| title       | string |          | Title of item to be displayed.              |
| subtitle    | string |          | Subtitle of item to be displayed.           |
| description | string |          | Description of item to be displayed.        |
| compiler    | bool   | false    | Flag to run the compiler hook.              |
| default     | array  |          | Array of default values. See options below. |

###Default options
| Name        | Type          | Default | Description.                                                     |
|-------------|---------------|---------|------------------------------------------------------------------|
| color       | string        |         | Define the hash of a color to be set as default.                 |
| style       | option select |         | Select the CSS border options of solid, dotted, dashed, or none. |
| width       | option select |         | Select the width of the border.                                  |      

###Example Declaration
    $fields[] = array( 
        'title'       => 'Footer Top Border',
        'desc'        => 'Select the border options for your Footer',
        'id'          => 'footer_border_top',
        'type'        => 'border',
        'all'         => false, 
        'left'        => false,
        'right'       => false,
        'top'         => true,
        'bottom'      => false, 

        'default'     => array( 
          'border-width'     => '2',
          'border-style'     => 'solid',
          'border-color'     => '#4B4C4D',
        ),
    );
***
##Button Set

***
##Checkbox

***
##Color

***
##Color Gradient

***
##Date

***
##Divide

***
##Editor

***
##Image Select

***
##Info

***
##Media

***
##Multi Text

***
##Password

***
##Radio

***
##Select

***
##Slider

***
##Sorter
The sorter enables the user to disable/enable blocks and organize them via drag & drop.

![Sorter Field](https://f.cloud.github.com/assets/1557390/1563394/6c3fb49c-505f-11e3-83a4-3b6446d8edec.png)

###Arguments
| Name     | Type   | Default    | Description             |
|----------|--------|------------|-------------------------|
| id       | string |            | unique string           |
| title    | string |            | Display label           |
| type     | string | 'sorter'   | Controls the field type |
| enabled  | array  |            | key =&gt; value pairs   |
| disabled | array  |            | key =&gt; value pairs   |

###Example Declaration
    $fields[] = array( 
    
    'id'          => 'shoestrap_entry_meta_config',
    
    'title'       => __( 'Activate and order elements', 'shoestrap' ),
     
    'options'     => array(    
      "disabled"  => array (
        "element-one"    => "Element One",
        "element-two"  => "Element Two"
      ), 
    
      "enabled" => array (
        "element-three"  => "Element Three",
        "element-four"  => "Element Four"
      )
    ),
  
    'type'        => 'sorter'
    );

***
##Spacing

***
##Switch

***
##Text

***
##Textarea

***
##Typography