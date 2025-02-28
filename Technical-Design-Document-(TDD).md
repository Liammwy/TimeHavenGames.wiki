# OVERVIEW
**Platform:** PC

**Engine:** Unreal Engine 5.3.2

**Source Control:** Github

**Input:** Gamepad and Keyboard support.

**Player Count:** 1 (Single-Player)

**Number of Saved Games:** (NEEDS DECIDING)

**Key Design Principles:** (TO BE WRITTEN)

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

# LEVEL SCENES
(TO BE WRITTEN)

# ANIMATION

Unreal Engine 5's Animation Blueprints and system offers powerful tools for creating and managing complex animations in our game. Down below are the listed key methods and techniques that are utilized for setting up the player's animation aspect:

1) Visual Scripting: Animation Blueprints use a node-based interface that lets you create and modify animations through a visual editor, making it accessible even for those who are not familiar with traditional coding.

2) Event Graph: This section allows you to implement custom logic that interacts with animations, such as handling inputs, triggering events, and updating animation states based on game conditions.

3) State Machines: These manage different animation states (like idle, walk, run) and the transitions between them, ensuring smooth and responsive character movements.

4) Animation Graph: This part of the blueprint is where you blend various animations together, control the flow of animation sequences, and manage the intricacies of character movements.

5) Live Preview: You can see the results of your animation changes in real-time, which helps in fine-tuning and debugging the animations.

6) Blend Spaces: These are a key feature within animation blueprints that allow for smooth transitions between different animations based on player inputs or other variables.

With all the mentioned features, it accomplishes the task of creating a robust and flexible animation system for our game.


# PROGRESSION DATA

**GameInstance:**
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

Unreal has a plugin that allows us to use FMOD's audio directly within the engine. Therefore, its integration simplifies the process of implementing audio systems and ensures compatibility with Unreal's Workflow. FMOD has detailed documentation and a supportive community, making things easy for troubleshooting issues and gaining best practices for sound implementation.#

## BASIC FMOD GUIDE:

https://uweacuk-my.sharepoint.com/:w:/g/personal/james2_dempsey_live_uwe_ac_uk/EU_8OCGqtqxIo-d4ImoPyPMBbsZP0MyNAWXk7p6NCkkU4w?e=ixb9jm


# OPTIONS DATA
(TO BE WRITTEN)

# SAVE DATA
Use of Structs where possible to ensure consistency of information being passed, along with efficiency of such data (reducing duplicates). The BP_Global_GameInstance will be the only game instance used, and as such will be called via event dispatchers and custom functions.
Save Profiles will be created to integrate with the menu structure, allowing for external save data to be created using the GameInstance struct data. 
If time allows, an autosave feature complete with Autosave Icon, may be created if time permits.

# STEAM INTEGRATION
(If we're aiming for a Steam release? NEEDS DECIDING)

# Camera

WIP

The new camera system operates by moving along a spline. The spline is simply the path that it follows it moves around. It will be fixed on the location of the player character whilst also maintaining a movement lag making the camera act in a move cinematic way. 

To set up this new camera system you need to 

1) Drag it into the space you want it to operate in.

2) Set the "Path" to where the player will roughly be walking

3) Move the "Camera Track" within BP_CameraTrack to where you want the camera to move along in respect to the "path" along the level.

4) Move the tigger volumes to where you want to start the new camera system and where you want it to end.

5) DO NOT SET AS MAIN CAMERA - the trigger volumes do that for you.
