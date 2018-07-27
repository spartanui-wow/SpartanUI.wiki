[SpartanUI Animated](https://wow.curseforge.com/projects/spartanui_animated?gameCategorySlug=addons&projectID=55589) is a 3rd party addon that animates the health, mana, and casting bars. 

As of 7/27/2018 it is broken.

To fix the addon you must add the following to the top of `Interface\Addons\SpartanUI_Animated\SpartanUI_Animated.lua`


`local DBMod = SUI.DBMod`

