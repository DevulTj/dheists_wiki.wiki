![](https://i.devultj.co.uk/tljpth.png)

* _boolean_ "dHeists.bagPickUp" `Player player` `Entity bag`    
    Called when a bag is picked up from the floor.    
    If the hook returns false, the bag will not pick up.
* _boolean_ "dHeists.maskPickUp" `Player player` `Entity mask`    
    Called when a mask is picked up from the floor.     
    If the hook returns false, the mask will not pick up.
* _void_ "dHeists.onAddLoot" `Player player` `String lootName` `Entity bag`    
    Called when a player has just received loot in their bag.
