# Quest Scripting - onItemPickupEvent

### Function Name

onItemPickupEvent(event,cR)

Ok so lets break down what this event does. 

###Class Name

QuestItemPickupEvent.class

The methods of this class are as follows:

* getPickedUpItem() returns the Item that was picked up
* getItemStack() returns the ItemStack of the picked up item.
* getItemID() returns the ID of the Item. VERY important for comparing items in Lua.
* getPlayer() returns the Player who picked up the Item.

This is all the provided Methods for this Event. and they can all be called by such methods below

```lua

function onItemPickupEvent(event, cR)
  if stepLocation == 0 then
    if event:getItemID() == cR:getItemByName("Elucidator"):getItemID() then
      stepLocation = 1
      cR:sendPlayerMessage("This step has been completed")
      return true
    end
  end
  return false
end
```