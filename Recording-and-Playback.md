## How to Use
### Dynamically
#### Recording
The two components you will need to focus on when trying to record your scene is the [ActorBehavior](https://github.com/EliCDavis/RecordAndPlay3D/blob/master/Assets/Scripts/ActorBehavior.cs) script and the [Recording Service Behavior](https://github.com/EliCDavis/RecordAndPlay3D/blob/master/Assets/Scripts/RecordingServiceBehavior.cs) script.  Both must be presenet in the scene upon making a recording.  
##### Actors
For anything you want to record, you must attatch the ActorBehavior component to the transform inside the scene before recording has started.  You will notice there are a few parameters you can set in the actor behavior component when attatched to the gameobject such as:
* object to represent the actor in playback
  * This string represents a path in the resources folder in the project to a GameObject prefab.  When you try to playback your recording (without using the original actors to make the recording), the playback service will attempt to instantiate the prefab specified.
* name for recording
  * When trying to playback what you have recorded with the original actors used to make the recording, the playbackservice will attempt to find Gameobjects with the Actor component who's this variable for recording matches what was set for the recording.  Try making names unique!  One advantage to using these names, is to that you can change out the object and set it's ActorBehavior name to one used during recording and it will be animated instead during playback.

##### Recording Service
To actually record what's in the scene you will need the *Recording Service Behavior* attached to a gameobject in the scene.  While recording is in progress, if you don't manually stop it by calling a method, it will automaitaclly stop and save whenever you unplay the scene.  All recordings are saved in a folder named "Recordings" in xml format.  You'll notice when attatching the component to the game object their will be some fields you can modify such as:
* Record On Play
 * Whether or not to begin making a recording when the scene begins to play
* File Name
 * The default file name to make a recording with
* Frames Per Second For Recording
 * How many times a seconds we'd like to capture the scene with it's actors

###### Example Usage
```C#
// Find the recording service behavior in the scene to use to record.
RecordingServiceBehavior recordingService = GameObject.FindObjectOfType<RecordingServiceBehavior>();

// Set how many captures of the scene the recorder will take per second
recordingService.setFPSToRecordBy(30);

// Begins the recording in the scene with the file name "My First Recording"
recordingService.startRecording("My First Recording");

// Recording taking place
// ...
// ...
// Maybe log some events?
recordingService.logEventToRecording("Player Death", "JustafreakXD");
// ...
// ...
// Done recording

// Stops the recording and saves the recording under the name "My First Recording".xml
recordingService.stopAndSaveRecording();
```

#### Playback
The two components your concerned with when trying to playback a recording are the *Playback Service Behavior* and the *Playback Actor Behavior*.  The Playback Service Behavior is the only component you need for playback, but the Playback Actor Behavior can help you customize your playback.

##### Playback Service Behavior
This must be attatched to a gameobject somewhere in your scene for it to actually playback a recording in your scene.  It can only playback one recording at a time and can start, pause, and stop them.  You can also set what time you want to be in the recording by using **setTimeThroughPlayback(float time)**.  To load a recording from the Recordings folder you can simply call the static method **getRecording(string recordingPath)**.  

If your trying to playback a recording in the same scene that you made that recording, you can try having the playback reanimate those actors that where used to record it by calling **setPlaybackWithOriginalActors(bool value)**.  When playing a recording with it's orginal actors, the playback service will find as many objects with the ActorBehavior component attatched to them, and try to match them up with the name set in the component with the name that's listed in the recording.  For unsuccesful matches the service will default to the resources prefab path to represent the actor

###### Example Usage
```C#
// Find the playback service behavior in the scene.
PlaybackServiceBehavior playbackService = GameObject.FindObjectOfType<PlaybackServiceBehavior>();

// If the loading of my recording was successful
if(playbackService.setRecordingToPlayback("My First Recording.xml")){
    playbackService.setPlaybackWithOriginalActors(true);
    playbackService.playLoadedRecording();
}


// Playback taking place
// ...
// ...
// Maybe set the time midway through?
playbackService.setTimeThroughPlayback(playbackService.getLengthOfCurrentRecording()/2.0f);
// ...
// ...
// Done with playback?

playbackService.stopLoadedRecording();
```

##### Playback Actor Behavior
This components functionality only comes into play when the playbackservice is currentely playing back a recording.  The first thing to note is this is meant to be used to replace Unity's MonoBehaviour inheritance for components that want this extra behavior.

So let's say you want to playback a recording with it's orginal actors, but those actors have behavior that will mess up the play back unless disabled?  Then you should have your behavior inheret from Playback Actor Behavior instead of MonoBehavior, and in the inspector check the newly added field  "Disable On Playback".  Now when playback occurs this component will be disabled and will no longer interfere with what the playback is doing!

Now let's say your behavior cares about what events that where logged during the making of the recording?  Then your behavior should also extend from Playback Actor Behavior and override it's **public virtual void handleEvent(string name, string contents)**.  If overriden, during playback when an event that was logged occurs, every component that inherits from Playback Actor Behavior will have it's handleEvent method called with the appropriate name and contents of the event, and being a virtual method you can write whatever behavior you'd like for it to have!