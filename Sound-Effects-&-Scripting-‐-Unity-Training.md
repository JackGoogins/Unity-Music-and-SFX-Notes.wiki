* **_Unity Version - 5.55 (asset download required)_**

## Unity Sample/Demo Scene: 
* Sample assests imported —-> prototyping —> prefabs (floor selection) —-> directional light 
* Select prefab smash boxes 
* First person → prefabs → (camera angle) now looking at boxes 

  * **Audio Listener:** Attached to main camera (created by default in scene)

* No properties, output from scene to scene to user hardware (speakers, headphones, etc.)
   - Have one audio listener at a time, but you can have multiple camera
      - If you delete main camera, the audio listener will also be deleted
   - Use camera (first person) as main (also has audio listener) 
 
* Player able to shoot boxes which will trigger sound effects
  - GameObject → create other —> cube (set scale to make smaller)
  - Add component (rigid body comp.)  	
  - Drag cube into prefabs then delete from hierarchy 

## Create Location for cube spawn on player 
1. Create new cube, rename throwing hand 
   - Child ThrowingHand to camera (when camera moves / reset position on ThrowingHand, object will move too)

### Script for cube (launch cube) 
* Script #1: 
```
using UnityEngine;
using System.Collections; 

``` 

## Looping Music Example (background music):
1. Add audio source directly to main camera (won’t change in relation to player):
2. Drag audio clip into the source (under Audio Source)
     - Ensure “Play on Awake” + “Loop” is enabled 




