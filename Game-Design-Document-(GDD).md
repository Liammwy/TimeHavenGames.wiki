# Enfrosted 

# OVERVIEW

_A single-player, third-person action-platformer where you traverse vibrant snowy levels using various powers gained from scarves stolen from snowmen. Collecting runes along the way to unlock hats to customise your character._

**Genre:** 

3D Action-Platformer, Collectathon

**Target audience:** 
Fans of cartoony 3D platformers, particularly those looking for engaging and varied player mechanics (Astro Bot proves there are lots of these, including many without a PS5!), fans of indie games with a chill aesthetic, people who may have been interested by time-based mechanics in games such as Quantum Break or TimeShift and were put off by the gritty tone.

**Setting:** 
A massive snowstorm has engulfed your village and turned everything, and everyone, you loved into snow! You just didn't make it into the cave in time before it hit, however some friendly penguins managed to pull you in to safety, you start in a cave on Penguin training day.

**Gameplay:** 
The player's permanent movement abilities are: Walking, Running, Jump, Double-jumping and Hover. These abilities aid in traversal and exploration. There are 3 temporary abilities gained from scarves (Fire-breath, Super-Jump, Time-slow) that will enable the players to interact with the world and explore new places.

**Art:** 
Radiant and Colourful. Cartoony, as well as soft, character/environment designs with chunky polygons. The minimalistic and abstract nature of low poly art allows us to produce unique and stylized visual designs for both player character and world environment. Should be snowy in theme.


Player
<img src="https://github.com/user-attachments/assets/08eb519a-ce7c-4b72-ba5b-f6400f0c10f9" width="400">

**Audio:** 
Laid-back music and sound effects to assist with platformer type theme. Unique SFX required for each collectible type. SFX required for the player as they perform various key actions (e.g. jumping).

**Save / Load System**
Using structs to organise and contain the variables and states of the character (one for game run and another for overall statistics), we are able to utilise the GameInstance Blueprint to ensure consistency across game levels. The save/load game feature will also be implemented with 3 profile slots, that the player can choose from in order to facilitate long term saving requests allowing the player to leave and return to their game. 
A secondary feature that has arrisen during the development phase of this system, is the ability to manipulate the 'return' point for the player when returning to the hub world, along with their rotation. this would give a more natural feel to the loaded level begining at a more appropriate orientation. 

# STRUCTURE
The game will initially started out in a Tutorial "cave" world, where basic movement mechanics are taught. After completing this tutorial world, the player is the sent to the games Hub world which will initially consist of 3 portals for each of our scarf mechanics, along with a final 4th level that combines all scarf powers into one level.

For beta, our goal is to create 2 levels (the super-jump and fire-breath) along with the tutorial section. After completion of these 2 levels, a cutscene will play showing extra levels are anticipated, however not included in the game.

The diagram below shows the progression between the levels anticipated.

**Tutorial Section:** 
The first world the player is sent too. After the cutscene has played, they are then sent to this level to learn the game controls and simple mechanics through Penguin NPCs.

**Hub Section:**
After tutorial completion, the player is then sent to the hub world. This is the area in which the player can choose which level they would like to play first. Although levels are linear, the player is given the choice of which they would like to play first of their unlocked levels.

**Fire-breath level:**
Fire-breath is one of the scarf abilities, and a level has been created around the use of fire breath using differing mechanics, such as melting blocks, lighting torches or activating geysers. All these mechanics are taught throughout the level.

