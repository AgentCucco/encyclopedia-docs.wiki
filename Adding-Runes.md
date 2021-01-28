## Function syntax.
```lua
Encyclopedia.AddRune(itemTab)
```
* **`ItemTab`: 'table'. A table containing the main arguments for the item.**

List of arguments in `ItemTab`:
* [General Pocket item arguments](https://github.com/AgentCucco/encyclopedia-docs/wiki/Adding-Pocket-items)
* ``RuneType``: 'number'. The type of rune you want to add (for autogenerating the sprite).
  * ``0``: Pointy,
  * ``1``: Stubby,
  * ``2``: Black,
  * **Note:** You can add your own rune graphic by using the Sprite argument in ItemTab.

## How to add a rune to the encyclopedia.
You can choose to register your rune differently depending on how much effort you wanna put into the encyclopedia compatibility.

### Just the rune with no wiki.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyRune = Isaac.GetCardIdByName("Funky Rune")

if Encyclopedia then

Encyclopedia.AddRune({ID = FunkyRune})

end
```

### The rune with no wiki or pools, but with a name tweak.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyRune = Isaac.GetCardIdByName("<Funky Rune>")

if Encyclopedia then

Encyclopedia.AddRune({
  ID = FunkyRune,
  Name = "Funky Rune",
  RuneType = 1,
})

end
```

### The rune with a manual wiki.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyRune = Isaac.GetCardIdByName("Funky Rune")

if Encyclopedia then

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
      {str = "I made this rune because I honestly really like funky kong."},
    },
  }
}

Encyclopedia.AddRune({
  ID = FunkyRune,
  WikiDesc = Wiki.Funky,
  RuneType = 1,
})

end
```

### The rune with an EID wiki.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyRune = Isaac.GetCardIdByName("Funky Rune")

local FunkyDescription = "{{ArrowUp}} Gives you a lot of funk. #If you get enough funk, you will summon Funky Kong."

if EID then

EID:addCard(FunkyRune, FunkyDescription)

end

if Encyclopedia then

Encyclopedia.AddRune({
  ID = FunkyRune,
  WikiDesc = Encyclopedia.EIDtoWiki(FunkyDescrption),
  RuneType = 1,
})

end
```

### If you have a big mod.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyRune = Isaac.GetCardIdByName("Funky Rune")

local FunkyDescription = "{{ArrowUp}} Gives you a lot of funk. #If you get enough funk, you will summon Funky Kong."

if Encyclopedia then

Encyclopedia.AddRune({
  Class = "Funky Kong Pack (25+ Runes)",
  ID = FunkyRune,
  WikiDesc = Encyclopedia.EIDtoWiki(FunkyDescrption),
  RuneType = 1,
})

end
```

### If you have a custom display system.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyRune = Isaac.GetCardIdByName("Funky Rune")

if Encyclopedia then

Encyclopedia.AddRune({
  ID = FunkyRune,
  StatusFunc = function(self)
    self.Name = "Funky Mode!"

    return self
  end,
  RuneType = 1,
})

end
```

### If you have a custom unlock.
```lua
local MyMod = RegisterMod("Super Mod", 1)
local FunkyRune = Isaac.GetCardIdByName("Funky Rune")
local FunkyRuneUnlocked = false

if Encyclopedia then

Encyclopedia.AddRune({
  ID = FunkyRune,
  UnlockFunc = function(self)
    if not FunkyRuneUnlocked then
      self.Desc = "Defeat Funky Kong to unlock"
      
      return self
    end
  end,
  RuneType = 1,
})

end
```