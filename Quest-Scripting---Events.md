# Quest Scripting - Events

###How to listen to Events

Ok, So now that you have the basics of your Quest Script down, now its time to add functionality to your Quest. 
So the way the Quests operate is based on Events fired from the Sao Mod. All the information you will need is located inside our Events. Here are a list of different events.(Note: most of these events are self explanatory on what they do.)

* onItemPickupEvent - default Mc Usage
* onPlayerInteractEvent - default Mc Usage
* onEntityMountEvent - default Mc Usage
* onPlayerDropsEvent - default Mc Usage
* onPlayerOpenContainerEvent - default Mc Usage
* onPlayerSleepInBedEvent - default Mc Usage
* onPlayerUseItemEvent - default Mc Usage

This list is ever changing and more will be added when more are written up.

###How to use these Events

These events are quite simple to use. With little Scripting knowledge, anyone can script up easily. 
to get started we will first add a new line of code:


*** lua
 function onItemPickupEvents(event, cR)
 --Code code code
 return true
 end
***
