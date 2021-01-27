## Adding an Item to the Encyclopedia.
```lua
Encyclopedia.AddItem(itemTab)
```
* Adds an item to the 'Items' encyclopedia menu.
* See [Adding Items](https://github.com/AgentCucco/encyclopedia-docs/wiki/Adding-Items) to learn how to use it.

## Adding a trinket to the Encyclopedia.
```lua
Encyclopedia.AddTrinket(itemTab)
```
* Adds a trinket to the 'Trinkets' encyclopedia menu.
* See [Adding Trinkets](https://github.com/AgentCucco/encyclopedia-docs/wiki/Adding-Trinkets) to learn how to use it.

## Adding a pocket item to the Encyclopedia.
```lua
Encyclopedia.AddPocketItem(itemTab, etype)
```
* Adds a pocket item to the 'Pocket Items' encyclopedia menu.
  * Also autogenerates a new tab if there wasn't one related to etype.
* See [Adding Pocket Items](https://github.com/AgentCucco/encyclopedia-docs/wiki/Adding-Pocket-Items) to learn how to use it.

## Adding a card to the Encyclopedia.
```lua
Encyclopedia.AddCard(itemTab)
```
* Adds a card to the 'Card' encyclopedia submenu in 'Pocket Items'.
* See [Adding Cards](https://github.com/AgentCucco/encyclopedia-docs/wiki/Adding-Cards) to learn how to use it.

## Adding a rune to the Encyclopedia.
```lua
Encyclopedia.AddRune(itemTab)
```
* Adds a rune to the 'Rune' encyclopedia submenu in 'Pocket Items'.
* See [Adding Runes](https://github.com/AgentCucco/encyclopedia-docs/wiki/Adding-Runes) to learn how to use it.

## Adding a pill to the Encyclopedia.
```lua
Encyclopedia.AddPill(itemTab)
```
* Adds a pill to the 'Pill' encyclopedia submenu in 'Pocket Items'.
* See [Adding Pills](https://github.com/AgentCucco/encyclopedia-docs/wiki/Adding-Pills) to learn how to use it.

## Adding a new itempool to the Encyclopedia.
```lua
Encyclopedia.GetItemPoolIdByName(name)
```
* Returns an id matching the 'name' used.
* `name`: 'string'. The custom name for your pool.
  * Names matching the vanilla syntax are preferred. (Ex. "POOL_SWINE_BEGGAR".)

## Adding a new itempool sprite to the Encyclopedia.
```lua
Encyclopedia.RegisterSprite(gfxroot, anmtoplay, anmframe, newspr, layer)
```
* Returns a Sprite() object.
* `gfxroot`: 'string'. The root for your anm2. (Ex. "gfx/ui/swine_beggar_icon.anm2".)
* `anmtoplay`: 'string'. The animation you want to play. (optional)
* `anmframe`: 'number'. The frame you want your anm2 to play. (optional)
  * Note: Remember anm2 frames start at 0, not 1.
* `newspr`: 'string'. The root for your png. (optional) (Ex. "gfx/ui/icons/swine_beggar_icon.png".)
* `layer`: 'number'. The layer you want to replace with your png. (optional)
  * Note: Remember anm2 layers start at 0, not 1.

```lua
Encyclopedia.AddItemPoolSprite(id, sprite)
```
* Adds a new itempool sprite to the Encyclopedia, linked to the id.
* `id`: 'number'. Your custom pool id. (Generated with Encyclopedia.GetItemPoolIdByName().)
* `sprite`: 'sprite'. Your custom sprite object. (Either manually generated, or with Encyclopedia.RegisterSprite().)

## Autogenerating a Wiki table.
```lua
Encyclopedia.EIDtoWiki(desc, title)
```
* Returns a table in Wiki format.
* See [Creating Wiki Descriptions](https://github.com/AgentCucco/encyclopedia-docs/wiki/Creating-Wiki-Descriptions) to learn how to use it.