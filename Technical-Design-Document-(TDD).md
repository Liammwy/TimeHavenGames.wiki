# OVERVIEW
**Platform:** PC

**Engine:** Unreal Engine 5.3.2

**Source Control:** Github

**Input:** Gamepad and Keyboard support.

**Player Count:** 1 (Single-Player)

# CODING STANDARDS
When working with Unreal Engine's Blueprint Logic, following coding standards helps maintain clarity, consistency and ease of collaboration. During our development stages, we have organized and structured the blueprints in a way that its readable and understandable for anyone who views it. Here are some of the coding practices that are followed here to keep things professional:

1) Usage of Clear/Descriptive Names: Naming the variables, nodes and functions clearly to reflect their purpose. For example, use _PlayerHealth_ instead of _HP_. 

2) Consistent Layout: Keeping your nodes aligned for better readability. Having consistent spacing and alignment helps in quickly understanding the flow of logic. 

3) Modular Design: Creating Custom events and functions for certain repetitive tasks, that keeps our main graph clean and concise. We strive to divide complex logic into smaller reusable components, essentially allowing to manage and debug our blueprints.

4) Documentation: Keeping track of blueprints with the help of comments and descriptions is very important for a team project. Maintaining external documents for advanced systems with the required explanations is also something that we strive to setup.

By following these primary standards, our goal is to produce a game that includes the appropriate description, comprehensive documentation, and well-commented Blueprint logic. This ensures that our development process remains clear and accessible, not only for our current team but also for any future collaborators. 

## EVENT DISPATCHERS
Event Dispatchers are an efficient way for one object to send a signal to many other objects at once, without requiring the signal sending object to explicitly know each object it is communicating to.

