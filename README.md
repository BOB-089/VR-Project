## Introduction

The objective of this project was to create an original virtual reality prototype in Unity that demonstrates the techniques and skills introduced in the VR Application Development 
Tutorials completed during the semester. The prototype was developed using the XR Interaction Toolkit and incorporates a 
range of VR systems including locomotion, grabbable objects, sockets, world space user interfaces and ray interactors.

To demonstrate these techniques, I designed a VR tabletop strategy game where the player can purchase heroes, place them onto a game table, upgrade enemy spawners, and use interactive 
items and abilities to help the heroes. Heroes and enemies fight automatically while placed on the game table, while the player manages resources to keep the advantage. 

The objective is to buy and experiment everything available in the shop without allowing the enemies to hit the spawn limit, which restarts the game.

## Technical Implementation

### VR Interaction System

All units and game objects can be picked up and moved by the player using a Near-Far Interactor and XR Grab Interactables. 
They were configured to use velocity tracking as it helps prevent clipping into other objects, and smoothing to reduce jittering.

One challenge was ensuring that characters behaved correctly when spawned, socketed, picked up and placed by the player. At first their NavMeshAgents caused errors when spawned away 
from the NavMesh and when picked up. To solve this I implemented a system that automatically activates units when close enough to the NavMesh and not being held by the player. 
This allowed objects to function as normal physical objects while off the game table, socketed or held, then becoming active AI units once placed on the game table.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7730f7ed-c6a5-489a-81e1-d2b538d13b5b" height="200"/>
  <img src="https://github.com/user-attachments/assets/4fe5fe2e-9571-4584-9623-b854f9aafe59" height="200"/>
</p>

A custom `ObjectSpawner` system was developed using XR Socket Interactors. These spawners were used to provide items, spells and unit objects to the player while ensuring that only 
valid spawned objects could be in the socket. If an item was destroyed or moved past a configurable distance it would automatically respawn after a set delay. 
This allowed spawned objects to be repeatedly accessed without creating clutter or getting lost. The script also helped balancing by making spells 
and units have cooldowns after use and death. It also had a configurable limit of its objects spawned, enabling the player to deploy multiple of one object from one spawner. 
This meant I had to track and handle all the items spawned from each spawner.

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/ed8fd61b-56c0-42b6-8813-278ce4074275" height="200"/>
  <img alt="image" src="https://github.com/user-attachments/assets/cabdf9fb-8db9-415b-a6fe-541f394765bf" height="200"/>
</p>

The shop system involves groups of spawners being enabled and disabled depending on the button pressed, so I had to set it up so socketed objects were also disabled and enabled  
with their spawners which needed a second script to run the disabling on a parent object to simplify the process and reduce the manual setup for each section button and spawner.

All heroes also had sockets so the forcefield item could be placed on them. Interaction layer masks were used to make sure no other objects could interact with them.

### Character and AI System

A shared `Character` base class was created containing:
- Health management
- Damage handling
- Attack cooldown logic
- Target detection
- NavMesh movement
- Wandering behaviour
- Character activation logic

`Enemy` and `Hero` classes then inherit from `Character` and implement their specific behaviour.
This significantly reduced duplicated code and made it easier to create additional unit types.

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/4a27e791-7248-4db6-a108-fb3e0f148ea0" height="500"/>
</p>

This structure allowed common functionality to be reused while still supporting unique behaviours for each unit type. Later in development I realised Blob and Knight could have been 
abstracted to one BasicMeleeCharacter class, then Archer and DartGoblin to one basicRangedCharacter class, since there only differences ended up being stats which could have been set in 
their prefabs. However, with their implementation complete I chose to prioritise completing the rest of the project over refactoring them.

### Enemy and Hero Behaviours

Separate `Hero` and `Enemy` classes were used to provide faction specific functionality. Heroes register themselves to the `HeroesManager` and target enemies. 
While enemies register with the `EnemiesManager`, target heroes, reward money when defeated, and attack forcefields.

The `Knight` and `Blob` move directly towards targets, and attack when within melee range.

The `Archer` and `DartGoblin` try to maintain a minimum distance from targets while firing projectiles if they are within attack range. They also override `UpdateLookDirection` to face 
their target so they can shoot correctly.

### Enemy Counter UI

An enemy counter was implemented using the `EnemiesManager`. The manager tracks all active enemies and updates a world space canvas to show the 
current enemy count with a visual fill indicator. This helps the player quickly assess how close they are to losing while staying immersed.

The enemy limit acts as the primary lose condition. If the number of enemies reaches the configured limit, 
the game ends and the player is prompted to restart with a canvas connected to the camera.

### Projectile System

A reusable `BasicProjectile` class was created for ranged combat.

Projectiles:
- Travel in a straight line
- Have configurable speed
- Have a configurable lifetime
- Deal damage on collision
- Ignore their owner to prevent self damage

The Archer and DartGoblin fire projectiles instead of dealing direct damage. The system was designed so it can be reused later for additional ranged units or player weapons.

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/67755e3d-56b2-4ace-a207-7170379c54fd" height="200"/>
</p>

### Shop and Money

A shop system was created so the player can purchase units and upgrades using the money from defeating enemies. With more time spells and items would have required buying as well.

The `MoneyManager` is responsible for tracking and displaying the players money. 
The money UI is on a world space canvas placed on the back of the players wrist to easily keep track from anywhere and increasing immersion.

### WaveSpawner

A custom `WaveSpawner` system was developed to manage enemy spawning. It supports multiple spawn entries, with each entry containing a prefab, spawn amount, spawn interval, 
spawn height, and object clearance radius.

Enemies are spawned at random locations within a configurable radius. Collision checks are performed before spawning to prevent enemies from appearing inside other objects. 
If a suitable position cannot be found, the system gradually increases the spawn height until a valid location becomes available, this was set up with the idea of adding enemy limit 
upgrades and having more enemies and spawner upgrades so eventually they could start stacking.

The WaveSpawner was integrated into the shop system, allowing new enemy types to be unlocked and existing enemy spawners to be upgraded through purchases. 
For example, Blob spawning upgrades increase the number of Blob enemies created each wave, allowing difficulty to scale as the player progresses.

## Reflection

This project significantly improved my understanding of VR development within Unity. While I had previous experience creating gameplay systems, 
implementing those systems within a VR environment introduced additional complexity to correctly handle VR interaction.

A valuable lesson I learned was the importance of creating reusable systems early.
Refactoring the project to use a shared Character hierarchy greatly simplified the creation of new unit types and reduced duplicated code. 
If I had set up melee and ranged base classes from the start it would have further reduced work and improved the code structure.

I also gained a better understanding of Unity NavMesh systems, XR interaction workflows, object-oriented design, and AI behaviour. 
Debugging interactions between VR object placement and AI navigation required careful testing but ultimately resulted in a more robust solution.

If given additional time I would improve balancing, develop proper upgrade systems, add animation and proper assets and add more enemies, heroes, items, spells, visual effects, and audio.
