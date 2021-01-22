## Function syntax.
```lua
Encyclopedia.AddTrinket(mod, class, id, wikidesc, name, desc)
```
* `mod`: 'table'. The mod directory.
* `class`: 'string'. The class for your trinket, usually referenced as your mod's name. (optional)
  * **Note**: On smaller mods, it's recommended to leave this argument as nil, so the item gets added to "general mods" instead of occupying a new cateogory in the menu.
* `id`: 'number'. Your trinket's id.
* `wikidesc`: 'table'. Your wiki table for the trinket. (optional)
  * See [here](https://github.com/AgentCucco/encyclopedia-docs/wiki/Creating-Wiki-Descriptions) how to make Wiki descriptions.
* `name`: 'string'. The name of your trinket, used in case the name in the xml causes an [ERROR] tag to display in-game. (optional)
* `desc`: 'string'. The description of your trinket, used in case the description in the xml causes an [ERROR] tag to display in-game. (optional)

## How to add an trinket to the encyclopedia.
You can choose to register your trinket differently depending on how much effort you wanna put into the encyclopedia compatibility.

### Just the trinket with no wiki.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyTrinket = Isaac.GetTrinketIdByName("Funky Trinket")

if Encyclopedia then

MyMod.AddEncyclopediaTrinket = Encyclopedia.AddTrinket

MyMod:AddEncyclopediaTrinket(nil, FunkyTrinket)

end
```

### The trinket with no wiki, but with a name tweak.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyTrinket = Isaac.GetTrinketIdByName("<Funky Trinket>")

if Encyclopedia then

MyMod.AddEncyclopediaTrinket = Encyclopedia.AddTrinket

MyMod:AddEncyclopediaTrinket(nil, FunkyTrinket, nil, "Funky Trinket")

end
```

### The trinket with a manual wiki.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyTrinket = Isaac.GetTrinketIdByName("Funky Trinket")

if Encyclopedia then

MyMod.AddEncyclopediaTrinket = Encyclopedia.AddTrinket

local Wiki = {
  Funky = {
    { -- Effect
      {str = "Effect", fsize = 2, clr = 3, halign = 0},
      {str = "Gives you some massive funk boost."},
      {str = "If you get enough funk boost (20), summon Funky Kong."},
      {str = "+1 Funk point when you are funky."},
    },
    { -- Trivia
      {str = "Trivia", fsize = 2, clr = 3, halign = 0},
      {str = "I made this item because I honestly really like funky kong."},
    },
  }
}

MyMod:AddEncyclopediaTrinket(nil, FunkyTrinket, Wiki.Funky)

end
```

### The trinket with an EID wiki.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyTrinket = Isaac.GetTrinketIdByName("Funky Trinket")

local FunkyDescription = "{{ArrowUp}} Gives you a lot of funk. #If you get enough funk, you will summon Funky Kong."

if EID then

EID:addTrinket(FunkyTrinket, FunkyDescription)

end

if Encyclopedia then

MyMod.AddEncyclopediaTrinket = Encyclopedia.AddTrinket

MyMod:AddEncyclopediaTrinket(
  nil,
  FunkyTrinket,
  Encyclopedia.EIDtoWiki(FunkyDescrption)
)

end
```

### If you have a big mod.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyTrinket = Isaac.GetTrinketIdByName("Funky Trinket")

local FunkyDescription = "{{ArrowUp}} Gives you a lot of funk. #If you get enough funk, you will summon Funky Kong."

if Encyclopedia then

MyMod.AddEncyclopediaTrinket = Encyclopedia.AddTrinket

MyMod:AddEncyclopediaTrinket(
  "Funky Kong Pack (25+ Trinkets)",
  FunkyTrinket,
  Encyclopedia.EIDtoWiki(FunkyDescrption)
)

end
```