[This short video explains how they work in UE5.](https://youtu.be/5GYsTTcGGJo)

## COLLISION DETECTION
There are many cases when we want some behaviour triggered by the player's hitbox entering/exiting a collider. Bad practice is to simply cast the found object in OnCollisionEnter/Exit to BP_ThirdPersonCharacter, which assumes that object will always be the player. It's better to grab a reference to the player's capsule collision on BeginPlay, and directly check the overlapped component == the hitbox.

![image](https://media.discordapp.net/attachments/842011638440919040/1346119802418102312/image.png?ex=67c70742&is=67c5b5c2&hm=c0eead2937a4a9fcc3ec9ffbe32c99a3da5e24508703f697f6f736e521772157&=&format=webp&quality=lossless)

![image](https://media.discordapp.net/attachments/842011638440919040/1346119744985501760/image.png?ex=67c70734&is=67c5b5b4&hm=6047712996417acc75730b51a4bdb5c1eb8d187d5ad0cabbbd56c720051cc2b8&=&format=webp&quality=lossless)

![image](https://media.discordapp.net/attachments/842011638440919040/1346119436678991995/image.png?ex=67c706eb&is=67c5b56b&hm=9ee02c80a62a477f3c054d286751b36a30d086606573a2337bfda93b7ccf3fa0&=&format=webp&quality=lossless)

# LEVEL BUILDING

## LEVEL ELEMENTS SETUP
* Checkpoints: Respawn points for the player on death. They point the player in the direction shown on the blue arrow (indicated in game) and reset the camera to ensure the user is always shown the correct forwards direction to proceed. This is controlled by the child component FacePlayer.

![image](https://cdn.discordapp.com/attachments/842011638440919040/1345884199487410290/image.png?ex=67c62bd6&is=67c4da56&hm=4c221588a1aafaada2d2fb9b2e20745f24068ac976a0f4977306936697bf4c34&)


* Land Chunks: Used to build the land geometry for levels. Please use these Blueprints instead of placing Static Mesh actors directly, because this lets us make changes to every chunk instance at once!

Found in: /Content/Blueprints/Level/LandChunks

![image](https://media.discordapp.net/attachments/842011638440919040/1345091134749413407/image.png?ex=67c3493d&is=67c1f7bd&hm=ebe6723cfb25579462a992c4ed5ddd667b6864bab122d079144341da9653f640&=&format=webp&quality=lossless)

* Trees: Similar to land chunks above, when placing trees please use the blueprints in /Content/Blueprints/Level/Decorations which are set up with custom collision (so player can't use tree to break level design)

![image](https://media.discordapp.net/attachments/842011638440919040/1345092503761850498/image.png?ex=67c34a83&is=67c1f903&hm=461659022c48cdad0e2e549b8c45e58a3d0a6d9014a3f7a1ab2c18fc43857060&=&format=webp&quality=lossless)

* Talking NPCs: Talking Snowmen, Penguins and Signposts all use the same BP, BP_TalkingNPC. Found at /Content/Blueprints/Level/BP_TalkingNPC. Use the Visuals Type Enum field to set its appearance.

![image](https://media.discordapp.net/attachments/842011638440919040/1345093368945971200/image.png?ex=67c34b51&is=67c1f9d1&hm=76a3b8bedac264c5aced3893de13e75d1e3d9b0c42a67a2289be72362861f02e&=&format=webp&quality=lossless)

* Moving Path Objects: Any Actor can be set up to move along a custom set path using the BP_MultiPatrolPath Blueprint in /Content/Blueprints/Level/Spikes/BP_MultiPatrolPath. This uses a spline to send objects either one way (warping back to the start on reaching the end) or 'Ping Pong' (reverse direction when reaching the end) along a path with any number of points. Multiple actors can be assigned to follow the path.

![image](https://media.discordapp.net/attachments/842011638440919040/1345093719921004688/image.png?ex=67c34ba5&is=67c1fa25&hm=45e4eb42c6f2a90be7c9b8b30e2296dc3dafbf46dbd15b557e3f22eeef287753&=&format=webp&quality=lossless)

* Torches: Torches can be ignited using Fire Breath. They can be rigged so igniting one or several torches together can trigger level events. The torch event logic is split between several BPs for modularity, so new events we make can be built with new BPs without affecting existing assets.

BP_FireBreathTorch: The torch itself.

BP_TorchEventManager_MultiTorch: Tracks the ignition state of multiple torches, and when they are all lit, fires an event to a BP_TorchEventListener Actor.

BP_TorchEventListener: Runs the logic for an event triggered by torches.

To set up a torch event in a level, place a BP_TorchEventManager_MultiTorch actor and your desired child of BP_TorchEventListener in the level. Ensure Torch/Event Listener references are set up on the Manager (see below).

![image](https://media.discordapp.net/attachments/842011638440919040/1345095958148419685/image.png?ex=67c34dbb&is=67c1fc3b&hm=43d59098b6da30d3e56241ecc6e83866be99b31538e0b0d3c093acc88d14a907&=&format=webp&quality=lossless)

To make new torch events in future, make a child actor of BP_TorchEventListener. Then, override its 'Respond To All Torches Ignited' event (see below).

![image](https://media.discordapp.net/attachments/842011638440919040/1345096087119073390/image.png?ex=67c34dd9&is=67c1fc59&hm=cfb9bfb3ec1602d1e8b916273d185552fc0dd279f08a6a95d0681800fa9eb68a&=&format=webp&quality=lossless)

## Hazards and Environmental Challenges
In keeping with the game's aesthetic and design philosophy, we have carefully implemented hazards that enhance challenge while maintaining visual and mechanical consistency. These hazards are designed to test player reflexes, timing, and decision-making, ensuring that each level presents meaningful obstacles.

**Spikes (Icicles) – Instant Death Mechanic**
Spikes in the game take the form of sharp icicles, blending seamlessly with the environment while serving as an immediate threat to the player. If the player comes into contact with spikes, they will instantly die and be sent back to either the start of the level or the last activated checkpoint, depending on their progress.

The placement of these icicles varies:

* Static Icicles – Found in specific areas such as floors, walls, or ceilings, these act as permanent environmental hazards.
* Moving Icicles – Some spikes are attached to moving platforms, adding an extra layer of difficulty by requiring the player to time their jumps carefully.
* Falling Icicles – A unique hazard we have experimented with, larger icicles break loose and fall when the player approaches. **These serve two functions:**
* If the player is caught underneath, they will be instantly killed.
* However, if timed correctly, they can be used as falling platforms, allowing the player to jump on top before they hit the ground.
This mechanic is intended to work alongside the time-slow ability (currently under development), allowing players to strategically navigate falling icicles in high-difficulty sections.

**Kill Volumes – Preventing Infinite Falls**
To prevent soft-lock scenarios where the player falls indefinitely, Kill Volumes have been implemented. These invisible zones serve as a safeguard against leaving the playable area. If the player misses a platform or falls beyond a designated boundary, they will be reset to the last checkpoint in the same way as a standard death. This ensures smooth gameplay flow while preventing frustration caused by unintended infinite falls.

**Falling Platforms – Level and Obstacle Dynamics**
Falling platforms play a crucial role in level design and have been tested in two main formats:
1. Standard Level Dynamic:
Platforms naturally crumble or collapse a few seconds after the player steps on them.
These can be used for sequences requiring quick movement or precise jumps.
2. Obstacle-Based Dynamic:
These take the form of icicles or rock formations, breaking away as soon as the player touches them.
Unlike the standard version, these platforms often have intended failure points, requiring the player to find alternate routes or time jumps perfectly.
By integrating these hazards thoughtfully, we ensure that each obstacle feels intuitive, challenging, and rewarding, while maintaining the game’s winter-themed aesthetic.

# PLAYER ANIMATION

Unreal Engine 5's Animation Blueprints and system offers powerful tools for creating and managing complex animations in our game. Down below are the listed key methods and techniques that are utilized for setting up the player's animation aspect:

1) Visual Scripting: Animation Blueprints use a node-based interface that lets you create and modify animations through a visual editor, making it accessible even for those who are not familiar with traditional coding.

2) Event Graph: This section allows you to implement custom logic that interacts with animations, such as handling inputs, triggering events, and updating animation states based on game conditions.

3) State Machines: These manage different animation states (like idle, walk, run) and the transitions between them, ensuring smooth and responsive character movements.

4) Animation Graph: This part of the blueprint is where you blend various animations together, control the flow of animation sequences, and manage the intricacies of character movements.

5) Live Preview: You can see the results of your animation changes in real-time, which helps in fine-tuning and debugging the animations.

6) Blend Spaces: These are a key feature within animation blueprints that allow for smooth transitions between different animations based on player inputs or other variables.

With all the mentioned features, it accomplishes the task of creating a robust and flexible animation system for our game.


# PROGRESSION DATA

**Game Instance:**
Utilisation of the main Game Instance will allow for the carry over of information and data pertinent to the through game progression and form the bulk of the data that will form the Player profile and Save Game collection.

**Level Access:**
A key area which will require the cross game data integrity, will be the access to the progressive and subsequent levels. Especially through the earlier stages where the access to certain levels is restricted until the player has learnt the necessary skills, or have the necessary achievements in order to complete the level wishing to be accessed.  

# UI
**All UI Screens:**
Splash Screen
Main Menu
Loading Screen (not currently in use)
Game screen
Pause menu
Settings menu (not currently in use)

You find this within the ThirdPersonCharacter, and can add new ones using the "Create Widget" function.

## UI GLYPHS
Glyphs are in-text pictures of input commands, used for player prompts.

<img src="https://media.discordapp.net/attachments/842011638440919040/1345076406744383519/image.png?ex=67c33b85&is=67c1ea05&hm=328afa16c7f41824f25056a5ae366792d9141ba52d123eab189d84b1a8b37bf0&=&format=webp&quality=lossless" width="400">


To use glyphs within NPC dialogue:

" > " = right face button

" < " = left face button

" £ " = top face button

" $ " = bottom face button

" % " = right bumper

" · " = left bumper

" ~ "  (PLACEHOLDER FOR ANOTHER INPUT)

" @ " (PLACEHOLDER FOR ANOTHER INPUT)


# AUDIO

FMOD is a powerful audio middleware that integrates seamlessly with Unreal Engine, offering a range of benefits for developers. It provides us a comprehensive suite of tools for creating, implementing and managing complex audio system. This involves the support for 3D audio, environmental effects, and interactive music. 

Unreal has a plugin that allows us to use FMOD's audio directly within the engine. Therefore, its integration simplifies the process of implementing audio systems and ensures compatibility with Unreal's Workflow. FMOD has detailed documentation and a supportive community, making things easy for troubleshooting issues and gaining best practices for sound implementation.

## BASIC FMOD GUIDE:

https://uweacuk-my.sharepoint.com/:w:/g/personal/james2_dempsey_live_uwe_ac_uk/EU_8OCGqtqxIo-d4ImoPyPMBbsZP0MyNAWXk7p6NCkkU4w?e=ixb9jm

# SAVE DATA
## Save Game System Overview

The save game system ensures that player progress and game state are preserved between sessions. This involves capturing relevant data, storing it securely, and retrieving it accurately upon game load.​

## Role of GameInstance

The GameInstance bp_GlobalGameInstance class serves as a persistent manager throughout the game's runtime:​

** Persistence Across Levels:** GameInstance remains active across level transitions, making it ideal for storing data that needs to persist during a single play session. For example, player statistics or inventory can be managed here.​

** Session-Limited Data:** It's important to note that while GameInstance persists during gameplay, it does not retain data after the game is closed. Therefore, it's not suitable for long-term data storage.​

## Role of SaveGame

The SaveGame class is designed for long-term data persistence:​

** Persistent Storage:** SaveGame allows data to be written to disk, ensuring it can be retrieved even after the game is closed and reopened. This is essential for saving player progress, settings, and other critical information.​

** Data Management:** By creating a custom SaveGame class, we can define specific variables to store, such as player location, unlocked assets, and game settings. This class acts as a blueprint for the data we want to save.​

## How We Implemented Our Save System
To ensure persistent game data, we created a custom SaveGame class, leveraging structs as the primary method of organizing and storing data. Using structs allows us to group related information into a single structure, making data management more efficient and scalable.

## Saving Data:
**Data Collection**
* The GameInstance acts as a session manager, maintaining key gameplay data across level transitions.
* When a save is triggered, relevant data is pulled from various components and stored within our structured SaveGame object.

**Struct-Based Data Organisation**
* Instead of saving individual variables directly, we structured our data using Unreal Engine structs, grouping relevant elements like player stats, abilities, and game progression into a single, organised format.
* This approach minimises redundancy, simplifies data handling, and ensures that adding new data fields remains straightforward.

**Writing to Disk**
* Once the necessary data is assigned to the SaveGame struct, we use the Save Game to Slot function to store it persistently. This ensures that when the game is reopened, all progress and settings remain intact.
## Loading Data:
**Retrieving Save Data**
* At launch or level load, we use Load Game from Slot to fetch the stored data from disk.
The saved struct is then applied back to the GameInstance, repopulating all key variables.

**Applying Data**
* Rather than manually reassociating each saved variable, we extract the struct data and apply it in bulk.
* This maintains efficiency and allows for easy modifications without disrupting the core save/load process.

## Future Development: Dynamic Struct-Based Level Management
To further enhance efficiency, we are planning a system that generates a dynamic struct at pre-runtime, based on the levels available within the project directory. This system will allow us to:
* Automatically detect and register new levels without manual configuration.
* Store level-specific data, such as completion status, unlock conditions, and player progress, in a structured format.
* Ensure that additional levels seamlessly integrate into the save system without requiring extra work for association or linking.

By implementing this dynamic struct approach, we maintain a lightweight, modular, and future-proof save system, allowing for smooth game expansion without performance overhead.

# Camera

## Spline Camera
The new camera system operates by moving along a spline. The spline is simply the path that it follows it moves around. It will be fixed on the location of the player character whilst also maintaining a movement lag making the camera act in a move cinematic way. 

To set up this new camera system you need to 

1) Drag it into the space you want it to operate in.

2) Set the "Path" to where the player will roughly be walking

3) Move the "Camera Track" within BP_CameraTrack to where you want the camera to move along in respect to the "path" along the level.

4) Move the tigger volumes to where you want to start the new camera system and where you want it to end.

5) DO NOT SET AS MAIN CAMERA - the trigger volumes do that for you.

## Spline Camera Transition Volume

### Description
A volume that makes the transition from the default player camera to spline camera smoother. To use it, level builders must place it at either end of the 2D spline camera sections. When placed it will have a red cylinder in the centre (showcasing the pivot of the volume, but used as **Target** when in play mode) as well as 4 white pillars in the corners of the volume (showcasing the edges/bounds), this can be seen in the diagrams below:

**In Editor Mode**

<img src="https://cdn.discordapp.com/attachments/1291378092002119796/1346132033298235402/image.png?ex=67c712a6&is=67c5c126&hm=bf19c37253d2ead39dfb78ec61c652ff8628891b118146aa4f13bcd65cd1dc99&" width="600">

**In Play Mode**

<img src="https://media.discordapp.net/attachments/1291378092002119796/1346132033692237895/image.png?ex=67c712a6&is=67c5c126&hm=161549e9481dc0e6de94f8927fb9454c4c7c6659be20edebfd88ce1ada0adbd1&=&format=webp&quality=lossless&width=1104&height=526" width="600">

### Variable Setup
Once placed, to ensure functionality, some default variables must be changed/setup based on the requirements:

**Key**
**Name (Variable [Use Case] - Description**

**Actor for Direction** (BP_CameraTrack) [Essential] - The camera used in spline section, to find the direction the player should be looking when entering it. The eyedropper tool must be used to select the required camera

**Entering Volume** (Boolean) [Essential] - Is the volume used as an exit or entrance.

**Lock User Camera Control** (Boolean) [Situational] - Determines if the player should still be able to move the camera in some capacity

**Angle Sharpness** (Float) [Situational] - The cone angle range for the camera when in the volume (will always look at the **Target**, but what leeway does it have)

**Camera Push Speed** (Float) [Situational] - Speed that the volume pushes the camera towards target

### Gameplay 
When playing the game the camera will look at the **Target** (red cylinder) which is placed according to **Actor for Direction** as well as **Angle Sharpness**. This allows the default player camera to be setup/looking in the same direction the 2D spline camera will.