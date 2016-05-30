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


``` lua
 function onItemPickupEvent(event, cR)
   --Code code code
   return true
 end
```

This is our first function of information. For our test quest, this is officially our first step. so we will add this line of code in here like so:

``` lua
function onItemPickupEvent(event, cR)
  if stepLocation == 0 then
   --code code code
   stepLocation = 1
  return true
  end
  return false
end
```

this is to ensure the event being fired is the current step that should be fired. This should ALWAYS return true, however, if it returns false, we will know about it in our QuestGlobals.Class. 

Now lets explain what the parameters "event" and "cR" do.

###What is event and cR?

Event is the event corresponding with the name of your function. so lets say your function name is "onPlayerInteractEvent"
this means the Event that would be passed through would be a special Wrapper class of the PlayerInteractEvent.class.

I will explain in a later tutorial on why we had to wrap all these Events.

Now time to figure out what is "cR" is, 

"cR" or SaoInstanceResource.class is a special class that contains MANY instances of alot of Minecrafts internals. Such as Server data, Sao Mod data, etc. Since Lua has a hard time with certain objects being passed in and creating new instances of them, this was our best approach to grant Quests access to many internals. This gives each quest a near unlimited amount of possiblities with their quests, without the need to work with Java directly. Cool Right?

So now that you know how to add Events(steps), in our next tutorial we will go over how to handle both events and cR. and what each Event contains. but before that, your quest script should look like this.

```lua
local step = 0 -- Sets the step location to default which is 0

local questName = "TestQuest" -- Sets our Name of our Test Quest

local questID = 1234 -- Sets the ID of our Quest(Note: If a conflicting Quest was found during validation, it will ignore it!)

local EventType = luajava.bindClass("io.github.bfox1.SwordArtOnline.api.quest.EventType") -- We are telling LuaJ to bind this to our script so it makes the Script aware of our EventTYpe. otherwise it would not know where to get EventType.

local type = EventType.ITEMPICKUP -- our initialization of this quests default and first Step Type.

function getStepLocation()
 return step
end

function getQuestName()
 return questName
end

function getQuestID()
 return questID
end

function getEventType()
 return type
end

function validate(manager)
  if step ~= 0 then
   return false
  end
  if manager:containsQuest(questID) then
   return false
  end
  if questName == "" then
   return false
  end
  return true
end

function onItemPickupEvent(event, cR)
  if stepLocation == 0 then
    --code code code
    stepLocation = 1
    return true
  end
  return false
end