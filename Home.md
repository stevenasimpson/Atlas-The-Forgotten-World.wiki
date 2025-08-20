## *Atlas: The Forgotten World* - Game Design Document

### Team

Jarrad Marshall: Programmer, Designer  
Ari Zuo: Artist, Programmer, Designer  
James Liu: Programmer, Sound, Art  
Steven Simpson: Programmer, Designer  

---

### Core Concept / Vision 

A top-down puzzle-oriented exploration game, with Metroidvania-inspired exploration elements and resource collection, where the player must overcome obstacles and fully explore the forgotten world.

---

### Theme 

Pixel Art Lost Fantasy

---

### Game Overview 

In *Atlas: The Forgotten World*, ... 

Players are tasked with restoring the fragments of the lost world. In order to collect the scattered World-Cores, they must collect resources, craft upgrades and clear all obstacles in their path.

Atlas is a top-down perspective puzzle game where the main objective is to collect and use the given resources in the correct way to progress through the game map. The map is divided into "levels" with the player transitioning between them, each level is self-contained as its own puzzle, but connects to the larger map. Along the way the player obtains various upgrades which allow them new ways of interacting with their environment, leading to further areas to explore.

Game progression is strictly linear, but the map progression is non-linear. This means that as the player obtains new upgrades, they are required to backtrack to previously completed areas in order to access new paths forward.


#### Fun Aspects

- Engaging storyline
- Exploration of a connected game map
- Restoring and rediscovering a lost world
- Crafting new upgrades

#### Unique Traits 

- Players need to work out what resources need to be collected to overcome an obstacle or craft a new tool
- Players will need to manage what resources they are able to carry
- Players need to fully explore the map, being aware of possible routes to unlock

---

### Goals

- To engage the player in a story which maintains their attention.
- To teach game mechanics without extensive tutorial.
- Creating a control system which is intuitive to learn.
- Create 3-5 different levels each with a unique puzzle or combination of puzzles.
- Have an interconnected game map that allows a sense of non-linear progression.
- A relaxing yet stimulating experience.

---

### Non Goals

- This game is designed to be played once, as such replayability is not a factor.
- This is not a sandbox game where the player is free to create or change the game environment.

---

### Feature List

- Pixel Art Style
- Upgrade-Based Exploration
- Resource Collection and Crafting
- Obstacle Destruction
- Interconnected Game-map
- Limited Time

---

### Sample Users

Friends and family

---

### Demographic / Target Audience

#### Demographic

Casual gaming

#### Target Audience

Under 25

---

### Characters

Atlas: The titular character tasked with restoring the shattered fragments of the world.

---

### Story

The titans have shattered the world and stripped the Gods of their powers. Zeus has tasked you, the titans traitorous kin, with restoring the lost World-Shards and saving this fractured land.

---

### Aesthetic
- Our game adopts a retro pixel art style inspired by games like Stardew Valley, and Peglin. We are aiming for a lost ruin fantasy vibe. Its key features include:
- High contrast and details: Clear outlines and high-contrast colors highlight key elements such as resources, tools, and obstacles, so the players can quickly identify objectives in a top-down perspective.
- Detailed scene construction: Levels are composed of richly detailed environments, such as vibrant forest areas, and beautiful grasslands and mountains.
- Thematic variation in levels: Each level reflects a unique visual style based on the resources and obstacles present. For example, levels with trees and grass will  use a green tone, while snowy levels will have a cool color palette to create a harsh environmental feel.
- Pixel-perfect animations: Smooth animations for tools, resource interactions, such as fragments flying when breaking rocks.
---

### Project Risks

- Unity Inexperience:    The potential for team members to experience hardships with Unity.
    - As the majority of our team members are new to using Unity, learning the platform is a significant cost to project time. 
    - We are keeping consistent communication in order to find and address any potential problems as they arise.
    - Issues with Unity will be tackled as a team, whether it be platform issues or code problems.
- Feature Creep:    The potential for the project to evolve beyond the initial scope.
    - Established a scope of features to include in the game in order to minimise potential complexity creep.
    - Planned features to be easily duplicatable, allowing for easy expansion of the intended scope.
    - Features are not initially thought of to be too technically complicated.
- Art Assets:    The potential for game assets to be difficult to source.
    - As we are using a pixel art style, there are a large library of online resources to use.
    - This may cause potential issues with style differences.
- Human Problems:    The potential for personnel issues
    - The potential impact of sickness is reduced due to the online nature of our communication.
    - In case of illness, other team members are able to handle the workload.
- Communication Problems:    The potential for a lack of communication to offset productive work.
    - We have established a separate discord server where we are able to communicate within the group.
    - We are trying to foster a friendly and helpful culture that encourages asking for help.
- Timezone Problems:    The potential for differences in timezone to offset productive work.
    - As one of our team members lives overseas we are having to be aware of the time difference.
    - We have synced up our work days to the timezone difference, with the majority of our communications occurring at a time when everyone is available.

---

### Planning 

#### Member Contributions

Each team member is focusing on an aspect of the game, however all members are fluid and we share roles as needed.

Ari is our lead Asset Designer, he is handling the aesthetic choices for the game.
Steven is our lead Programmer, he is handling the technical aspects.
Jarrad is our lead Game Designer, he is handling higher level design decisions.

#### 4 Week Production Schedule

