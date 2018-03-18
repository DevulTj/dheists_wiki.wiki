![](https://i.devultj.co.uk/tljpth.png)

* _boolean_ "dHeists.bagPickUp" `Player player` `Entity bag`    
    Called when a bag is picked up from the floor.    
    If the hook returns false, the bag will not pick up.
* _boolean_ "dHeists.maskPickUp" `Player player` `Entity mask`    
    Called when a mask is picked up from the floor.     
    If the hook returns false, the mask will not pick up.
* _void_ "dHeists.onAddLoot" `Player player` `String lootName` `Entity bag`    
    Called when a player has just received loot in their bag.
* _void_ "dHeists.onDropBag" `Player player` `Boolean noDrop` `Table bagData`    
    Called when a player has just dropped their bag.
* _void_ "dHeists.onPickUpBag" `Player player` `Table bagData`    
    Called after a player has just picked up a bag. **NOT** the same as "dHeists.bagPickUp"
* _void_ "dHeists.maskEquipped" `Player player` `Table maskInfo`    
    Called after a player has just equipped a mask.
* _void_ "dHeists.maskUnEquipped" `Player player` `Table maskInfo`    
    Called after a player has just un-equipped a mask.
