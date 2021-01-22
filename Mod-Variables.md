This mod has some useful functions and variables you can (and should) access at all times.
```lua
Encyclopedia.ItemPools
```
* 'table'. Contains the mod's custom itempool system. It uses custom itempools in order to allow better compatibility with modded pools.
* The table syntax is the same as the ItemPoolType table, but every pool is 1 value higher, to handle table indexes better.
* **[EX]:**
  * `ItemPoolType.POOL_SHOP = 1`.
  * `Encyclopedia.ItemPools.POOL_SHOP = 2`.

- Note: Since the mod is still at an unfinished state, this page might lack some variables.