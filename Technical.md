## Formatting
Scripts, functions and GameObjects are named in PascalCase to match classes. Scenes and variables are named in camelCase. 
Debug messages should be specific and clearly communicate what is happening. Any iterations of a file should be named fileName.001, counting upwards to 999.

## Controls and Input
Player input is handled by the new unity input system. Control schemes are created in the unity UI using an Input Action Asset as well as auto-generated scripts such as PlayerInputManager. The new input system automatically detects button presses and assigns certain methods to them, which are called from other scripts to "do stuff". 
For example, OnMove(), which we call in PlayerController, is a Value (Vector2) action in the Player action map with multiple composite bindings for different control schemes. We can give it context for what each composite part (read as a certain Vector2 value) does -In this case, accelerate in a particular direction- without needing to specify an exact key or button in PlayerController.
 
## Multiplayer
The new input system also handles local multiplayer; we can use OnPlayerJoined() to detect when input from a new controller happens, and spawn in a new GameObject with the PlayerInput component when that happens. In this case, we use an empty Client object with the PlayerInput component, as well as a Client script that instantiates a child Bot/player Prefab containing the mesh, rigidbody and controller scripts. The reason we keep the Client and Bot Prefab separate is so that we can delete the latter during gameplay without deleting the former, which allows players to destroy each others' bots each round without deleting PlayerInput. This way we can keep track of each players' control scheme, score, and attachments over multiple rounds of gameplay.

## Movement
Acceleration is handled by Rigidbody.AddForce which allows for semi-realistic movement using Unity's physics system. Bots do not instantaneously move at max speed nor stop after moving at max speed, and can gain momentum.
Turning has the same consideration, using Rigidbody.AddTorque to turn the bot, giving it the same movement properties as the acceleration.

## Player Data
Health, speed, weight, and traction are stored as empty variables in BlankBot and given a value upon instantiation. Functionally this means we restore the player's stats back to default every round.

## Collisions and Damage
Collisions with objects such as projectiles and other players' weapons use OnTriggerEnter() to apply consequences on a hit. All classes derived from Weapon have a baseDamage float, which determines how much should be subtracted from the player's health on collision with that weapon. Once the player's health reaches zero or less than zero, the bot prefab will destroy itself. 

## Attachments/Weapons
Every attachment has its own class deriving from Weapon. This is the case even if the attachment is passive, as "Weapon" is just the internal name for anything that needs to inherit variables or methods from that class. We set up the system in this way so that each class of Weapon can have its own unique behaviour modified from its base class. Any future variants of the existing weapons will inherit from the same tree. Weapons have an attached Client owner, which is assigned upon instantiation as the Client of the WeaponController that built it.

### Gun
Gun uses a coroutine to manage its cooldown, which resets after every shot. Fire() can only be called if the cooldown is over and the gun still has remaining bullets.

### Saw
Saw has an attached rigidbody and collider in order to detect other player hitboxes. It also uses coroutines, both as a cooldown and timer, allowing it to temporarily deal more damage than usual on Fire().

### Shield
Shield does not detect any colliders itself. Instead, Fire() turns on a bool in its parent WeaponController, which in turn disables PlayerController.Hurt() while it is true.

## Projectiles
Projectiles are objects that are launched by a Weapon. Like Weapons, they hold an owner variable of Client to keep track of which player they originate from.
### Bullet
Bullets are instantiated in the Gun script and immediately destroy themselves upon impact with other GameObjects or after 0.2 seconds. When they hit another GameObject, they will search that object for a PlayerController component and assess whether or not that PlayerController has the same Client at this bullet. If not, then the bullet will deal damage. This prevents players accidentally dying from shooting themselves.

## Weapon Selection
Weapon selection is handled rather simply, there is a UI that remains inactive in addition to a function left on the script for the Game Manager activate when rounds end, then the weapon registry that's on the game manager is used, to create a random list of weapons equal to the player count +1. Those choices are "associated" with each button, displayed, in addition each the weapon selection script takes the sprite that each weapon, inheriting from the weapon class has, and puts it onto the button so the player knows what they are selecting, after selecting the buttons are updated to show which choices are no longer available. There is a public sprite variable on the script for what is displayed when there is now weapon associate with a button. After that the player chooses a slot for their weapon to be bound to, which replaces the weapon currently in that slot. To handle the multiple players who have control over the selection UI we're using the multiplayer event system.

## Blender upload settings
Rotate models 90 degrees on x axis, apply transform and rotate -90 degrees back.

<img width="238" height="975" alt="image" src="https://github.com/user-attachments/assets/6ec0014e-d9c7-4743-9e9f-06f586d2ea12" />
