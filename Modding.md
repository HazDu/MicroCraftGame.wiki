# Introduction
YES, it's possible! You can mod this game. Of course, you need to know the basics of python, but apart from that, you'll find everything you need to make a cool mod right on this page. And if you can't find something here, well the whole thing is open source, you'll probably find your answer in the source code.

# How to make a Mod

## File Structure
Your mod is going to be a .zip file with contents that look like this:

ModName.zip  
├ [info.json](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#infojson)  
├ [icon.png](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#iconpng)  
└ scripts  
&nbsp;&nbsp;&nbsp;├ [init.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#initpy)  
&nbsp;&nbsp;&nbsp;├ [load.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#loadpy)  
&nbsp;&nbsp;&nbsp;├ [main_loop.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#main_looppy)  
&nbsp;&nbsp;&nbsp;├ [game_loop.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#game_looppy)  
&nbsp;&nbsp;&nbsp;└ [ui.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#uipy)  

### info.json
The info.json file is a file that contains some infos about the mod. It **always** needs to be structured like this:  
(The Values themselves can of course be customized!)

{  
&nbsp;&nbsp;&nbsp;"Name": "Mod",  
&nbsp;&nbsp;&nbsp;"Description": "Cool Mod",  
&nbsp;&nbsp;&nbsp;"Author": "User"  
}

### icon.png
The icon can be in any resolution, but it has to be a .png! In the end, the game itself scales it at 128 x 128 px, so that resolution will work the best.

### scripts
Currently, there are 5 scripts:  
[init.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#initpy)  
[load.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#loadpy)  
[main_loop.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#main_looppy)  
[game_loop.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#game_looppy)  
[ui.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#uipy)  

### init.py
This script ** runs once** every time the game starts. It's useful for initializing variables and showing console messages like: "Your game started with the mod MODNAME loaded!"

### load.py
This script **runs once** if you load the mod in the mod menu. It's like a backup for init.py because init.py would obviously not run until you restart the game. You can use mod_init_trigger() if you already have an init.py file but don't want to paste the code. But of course you can use it for other stuff too. 

### main_loop.py
This script **runs every frame** during the program's runtime.

### game_loop.py
This script **runs every frame** you're actually playing in a world.

### ui.py
This script is basically the same as game_loop.py, but it runs **after** everything else, which is crucial for making UI elements.

## Useful Functions
The game also has some built-in functions, which are pretty handy, so I'm also listing them here:

[mod_init_trigger()]  
[clamp()]  
[point_distance()]  
[tint_image()]  
[button()]  
[background_fill_texture()]  
[text_render_multiline()]  
[render_blocks()]  
[render_chunk_clear()]  
[chunk_add_render_queue()]  
[mouse_get_chunk()]  
[get_chunk_from_coordinates()]  
[get_coordinates_from_chunk()]  

### mod_init_trigger()
This function is designed to go into the [load.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#loadpy) file. It basically just runs the [init.py](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#initpy) file.  
**SYNTAX:** mod_init_trigger(init_path)  
|Argument|Description|
|-|-|
|init_path|Here you need the path to your init.py file. **If you're using this function in load.py you just need to put `<mod>` inside the brackets!**|  

### clamp()
It's just the classic clamp function because I hate to write min(max()).  
**SYNTAX:** var = clamp(value, min, max)
|Argument|Description|
|-|-|
|value|The value to clamp|
|min|The minimum output|
|max|The maximum output|

**RETURNS:** `<float>` clamped value

### point_distance()
You can give this function 2 pixel coordinates, and it calculates the distance (in pixels) between these 2 points.  
**SYNTAX:** var = point_distance(x1, y1, x2, y2)
|Argument|Description|
|-|-|
|x1|Point A x value|
|y1|Point A y value|
|x2|Point B x value|
|y2|Point B y value|

**RETURNS:** `<float>` Distance in pixels

### tint_image()
This function takes an image or surface and an RGBA value. It gives back the image tinted with the color. 🛈 - In this function, the alpha value of the RGBA value gets used to define the tint strength.  
**SYNTAX:** var = tint_image(image, (R, G, B, A))
|Argument|Description|
|-|-|
|image|The image you want to tint (probably a `<pygame.Surface>`)|
|(R, G, B, A)|An RGBA value where A defines the tint strength|

**RETURNS:** `<pygame.Surface>` Given image with applied tint

### button()
This function literally just creates buttons. It's designed to be used in an if statement, which gets true once when the button is pressed. It also has a few options to be customized.  
**SYNTAX:**  
if button(x, y, width, height, image, hover, text, surface, events, x_align, y_align):  
&nbsp;&nbsp;&nbsp;&nbsp;pass  
|Argument|Description|
|-|-|
|x|X position|
|y|Y position|
|width|The width of the Button. (If the button has text and this value is smaller than the text width, it gets automatically corrected)|
|height|The height of the Button. (If the button has text and this value is smaller than the text height, it gets automatically corrected)|
|image|This argument sets the texture of the button so it could be something like: pygame.image.load("assets/button.png")|
|hover|This argument is an RGBA value, that defines with which color and strength the button is tinted while hovering.|
|text|Here you set the text of the button. (Or just `<0>` for no text)|
|surface|The surface on which the button gets drawn on. (For modders most likely `<main.surface>`)|
|events|This needs the event variable of the main loop. (For modders this is `<main.EVENTS>`)|
|x_align|This says how the button is horizontally aligned to the x value. (Can be: `<"L">` `<"M">` `<"R">`)|
|y_align|This says how the button is vertically aligned to the y value. (Can be: `<"T">` `<"M">` `<"B">`)|

**RETURNS:** `<bool>` If the button is pressed

### background_fill_texture()
This function fills your background with tiles of a given image.  
**SYNTAX:** background_fill_texture(image, scale, surface)
|Argument|Description|
|-|-|
|image|This is the texture thats used to fill the background, its something like this: pygame.image.load("assets/background.png")|
|scale|This sets the scale of the image tiles. 1 is default scale.|
|surface|The surface the tiles get drawn on.|

### text_render_multiline()
This function takes a string and performs font.render() and surface.blit automatically. It also has the ability to render multi line strings, aka strings with `<\n>` in them.  
**SYNTAX:** text_render_multiline(x, y, font, text, antialiasing, color, surface, x_align, y_align)  
|Argument|Description|
|-|-|
|x|X position|
|y|Y position|
|font|The font to render the text with. (For modders most likely `<main.main_font>`)|
|text|The text to render. For example: f"Health:\n{var_health}"|
|antialiasing|If antialiasing should be applied to the render. `<True>` `<False>`|
|color|Text color|
|surface|The surface the text gets drawn on. (For modders most likely `<main.surface>`)|
|x_align|This says how the text is horizontally aligned to the x value. (Can be: `<"L">` `<"M">` `<"R">`)|
|y_align|This says how the text is vertically aligned to the y value. (Can be: `<"T">` `<"M">` `<"B">`)|

### render_blocks()
You can give this function a chunk and an array of block coordinates, and it renders these blocks in the given chunk new.  
**SYNTAX:** render_blocks(changed_blocks, chunk)
|Argument|Description|
|-|-|
|changed_blocks|This is an array that contains all changed block coordinates. It could look like this: `<[[0, 1], [3, 4], [5, 0]]>` Yo can also insert `<0>` here, to render the whole chunk, but this is not recommended, because it causes a huge lag spike! For that, you should rather use chunk_add_render_queue().|
|chunk|In here you put the chunk in which the render should be. (There are 9 chunks [0, 1, 2, 3, 4, 5, 6, 7, 8] The chunk in which the player is, is 4, the top left is 0, the top right is 2 and the bottom right is 8. You should know all other chunk indexes from this context) |

### render_chunk_clear()
This function renders a specified chunk completely invisible.  
**SYNTAX:** render_chunk_clear(chunk)
|Argument|Description|
|-|-|
|chunk|In here you put the chunk, that should be rendered clear. (There are 9 chunks [0, 1, 2, 3, 4, 5, 6, 7, 8] The chunk in which the player is, is 4, the top left is 0, the top right is 2 and the bottom right is 8. You should know all other chunk indexes from this context) |

### chunk_add_render_queue()
This function is used to render a whole chunk, not just a few blocks. 🛈 - It takes roughly 5 seconds to render one chunk.  
**SYNTAX:** chunk_add_render_queue(chunk)
|Argument|Description|
|-|-|
|chunk|In here you put the chunk, that should be rendered. (There are 9 chunks [0, 1, 2, 3, 4, 5, 6, 7, 8] The chunk in which the player is, is 4, the top left is 0, the top right is 2 and the bottom right is 8. You should know all other chunk indexes from this context) |

### mouse_get_chunk()
this function gives you a value (`0 - 8`), that defines, in which of the 9 main chunks the mouse currently is.  
**SYNTAX:** var = mouse_get_chunk()  
**RETURNS:** `<int>` The chunk in which the mouse is.

### get_chunk_from_coordinates()
Since thre are 2 ways the 9 main chunks are referenced there needs to be converion. This function takes chunk coodinates and converts them into a chunk index. 🛈 - This function only works proprely with these coordinates: `[[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 0], [0, 1], [1, -1], [1, 0], [1, 1]]`  
**SYNTAX:** get_chunk_from_coordinates(x, y)
|Argument|Description|
|-|-|
|x|The x coordinate of the chunk|
|x|The y coordinate of the chunk|

**RETURNS:** `<int>` Index of the chunk

### get_coordinates_from_chunk()
Since thre are 2 ways the 9 main chunks are referenced there needs to be converion. This function takes a chunk index and converts them into chunk coordinates. 🛈 - This function only works proprely with these indexes: `[0, 1, 2, 3, 4, 5, 6, 7, 8]`  
**SYNTAX:** get_chunk_from_coordinates(chunk)
|Argument|Description|
|-|-|
|chunk|The chunk index of the chunk|

**RETURNS:** `<array>` Coordinates of the chunk

## Useful Variables
These variables are declared in the main function, so if you reference them in the init.py you can just write, for example: my_value = variable, but in any other script you need to do it like this: my_value = main.variable

Paths:  
[GAMEPATH]  
[MODPATH]  

Surfaces:  
[surface]  
[block_surface]  

Important stuff:  
[block_data]  
[loaded_chunks]  
[OX]  
[OY]  
[current_scene]  
[selected_block]  
[chunk_render_queue]  
[EVENTS]

Images:  
[logo]  
[trashbin]  
[explorer]  
[def_img]  
[img_mod_loaded]  
[img_mod_unloaded]  

Cursors:  
[cur]  
[cur_square]  
[cur_hammer]  
[cur_pointer]  
[cur_star]  
[cur_circle]  
[cur_loading]  

Other:  
[main_font]  
