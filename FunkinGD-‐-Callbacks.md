* # Character Callbacks

### onLoadCharacter(character_node: $\color{#FFBBFF}\textsf{Character}$, type: $\color{#FFBBFF}\textsf{String("boyfriend", "dad", "gf")}$)
Called when a character is loaded(using `addCharacterToList` from PlayState)


### onChangeCharacter(type: $\color{#FFBBFF}\textsf{String}$, character_node: $\color{#FFBBFF}\textsf{Character}$, prev_character: $\color{#FFBBFF}\textsf{Character}$)
Called when a character is changed.

* # Note Callbacks
### onLoadStrum(strum: $\color{#FFBBFF}\textsf{StrumNote}$, opponent_strum: $\color{#FFBBFF}\textsf{bool}$) 
Called when a strum is loaded.

### onLoadNote(note: $\color{#FFBBFF}\textsf{Note}$) 
Called when a note is loaded



### onUpdateNote(note: $\color{#FFBBFF}\textsf{Note}$) 
Called when a note is updated

### onSpawnNote(note: $\color{#FFBBFF}\textsf{Note}$)
Called when a note was spawned.

---

## Note Hit Callbacks
### onHitNote(note: $\color{#FFBBFF}\textsf{Note}$, character: $\color{#FFBBFF}\textsf{Character}$) 
Called when a note is hit.

### onHitThisNote(note:  $\color{#FFBBFF}\textsf{Note}$) 
Called in the script of the note's type.  
**Example**: If a `"Hurt Note"` is hit, this method will be called in `custom_notetypes/Hurt Note.gd`.



### goodNoteHit(note:  $\color{#FFBBFF}\textsf{Note}$) 
Called when a boyfriend note is hit

### opponentNoteHit(note:  $\color{#FFBBFF}\textsf{Note}$) 
Called when a dad note is hit  

### onNoteMiss(note: $\color{#FFBBFF}\textsf{Note}$) 
Called when the player miss a note.

## Pre Hit Notes Methods

### onPreHitNote(note: $\color{#FFBBFF}\textsf{Note}$, character: $\color{#FFBBFF}\textsf{Character}$) 
Called before hit any note.

### goodNoteHitPre(note: $\color{#FFBBFF}\textsf{Note}$) 
*Note*: This method is called before score calculation and before the character play his sing animation.

### opponentNoteHitPre(note:  $\color{#FFBBFF}\textsf{Note}$) 
Called before hit the note. 

### onNoteMissPre(note: Note)
Called before miss the note. 

* # Splash Callbacks

### onSplashCreated(splash: $\color{#FFBBFF}\textsf{NoteSplash}$) 
Called when a splash is created or become visible.

* # Event Callbacks

### onEvent(event: String, variables: $\color{#FFBBFF}\textsf{Dictionary[StringName,Variant]}$) 
Called when a event is trigged.

### onLoadEvent(event: String, variables: $\color{#FFBBFF}\textsf{Dictionary[StringName,Variant]}$, position:  $\color{#FFBBFF}\textsf{float}$) 
Called when a event is loaded.

### onLocalEvent(variables: $\color{#FFBBFF}\textsf{Dictionary[StringName,Variant]}$) 
Called when the event is trigged, but this method is only called in the script event.
#Example: If "Change Character" event is trigged, then "custom_events/Change Character.gd" will call this method.

### onLoadThisEvent(variables: $\color{#FFBBFF}\textsf{Dictionary}$, position: $\color{#FFBBFF}\textsf{float}$)
Called when this event is loaded. 
#Example: "Change Character" event is loaded, then "custom_events/Change Character.gd" will call this method.


* # General Methods

### onCreate()
When the script is created

### onCreatePost()  
Called when every assets of the game is loaded (Strum Notes, Notes, scripts, events, etc)

### onUpdate(delta: float) 
When the game is updating frame. (Called before update Notes, Events, Icons, etc)

### onUpdatePost(delta: float) 
When the game is ending the update (Called after update Notes, Events, Icons, etc)

### onUpdateScore() 
Called when the score was updated (when the player hits or miss a note)

* # Combo Callbacks

### onComboCreated(combo_sprite:  $\color{#FFBBFF}\textsf{Node2D}$, rating: $\color{#FFBBFF}\textsf{int(0 = epic, 1 = sick, 2 = good, 3 = bad)}$)

### onNumComboCreated(num_sprite: $\color{#FFBBFF}\textsf{Node2D}$, number: $\color{#FFBBFF}\textsf{int}$, index: $\color{#FFBBFF}\textsf{int}$) 


* # Song Callbacks
### onSongStart() 
When the song starts.

### onEndSong() 
When the song ends. Use "return Function_Stop" to cancel the exit to the menu.

### onStepHit() 
When a step is hit.

### onBeatHit() 
When a beat is hit.


### onSectionHit()
Emitted every time the section is passed during a change.
If the section changes from 3 to 6, this signal will be emitted for sections 4, 5, and 6

### onSectionHitOnce() 
Emitted once after the full section change is completed. Use this if you only need a single notification per section change.



* # Tasks Completed

### onTweenCompleted(tag: $\color{#FFBBFF}\textsf{String}$) ##Called when a tween ends.

### onTimerCompleted(tag: $\color{#FFBBFF}\textsf{String}$, loops_left: $\color{#FFBBFF}\textsf{int}$) ##Called when a timer ends.



* #  Script Callbacks

### onScriptAdded(script_tag: $\color{#FFBBFF}\textsf{String}$)

### onScriptRemoved(script_tag: $\color{#FFBBFF}\textsf{String}$)

### onDestroy()
Called when the script is being removed, normally called when restarting or exiting the song.

* # Stage Callbacks

### onMoveCamera(to_character: $\color{#FFBBFF}\textsf{String}$) 
Called when the camera is moved to a character.

### onLoadStage(stage_name: $\color{#FFBBFF}\textsf{String}$) 
Called when a stage is loaded.



* # Cutscene Callbacks

### onEndCutscene(cutscene_path: $\color{#FFBBFF}\textsf{String}$) 
Called when a cutscene ends.

### onSkipCutscene(cutscene_path: $\color{#FFBBFF}\textsf{String}$) 
Called when the player skips the cutscene.



* # Game Over Callbacks

### onGameOver() 
Called when the game tries to give game over. Use "return Function_Stop" to prevent this.

### onGameOverStart() 
Called when the game over state starts.


* # Shader Methods

### onLoadShader(shader:  $\color{#FFBBFF}\textsf{String}$, material: $\color{#FFBBFF}\textsf{ShaderMaterial}$, tag:  $\color{#FFBBFF}\textsf{String}$)
Called when a shader is loaded, using `initShader`.

* # Key Callbacks
### onKeyEvent(event: $\color{#FFBBFF}\textsf{InputEventKey}$) 
Called when [_unhandle_input](https://docs.godotengine.org/en/4.4/classes/class_node.html#class-node-private-method-unhandled-input) is called.
