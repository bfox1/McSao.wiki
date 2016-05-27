
***
# <center> Quests Scripting</center>

### How to Script a Quest

To first understand how to Script a quest, it would be wise to first understand how Lua Works or at the very least 
familiarize yourself with it. Lua is a Light-weight Scripting Language which we are using to Script our Quests. The Library being used is LuaJ. Its primary usage is of course to merge Lua and Java together to be able to use hand in hand. However some features are buggy or purhaps unknown to us yet. 

### What you will need

You will need:
* IDE of course.
* LuaJ Jar which can be found here
* The Sao Api for direct Usage

Keep in mind, the IDE and Sao API are optional as long as you know what your looking for in this document.

###Okay, i got everything, now what?

Now that you are ready to begin scripting(assuming you got your IDE environment setup and ready to begin scripting. 
You must first determine what Quest type your Quest is. 

A list of Quest types are below:
* Boss Type - This is a Primary Quest for Bosses. This is will trigger when the player enters the Room of the Boss.
* Misc Type - This is a Random Quest that can be obtained by any mean, including all Types. These are noted to only be used for small-medium sized Quests and rewards should be kept minimal
* NPC Type - This is a NPC Given Quest.
More to come

Once you have figured out what type of quest it will be. You will now begin the script process.

### Lets begin Scripting our first Quest

First we need to add a few lines to our script for Validation perposes. 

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
```


There, thats alot of code for now. This is how you setup your first basic Quest Script! Save this file as the name of your QuestName. Since mine is TestQuest, we will save the file as TestQuest.lua