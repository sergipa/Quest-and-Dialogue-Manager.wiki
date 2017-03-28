# Introduction to Quest Manager
There are many games that feature some kind of quest system. Quests can help players know what they have to do to progress the game. They can also be used internally without showing the player any information, so we can keep track of how the player is progressing through our game.

## Examples
_World of Warcraft(Blizzard)_

![](https://github.com/sergipa/Quest-and-Dialogue-Manager/blob/master/docs/World%20of%20Warcraft.png?raw=true)

In World of Warcraft, players can have up to 25 active quests at the same time. In the game, the way to start a quest is through the interaction with either NPC’s(Non player characters), interactive items scattered through the world, using an item in our inventory, and many more. Some of the quests, have prerequisites, that means that the player may need to have other quests completed to accept it, or be above certain level.  Once we have accepted a quest, it will appear in our quest log, where we can manage the quest. In the quest log we can see the name of the quest and its description, we can also see the reward that the player will receive once the quest is completed. We can also select which quests we want to track, show the location of the quest in the map, or abandon the quest. This system shows the players everything they need to know about completing each quest. The quest objectives vary from killing certain objectives, to talking to people, collecting objects, etc… 

_Dark Souls III (FromSoftware)_

![](https://github.com/sergipa/Quest-and-Dialogue-Manager/blob/master/docs/Dark%20Souls.jpg?raw=true)

In Dark Souls III, the player doesn’t have a limit of active quests, quest are usually started by talking to certain NPC’s, picking up certain items, and interacting with some objects. Some quests have prerequisites to start them, usually the prerequisites consist of completing other quests, or NOT completing them. Once a quest has started, the player will NOT receive any notice. All the quests in the game are managed in the background, that means that the player cannot check in a menu if he/she is doing the right thing. The quest objectives vary a lot, some of them consist of defeating certain enemies, others just talking to another NPC. This quest system doesn’t give the players any kind of information through menus of how are they doing, but the system is still there, even though the players never see it.

## Quest Manager

As we have seen in the examples, even if we are not going to show graphically the quests that we create, it’s very useful to have a system that manages them.

The objective: The objective is to create and understand how quests systems work. What we want is a simple Quest System that we’ll use as a base for any kind of game, that is easy to expand, and with quests that can be easily modified by using XML.

The basic features should be:
-Simple Quest structure that will get the data from an XML file.
-Quest Manager that will modify the state of each quest.
-Easy to Understand XML structure to create quests.

### My Proposal:
  Quest Manager:
  * The manager, will use the Quests xml file to create all the quests from the xml data. 
  * The manager will also be responsible of keeping track of all the quests progress.

  Quest:
  * Each quest will have a unique Id to identify it from the rest
  * Each quest will also feature a name and a description, to be shown in-game.
  * A quest might have more than one task or objective.
  * A quest might require to have completed another quest before becoming available, so each quest can have another quest    as prerequisite.

  Objectives/Tasks:
  * A task consist of something the player has to do to advance the progress of a quest. We can simplify all kinds of tasks in 2 numbers, the current progress and the number needed to complete it.

  XML:
  * In the XML each quest will have the following attributes: id,name,description,state(The state of the quest can be: 0 unavailable, 1 available,2 active,3 completed),prerequisite(Id number of the prerequisite quest). Each quest will have at least one child called task, which will have 2 attributes, called: current, and complete.
  * The Quest manager should get as much data from the XML as possible.


# Introduction to Dialogue Manager

Many games feature dialogue. Having dialogue is very useful give information to the player about the world he/she is playing in. Dialogue is also used in RPG’s to make the players feel that they are playing that character, and they are taking the decisions. RPG is the genre that has more complete dialogue systems.

## Example

_Pillars of Eternity(Obsidian Entertainment)_

![](https://github.com/sergipa/Quest-and-Dialogue-Manager/blob/master/docs/Pillars%20of%20Eternity.jpg?raw=true)

In Pillars of Eternity, like in many games of the same genre, the players can interact with NPC’s through dialogue, in this game, players have different options when a conversation starts. Some of the options will allow the players to activate some quests, or to get more information about a certain subject. There is always an option to go back to the last dialogue, and to exit the conversation. Kind of like we saw on Quest Systems, dialogues can also have prerequisites to be used, so if our character has a certain level of intellect, we will be able to access more dialogue options than usual, or if we have certain items we might be able to skip some lines.

## Dialogue Manager
A dialogue system can be as simple as to only allow the player to talk to NPC’s and see what they have to say, without being able to interact. 

The objective: Create a basic Dialogue Manager that we can expand to make it more complex. Our Dialogue Manager, like our Quest Manager, should use an XML file to easily modify certain parts of the text and the structure. This will also help with the translation of our game to other languages. Our dialogue system will work as a tree which we can navigate, having some branches only available if the player meets the requirements.

The basic features should be:
-Dialogue Manager that is able to create dialogue structures from an XML file and allow the player to navigate through it.
-Easy to modify XML.

### My Proposal:
  Dialogue Manager:
  * The dialogue manager should manage the reading of the XML file of the dialogue.  
  * The manager should also be able to save the important dialog options the player chooses, we might want to use that data later.
  * Just like the quests, some dialogue options may only appear once certain condition has been met, we should be able to keep track of any data we need.

  XML:
  * The XML file should have a tree structure, so we can navigate it in a clear way. 
  * Each dialogue option should be differentiated from the rest, and should have an attribute that lets us know what will happen when the player selects that option. Usually one of the options is used to go back in the conversation, so we should be able to set that in the XML.
  * If there is any kind of prerequisite we should be able to set the type and the value in the XML.





## Handout and Solution(only quest manager)
[Handout and Solution](https://github.com/sergipa/Quest-and-Dialogue-Manager)
