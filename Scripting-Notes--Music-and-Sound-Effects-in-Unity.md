

## Playing sound effects in Unity Games 
    1. Add audio source to game object 


     2. Open script you want to call the audio file
 
     3. Call Audio source variable: (example below) 

 ```
            // Script #1: AudioExample Script 
            using System.Collections; 
            using System.Collections.Generic;
            using UnityEngine;

            public class AudioExample : MonoBehaviour {
	            public AudioSource source;
	            public AudioClip clip;

	            // Update is called once per frame

	            void Update() {
		         if(Input.GetKeyDown(KeyCode.A)) {
			 source.PlayOneShot(clip);
		         } //end if statement
	            } //end void Update
            } //end public class
```


## Playing Music Loops in Unity 
### Saving audio between scenes (for scene transitions)
1. Right click project pannel --> import assest ---> import audio you want
2. Create new GameObject (set position to 0,0,0 --> rename object)
3. Add new component --> Audio Source
4. Add music track to AudioClip slot in Audio Source (in GameObject) 
  - ensure spatial blend is all the way down to 0 (2D sound for same volume level regardless of where you travel)
  - Make sure "Loop" and "Play on Awake" are selected and enabled
5. If you want to keep audio between scene:

```
            //Script #2: DontDestroyAudio

           using System.Collections; 
           using System.Collections.Generic;
           using UnityEngine;

           public class AudioExample : MonoBehaviour {
                void Awake() {
                    DontDestroyOnLoad(transform.gameObject);
                }
           }
```