*Level overview:*
![image](https://github.com/user-attachments/assets/c4ec203e-f899-49d8-b82f-810fd59482bd)
*Torch lighting area:*
![image](https://github.com/user-attachments/assets/96d48205-c305-4ba9-bdae-e2d82ddc0fc1)
*Geyser activation area:*
![image](https://github.com/user-attachments/assets/a9be54fc-c304-4ed0-9b4b-747ac683a837)
*Ice melting section:*
![image](https://github.com/user-attachments/assets/bca69790-a219-4b83-807c-25ae6fd10b71)


**Super-jump level:**
Another scarf ability is superjumping. Through this level the players will gain the ability to super jump to break blocks and jump over many differing obstacles.

*Level overview:*
![image](https://github.com/user-attachments/assets/0f1d13c4-9711-4af0-bcf5-d633db64da9c)
*Breakable blocks:*
![image](https://github.com/user-attachments/assets/3dc31c5a-c42d-4212-8177-3f646b443c26)
![image](https://github.com/user-attachments/assets/3a6fb61a-e3f3-43f1-928f-207f0a884960)
*Obstacles to avoid:*
![image](https://github.com/user-attachments/assets/c69178f3-fc7a-4c2a-944e-271109a19560)

**Hat shop level:**
Hats are found around the map, and players can swap their hat out in this hat shop level. 
*Level overview:*
![image](https://github.com/user-attachments/assets/e07c1106-6c9f-4091-912a-94eebf3a91ef)

**General level layout**
![Uploading newLevelLayout.png…]()

**Collectables:**
*Runes:* Scattered throughout the map, these are the games main "currency" or reason for exploration. Collecting all these runes will unlock a special hat at the end of the level for the player to equip. These runes also give a general sense of where to go.
![image](https://github.com/user-attachments/assets/58bdbb5b-82fc-4a44-8240-961554738ed1)


*Hats:* Hats have two modes, one for "pickupable" and one for "non-pickupable". This allows customisation between if the player is able to collect it straight away, or if all runes within a level need to be collected before having access to this hat.
*Unlocked hat:*
![image](https://github.com/user-attachments/assets/6b36cbe4-91b5-4c6b-aec2-3834396fb308)
*Locked hat:*
![image](https://github.com/user-attachments/assets/f470abf8-ea58-435f-93cb-6c88be9b90ff)

*Jetpack refuelling:* Whilst in the air with your jetpack, refuelling can be achieved which will boost the jetpacks fuel back up to full; allowing for a further flight.
![image](https://github.com/user-attachments/assets/213dc624-93cb-4335-b82b-58d62e3775b9)

*Checkpoints:* These are dotted around the map, and when the player dies they will respawn at their newest checkpoint.
![image](https://github.com/user-attachments/assets/eca66075-982f-4884-a107-1ca7f74b8d38)

**Metagame:**

We encourage the players to pursue certain level sections/challenges by providing rewards.

There's a chance that players could miss a spot while traversing through a level, which now they can replay by finding those alternate routes and discover secret areas. Collecting all the Rune collectibles in a level encourage replayability by offering a cosmetic reward that can be worn at any time. Collecting all hats is an endgame goal, giving players a reason to return to levels and explore them fully.

In a bigger project, this could culminate in an alternative ending (e.g. how Crash 2 handles the Gems)

# GAMEPLAY
## DESIGN PILLARS
* Exploration within linear levels: Each level has a general linear path, but will have branching paths within that in addition to secret rooms and collectibles.
* Completionism: Levels will be fairly straightforward to just get to the end, and the true challenge comes from finding all the hidden Runes and Hats levels contain. As the saying goes, 'Easy to beat, hard to complete'.
* Scarf Abilities: Each level will contain snowmen throughout whose scarves the player can wear, with each scarf corresponding to one ability. More on this below. Tying into previous pillars, a big part of secret finding and completionism will come from experimenting with taking different scarf powers to different parts of the level. Each level should focus on one specific scarf power, though not exclusively use that one scarf.
* Tone: The game will generally evoke a sense of atmosphere and relaxed wonder through pleasant, mystical scenery and music. There will be funny background scenes involving snowmen (and snow penguins?) to prevent things from becoming too drab.

## CONTROLS
![image](https://media.discordapp.net/attachments/842011638440919040/1345083147229991052/image.png?ex=67c341cc&is=67c1f04c&hm=1012d20b7b5a71051a86ab735a25313b0e23eb7d898b4d8c026ffa5a9f0f578e&=&format=webp&quality=lossless)

## ABILITIES

**General Moveset:** 
The player's default moveset consists of walking, running, a normal jump and a double jump and a temporary hover in mid-air.

**Scarf Powers**
Throughout the game are many snowmen, snowmen can be found wearing special scarves that the player can pick-up to gain access to an ability for as long as that scarf is worn.

SCARF POWERS LIST:
* Super Jump: Jump substantially higher than the default jump. This added jumping power can be used to break objects and hit buttons above the player.
* Time Slow: Put the entire world except the player in slow motion whilst the player is moving. This will allow the player to interact with objects in different ways (e.g. jumping on bombs that would otherwise explode, to use them as platforms)
* Fire Breath: Player gets the power to breathe fire, allowing them to destroy certain objects and ignite torches to trigger events.

# UI/UX
A simplistic UI style is the aim for the game. With minimal on-screen distractions at any given time.

*Splash-screen:** When the game first loads up, a splash-screen displaying the plugins used, the game-engine used and our games logo shows is displayed.
![image](https://github.com/user-attachments/assets/1618ce48-135f-4ef2-924d-5c6aeb60c896)

**Starting Menu:** Upon the splash screen finishing, the start menu is then displayed. With options for playing the game, settings, or quitting the game.
![image](https://github.com/user-attachments/assets/d5493667-5b96-49d9-8327-c350bde696aa)

**Tutorials:** Upon interacting with a quest NPC, a tutorial box will be displayed including the name of the NPC, visual on how to skip dialogue, the actual dialogue text, and how many pages of dialogue there are.
![image](https://github.com/user-attachments/assets/4676897b-de76-492a-906f-2247d402ea4b)

**Hover bar:** When hovering, a simplistic progress bar is displayed to show how much fuel is left.
![image](https://github.com/user-attachments/assets/38b999ec-7afe-48ad-9823-1f4da93df5cc)

**Scarf equipped:** When equipping different scarfs, UI will be updated that will show you which ability you have equipped, with the colour of the scarf and text changing based upon the scarf type.
![image](https://github.com/user-attachments/assets/143ebc7a-7e64-4df6-bf67-8d7e36c5d875) 
![image](https://github.com/user-attachments/assets/775f9fd4-d493-45ae-ac3b-1e7201a9623d) 
![image](https://github.com/user-attachments/assets/9fa30232-8142-4a84-b181-bec78eff6160)

**Interaction:** Certain items within the game are able to be interacted with. These items display a pop-up UI that will tell the user how to interact with the item, and in certain cases give more information regarding their use.
![image](https://github.com/user-attachments/assets/9d0a0a37-df18-4675-ad0c-c34162c2a7eb)
![image](https://github.com/user-attachments/assets/6c11542d-94a3-4dff-9ed8-29e61288ad76)
![image](https://github.com/user-attachments/assets/756dadce-01ab-4d6b-9b98-6acbc6aefdd4)

**Item pickup / item yoinked:** Upon picking up a scarf or hat, and losing the scarf to the snowmen, a UI will pop-up showing in blue if it's been collected, or red to indicate it's been taken away.
![image](https://github.com/user-attachments/assets/a79e3bc9-a168-4bcc-b701-5507f1a454aa)
![image](https://github.com/user-attachments/assets/f330c144-bea9-4a54-937c-b22355ff87d6)

**Rune count:** The number of runes you have collected, along with the total number of runes in the level is permanently displayed in the top left corner. Upon collecting a rune, a little snowball will be thrown by the snowman, and upon exploding the rune number will change.
![image](https://github.com/user-attachments/assets/9bc49ea7-ae9c-4226-8ae2-0f7b9e76f4fa)

**Death screen:** Upon dying, the screen quickly fades to black and an ice pun is thrown into the screen, allowing a bit of humour from the mistake of the player. The screen then fades back to the game screen.
![image](https://github.com/user-attachments/assets/9bc49ea7-ae9c-4226-8ae2-0f7b9e76f4fa)

# Camera

**Camera transition**

WIP

# Materials

The materials used in the project are predominantly from the meshes that were designed and textured inside of Blender. All of the materials have no added affects aside from those whose have been modified to work with an ambient occlusion effect.

**Material Physics**

There are materials which have altered physics either through blueprints or through a "Physics Material". This allows the changing of friction levels when you are moving or stationary as well as the restitution - how bouncy the surface is.

# OTHER DOCUMENTATION

* Trello: https://trello.com/b/ARo2c3zZ/time-haven-games
* Assets Completion Tracker: https://docs.google.com/spreadsheets/d/1Q1iqiItRfClTdmVqcyNORHwxZFp-_zGZKpZ9Z0JQsRs/edit?usp=sharing
* Hat Collectibles Tracker: https://docs.google.com/spreadsheets/d/1T4yAQcSuZLq7CYGnwncsCx4--6OvTlz5Z_1gInWGQ4k/edit?usp=sharing
* FMOD Basics Guide: https://uweacuk-my.sharepoint.com/:w:/g/personal/james2_dempsey_live_uwe_ac_uk/EU_8OCGqtqxIo-d4ImoPyPMBbsZP0MyNAWXk7p6NCkkU4w?e=ixb9jm
* Pre-Beta Feedback Tasks: https://docs.google.com/spreadsheets/d/1X2Rk26NzpSfkSEHNnSDO48tsKSQ8ZkYHDgVyM5uYryM/edit?usp=sharing