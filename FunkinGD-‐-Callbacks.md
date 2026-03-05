#Script with all callbacks: 

# Character Callbacks
```gdscript
onCharacterLoaded(character_node: Character2D | CharacterSprite3D, type: Character.Type) # Called when a character is loaded

onCharacterChanged(type: String, character_node: Character, prev_character: Character) # Called when a character is changed.
```

# Strum Note Callbacks
```gdscript
onStrumCreated(strum: StrumNote, opponent_strum: bool}) # Called when a strum is created.
```

# Note Callbacks
```gdscript
onLoadNote(note: Note) # Called when a note is loaded

onUpdateNote(note: Note) # Called when a note is updated

onSpawnNote(note: Note) # Called when a note was spawned.


onHitNote(note: Note) # Called when a note is hit.

onHitThisNote(note: Note) 
# Called just in the script of the note's type.  
#Example: If a `"Hurt Note"` is hit, this method will only be called in "custom_notetypes/Hurt Note.gd" script.

goodNoteHit(note: Note) # Called when a boyfriend note is hit

opponentNoteHit(note: Note) # Called when a dad note is hit  

onNoteMiss(note: Note) # Called when the player miss a note.

#region Pre Hit Notes Callbacks
#Note: These methods is called before score calculation and before the character play his sing animation.

onNoteMissPre(note: Note) #Called before miss a note. 

goodNoteHitPre(note: Note)  #Called before hit boyfriend's note.

onPreHitNote(note: Note) # Called just in the script of the note's type.

onPreHitThisNote(note: Note)  # Called before hit note.

opponentNoteHitPre(note: Note) #Called before hit opponent's note. 

```
* # Splash Callbacks

```gdscript
onSplashCreated(splash: NoteSplash) # Called when a splash is created or become visible.
```

* # Event Callbacks
```gdscript
onEvent(event: String, variables: Dictionary[StringName,Variant]) # Called when a event is trigged.

onLoadEvent(event: String, variables:Dictionary[StringName,Variant], position: float) #C alled when a event is loaded.

onLocalEvent(variables: Dictionary[StringName,Variant]) #Called when the event is trigged, but this method is only called in the script event.
#Example: If "Change Character" event is trigged, then "custom_events/Change Character.gd" will call this method.

onLoadThisEvent(variables: Dictionary, position: float) # Called when this event is loaded. 
#Example: "Change Character" event is loaded, then "custom_events/Change Character.gd" will call this method.
```

* # General Methods
```gdscript
onCreate() # When the script is initied.
# Unlike the native _init function, this function is only called after the script has fully loaded.

onCreatePost() # Called when the script is inited andevery assets of the game is already created.

onUpdate(delta: float) # When the game is updating frame. (Called before update Notes, Events, Icons, etc)

onUpdatePost(delta: float) 
#When the game is ending the update (Called after update Notes, Events, Icons, etc)

onUpdateScore() 
# Called when the score was updated.
```  

* # Combo Callbacks

```gdscript
onComboCreated(combo_sprite:  Node2D, rating: StringName(&'sick',&'good',&'bad' or &'shit'))
onNumComboCreated(num_sprite: Node2D, number: int, index: int) 
```

* # Rhythm Callbacks
```gdscript
onEndSong() #When the song ends. Use "return Function_Stop" to cancel the exit to the menu.

onStepHit() #When a step is hit.

onBeatHit() #When a beat is hit.


onSectionHit()
#Emitted every time the section is passed during a change.
#If the section changes from 3 to 6, this signal will be emitted for sections 4, 5, and 6

onSectionHitOnce() 
# Emitted once after the full section change is completed. Use this if you only need a single notification per section change.
```

* # Song Callsbacks
```gdscript
onSongStart() #When the song starts.

onStartCountdown() ## Called when the game is about to start the countdown. To prevent this, return "Function_Stop" property.
onEndSong() ## Called when the game is about to exit the song. To prevent this, return "Function_Stop" property.
```

* # Tasks Completed
```gdscript
onTweenCompleted(tag: String) #Called when a tween ends.

onTimerCompleted(tag: String, loops_left: int) #Called when a timer ends.
```


* #  Script Callbacks

```gdscript
onScriptAdded(script_tag: String)

onScriptRemoved(script_tag: String)

onDestroy() # Called whe the script is being removed.
```

* # Stage Callbacks
```gdscript
onMoveCamera(to_character: String) # Called when the camera is moved to a character.
onLoadStage(stage_name: String) # Called when the stage is loaded/changed.
```


* # Cutscene Callbacks
```gdscript
onEndCutscene(cutscene_path: String) # Called when a cutscene ends.

onSkipCutscene(cutscene_path: String) # Called when the player skips the cutscene.
```


* # Game Over Callbacks

onGameOver() # Called when the game tries to give game over. Use "return Function_Stop" to prevent this.

onGameOverStart() #Called when the game over state starts.


* # Shader Methods

onLoadShader(shader: String, material: ShaderMaterial, tag: String) # Called when a shader is loaded, using `initShader`.

* # Key Callbacks
onKeyEvent(event: InputEventKey) #Called when "_unhandle_input" method from Input is called, see more at the end of this page..
```

Sites mentioned:
#[_unhandle_input](https://docs.godotengine.org/en/4.4/classes/class_node.html#class-node-private-method-unhandled-input) is called.
