
![#01](https://user-images.githubusercontent.com/20875155/33781694-e436ba3c-dc55-11e7-825f-0b2a3dddb824.png)

> 1. The *Gear-Button* opens the Settings window where you can set the installation directory for Grim Dawn, I don't want to go through the registry and trigger any virus software, but it's easy enough to do and only required once.
> 1. When that is done you can go to the Filter and you won't see the red text at the top.

![#02](https://user-images.githubusercontent.com/20875155/33781695-e44f66cc-dc55-11e7-83f1-97642958bcb0.png)
---
![#03](https://user-images.githubusercontent.com/20875155/33781696-e46cb704-dc55-11e7-8bfe-66025a26c95b.png)

> 1. ***Filter Name:*** when you change the name it will create a new filter config with the new name, this only works this way while inside the ***Default*** config, any other config will be renamed when changing the Filter Name.
> 1. You can import JSON data with this button. You can find the JSON data I was using for the posted filters at the bottom of this post, just copy it and use the button to import it to the current Filter Config.
> 1. Exporting a Filter Config will save the data in a JSON string that can be pasted somewhere else for others to copy and import.
> 1. These are the Groups for color changes, clicking the + will expand the Group and colors can be changed.
> 1. When you are happy with the results you can save the Filter into a file, the button only shows when the installation directory is set. The filters will go directly into the correct folders.
> 1. Here is every Filter Config, you can switch between configs by using the list button.

---
![#04](https://user-images.githubusercontent.com/20875155/33781693-e41dfc40-dc55-11e7-91ed-56d280f34e96.png)

Some additional notes:
* the **Black** field on the left is to clear the type of a color
* The default config is the same as ***Full Rainbow***, so when you use the *Reset Config* button, it will revert to that.
* that's it, I guess...

## Custom Files (including translated .txt)
> 1. If the included files in the tool are not up to date or you have some tags changed for some reason, you'll want to apply colors to those as well.
> 1. go to your Grim Dawn directory
> 1. create a folder **source**
> 1. inside the source folder create another folder **wanez_tags**
> 1. place the .txt inside, you'll end up with
>> 1. Grim Dawn/source/wanez_tags/tags_items.txt
>> 1. Grim Dawn/source/wanez_tags/tags_ui.txt
>> 1. Grim Dawn/source/wanez_tags/tagsgdx1_items.txt

*The reason for a /source/ directory is, it won't interfere with extracted game files for modders in /resources/ and only one path is required in settings for this to work properly.*

---
## Full Rainbow
<code>{"Affixes":{"Prefixes":{"Magical":"^y","Rare":"^g"},"Suffixes":{"Magical":"^y","Rare":"^g"}},"Items":{"Common":"^w","Magical":"^y","Rare":"^g","Rare: MI":"^l","Epic":"^b","Epic: MI":"^z","Legendary":"^i","Legendary: MI":"^f"},"QualityStyle":{"Common: Style":"^s","Epic: Style":"^a","Legendary: Style":"^p","Common: Quality":"^s"},"Tooltip":{"Misc":{"Attributes":"^f","Special":"^x"},"DirectDamage":{"Cold":"^c","Fire":"^o","Lightning":"^z","Aether":"^a","Chaos":"^p","Acid":"^l","Vitality":"^m","Physical":"^k","Pierce":"^r","Elemental":"^y"},"DamageOverTime":{"Frostburn":"^c","Burn":"^o","Electrocute":"^z","Poison":"^l","Decay":"^m","Trauma":"^k","Bleeding":"^r"}}}</code>

## Basic Highlighting
<code>{"Affixes":{"Prefixes":{"Magical":"^y","Rare":"^g"},"Suffixes":{"Magical":"^y","Rare":"^g"}},"Items":{"Common":"^w","Magical":"^y","Rare":"^g","Rare: MI":"^g","Epic":false,"Epic: MI":false,"Legendary":false,"Legendary: MI":false},"QualityStyle":{"Common: Style":"^s","Epic: Style":false,"Legendary: Style":false,"Common: Quality":"^s"},"Tooltip":{"Misc":{"Attributes":"^x","Special":"^x"},"DirectDamage":{"Cold":"^o","Fire":"^o","Lightning":"^o","Aether":"^p","Chaos":"^q","Acid":"^p","Vitality":"^p","Physical":"^y","Pierce":"^y","Elemental":"^o"},"DamageOverTime":{"Frostburn":"^h","Burn":"^h","Electrocute":"^h","Poison":"^q","Decay":"^q","Trauma":"^k","Bleeding":"^k"}}}</code>
