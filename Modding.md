# Introduction
Modding is not implemented yet, but stay tuned!

# How to make a Mod

## File Structure
Your mod is going to be a .zip file with contents that look like this:

ModName.zip  
├ [info.json](https://github.com/HazDu/MicroCraftGame/wiki/Modding/#infojson)  
├ icon.png  
└ scripts  
&nbsp;&nbsp;&nbsp;├ init.py  
&nbsp;&nbsp;&nbsp;├ main_loop.py  
&nbsp;&nbsp;&nbsp;├ game_loop.py  
&nbsp;&nbsp;&nbsp;└ ui.py  

### info.json
The info.json file is a file that contains some infos about the mod. It **always** needs to be structured like this:  
(The Values themselves can of course be customized!)

{  
&nbsp;&nbsp;&nbsp;"Name": "Mod",  
&nbsp;&nbsp;&nbsp;"Description": "Cool Mod",  
&nbsp;&nbsp;&nbsp;"Author": "User"  
}
