<h1 align="center">Working With Audio Components</h1>

* Unity imports audio files as “Audio Clips” 
* Sound must be attached to a __GameObject__ 
    * __GameObject__ with sound attached becomes an Audio Source —> Audio Source picked up by __Audio Listener__ 
    * __Audio Listener:__ the microphone attached to main camera / played through the computer speakers
       * Sounds can be modified w/ Audio Effects in relation to where Audio Listener is located (based on sound or GameObject’s role in a 
         scene)
* Supported Audio Files: 
    * AIFF
    * WAV
    * MP3
    * Ogg file formats 
    * Mono/stereo
    * Multichannel audio (up to 8 Channels)

### Preparing an Audio File:
* Lowest Suggested sample rate = 11025Hz 
* Recommended Sample Rate = 22050Hz or 48000Hz
   * Higher sample rate = larger files
* __For AIFF and WAV Audio:__
  * Ensure bit depth is 32 bit and not floating point


### Preparing/Importing an Audio File (steps):
1. Create or Save file using necessary settings for Unity.
2. Import audio files into the Unity Project
   * Audio files can be imported into project like other files: 
      * Option 1: by dragging the audio file into Project Panel
      * Option 2: place the file in Assets Directory of Unity project Directory 
         * *__Note:__ Importing an audio file creates a container for the audio data called Audio Clip *

3. In Project Panel, select the imported audio asset;
   * Open the Inspector panel and change import settings (if necessary)
      * Example: If the audio file has two tracks for stereo, select FORCE TO MONO if stereo separation isn’t needed.
   * At the bottom of the Inspector panel is a WAV preview of the imported file. 
   * Preview audio by pressing play (also a good time to review audio levels/mixing/mastering quality)
 

### Adding an Audio Source Component: 
* __Audio Source Component:__ A GameObject component that plays back an audio clip for a Scene.
* For sound to play, the component needs an assigned audio clip;
* Audio clip = ACTUAL sound file that will be played back.
* Source: Controller that is in charge of starting/stopping playback of the audio file as well as modifying other audio properties 
 
### To Add an Audio Source Component:
1. Select GameObject menu > Audio > Audio Source
   * This will create a GameObject in the scene w/ an Audio Source component attached.
2. Assign the previously imported audio file to the Audio Clip property of the Audio Source Component in the inspector;
   * Option 1: Drag audio clip from Project panel into the Audio Clip property field.  
   * Option 2: Click the radio button next to the property field and select the audio clips from the Assets window.  
3. Adjust any settings for the audio clip for the GameObject.
   * Adjusting Audio Source parameters to change how/when audio is played.
      * Example: Play on Awake = Default > will play audio when scene starts
   * If audio needs to play on certain/specific actions (i.e. footsteps as character is walking) click Play on Awake –> select loop

### Adding an Audio Listener Component:
__To add an Audio Listener Component:__
1. Create a GameObject (camera, character controller, etc.) —> click ADD COMPONENT to the GameObject
2. Select Audio > Listener (adds audio listener to GameObject)
   * The Audio Listener GameObject component has no properties;
   * Included on Main Camera by default / included with any new cameras.
   * Audio Listener can also be attached to GameObject that represents a player;
   * Audio will play based on character position instead of camera
          * __SCENE CAN ONLY HAVE ONE AUDIO LISTENER COMPONENT ATTACHED TO AN OBJECT!!__


<h1 align="center">Playing sound effects in Unity Games</h1>

1. Add audio source to game object 

2. Open script you want to call the audio file
 
3. Call Audio source variable: (example below) 

 ```
            // Source: https://www.youtube.com/watch?v=ln4ilSVR1Ug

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


<h1 align="center">Playing Music Loops in Unity</h1>
 
### Saving audio between scenes (for scene transitions):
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