##### Week 1 - Prototype
- Placeholder assets
- Level scene built with obstacle and resource nodes.
- Scene collision.
- Player moves, can interact and collect resources.

###### Week 2 - Alpha Release
- In-game UI and main menu.
- Complete first puzzle working.
- Most assets implemented.
- Plan story work.

##### Week 3 - Beta Release
- Map near completion.
- Assets implemented.
- Animation work?
- Story additions.

##### Week 4 - Full Release
- Bug Fixes.
- Map completion.
- General polish.

---

### Game Mechanics

- Resource Collection: Collects resources from ground or from resource nodes.
- Tool Crafting: Craft upgrades from resources that allow further game progression.
- Obstacle Destruction: Use tools to destroy obstacles, and build new paths to progress.
- Map Exploration: Explore a connected map that grows as you play.
- Inventory Management: Manage limited inventory space to hold collected resources.
- Control Scheme: Standard WASD control scheme with "E" for interactions.
- Game Timer: The player has a limited amount of time to complete the game, with more time being added for puzzle completions.

---

### Tech Overview

#### Objects

As the player will be interacting with various aspects of the game environment, but all the interactions can be largely reduced down to a number of basic technologies.

- Resource to collect
    - This is a "free resource" that exists on the game map.
    - It does not require tools to collect.
    - It is destroyed after collection.
- Resource node
    - This is an infinite source of a resource.
    - It does require tools to collect.
    - The tools required depend on the resource.
    - It is not destroyed after collection.
- Obstacles
    - This is a map tile without collision.
    - It requires either resources or a tool to "destroy".
    - When destroyed it enables its own collision.

With these basic technologies we should be able to build an easy technical framework that can be expanded to encompass new resources or obstacles easily.

#### Graphics

- Pixel art sprites
- Limited animation
- Level rendering and transitions

#### Loading / Saving (levels, game state etc)

Game should track the game state in several ways
- Player location (What level they are in)
- Player upgrades (What have they obtained)
- Player resources (What have they gathered)
- Obstacle states (Has is been cleared)

---

### Content overview 



#### Game Map

The goal is to have an interconnected map that requires extensive exploration for player progression. However the map will be divided into separate levels, each of which are self-contained puzzles that when solved give the player the means to solve other puzzles.

We aim to have around 5-6 separate level "screens" with a level of inter-connectivity that makes the game world feel dynamic and interesting. As the game world is a connected map, we will be including different biomes such as a snow or desert areas, these areas will span several areas and will provide puzzle variations for the players to solve.


#### Interactables

These are the tools we initially plan to include, however the potential for additional or even upgraded tools is within scope. Tools are given to the player to allow further exploration.

- Axe: A tool for clearing small trees, and farming wood.
- Pickaxe: A tool for clearing rocks, and mining stone
- Hammer: A tool for building structures.
- Rope: A tool for scaling obstacles.

These are the obstacles we initially plan to include, however the potential for additional obstacles is within scope. Obstacles impede the players progress and must be destroyed to progress.

- Small tree: Must be cut down with axe
- Rock: Must be mined with pickaxe
- Shallow river: Must build a bridge across with hammer and wood.
- Cliff: must use the rope to scale.

These are the usable resources we initially plan to include, however the potential for additional resources is within scope. 

The following resources are collected by the player and used to clear obstacles:

- Wood: Initial starting resource, used to make axe and build bridges.
- Stone: Second resource collected, used to make tools.

These resources are found or collected on the map to make tools:

- Flax: used to make a rope.
- Axe head: used as part of an axe.
- Pickaxe head: used as part of an pickaxe.
- Hammer head: used for part of a hammer.
- Tool shaft: used as part of axes/tools.

#### Models / sprites

We will use open-source assets when available. 

#### Sound / music
- We use a background music that features a light, rhythmic melody, that blends folk music elements with modern electronic effects.  Because we want a relaxed atmosphere first then slightly tense later on.
- We will use open-source sound effects and music where available.
- We want sound effects on player interactions.

#### GUI
We are aiming for an unobtrusive UI that highlights important game elements, without impeding visual clarity for the player. We have identified these aspects as features we'd like it to include.

- Resource Inventory
- Obtained Tools
- Pause Menu
- Restart Function
- Small scale map (stretch goal)

---

### Pictures
Rough sketches showing an example level, and the map progression logic.

![image](uploads/4eae1335a24c44107996e04ef5b05933/image.png){width=392 height=328}
![image](uploads/56d5e87b410f71d70290c13cfe8911b2/image.png){width=369 height=200}

#### Screen layout
As we'd prefer the player have as much game screen unobstructed as possible, we are leaning towards a simplistic design that features five important UI elements. One in each screen corner, and a fourth element for inventory spanning either the top or bottom of the screen. Here is a rough sketch of the GUI.

![rn_image_picker_lib_temp_c0f260bf-c75b-4c3b-8a42-17c2950f5739](uploads/16c038209ff8b33659bffed73a26a032/rn_image_picker_lib_temp_c0f260bf-c75b-4c3b-8a42-17c2950f5739.jpg)

#### Inspiration art
![image](uploads/b5bd899cef9de0535ad82c0fd2d4f6aa/image.png){width=250 height=92}

![image](uploads/58fd6131389bd589f01014f303bf8dbc/image.png){width=254 height=99}

![image](uploads/5e52903e980b5e6ae5839d83f3b66944/image.png){width=68 height=176}

---

