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

##Border

##Button Set

##Checkbox

##Color

##Color Gradient

##Date

##Divide

##Editor

##Image Select

##Info

##Media

##Multi Text

##Password

##Radio

##Select

##Slider

##Sorter
The sorter enables the user to disable/enable blocks and organize them via drag & drop.

![Sorter Field](https://f.cloud.github.com/assets/1557390/1563394/6c3fb49c-505f-11e3-83a4-3b6446d8edec.png)

###Arguments
| Name     | Type  | Default | Description           |
|----------|-------|---------|-----------------------|
| enabled  | array |         | key =&gt; value pairs |
| disabled | array |         | key =&gt; value pairs |

###Example Declaration
    $my_sortable_elements = array( 
    	"disabled" => array (
    		"placebo" 	=> "placebo", //REQUIRED!
    		"block_one"	=> "Block One",
    		"block_two"	=> "Block Two",
    		"block_three"	=> "Block Three",
    	), 
    	"enabled" => array (
    		"placebo"	=> "placebo", //REQUIRED!
    		"block_four"	=> "Block Four",
    	),
    );   

Notice: the “placebo” array is required. It will not be shown on the option panel, but will be saved to database. You need to filter it our when looping over the output. (http://aquagraphite.com/2011/11/smof-documentation/)

##Spacing

##Switch

##Text

##Textarea

##Typography