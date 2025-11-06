* # Character Callbacks
```gdscript
##Called when a character is loaded(using addCharacterToList from PlayState)
func onLoadCharacter(character_node: Character, type: String("boyfriend", "dad", "gf"))

##Called when a character is changed.
func onChangeCharacter(type: String, character_node: Character, oldChacter: Character)
```

* # Note Callbacks
```gdscript
func onLoadStrum(strum: StrumNote, opponent_strum: bool) ##Called when a strum is loaded.

func onLoadNote(note: Note) ##Called when a note is loaded

func onUpdateNote(note: Note) ##Called when a note is updated

func onSpawnNote(note: Note) ##Called when a note was spawned.

func onHitNote(note: Note) ##Called when a note is hit.

func onHitThisNote(note: Note) ##Called in the script of the note's type. 
##Example: If a "Hurt Note" type is pressed, this method will be called in "custom_notetypes/Hurt Note.gd"

func goodNoteHit(note: Note) ##Called when a boyfriend note is hit

func opponentNoteHit(note: Note) ##Called when a dad note is hit

func onNoteMiss(note: Note) ##Called when the player miss a note.
```

* # Splash Callbacks
```gdscript
func onSplashCreated(splash: NoteSplash) ##Called when a splash is created or become visible.
```

* # Event Callbacks
```gdscript
func onEvent(event: String, variables: Dictionary[StringName, Variant]) ##Called when a event is trigged.

func onLoadEvent(event: String, variables: Dictionary[StringName,Variant], position: float) ##Called when a event is loaded.

func onLocalEvent(variables: Dictionary[StringName,Variant]) ##Called when the event is trigged, but this method is only called in the script event.
#Example: If "Change Character" event is trigged, then "custom_events/Change Character.gd" will call this method.

func onLoadThisEvent(variables: Dictionary, position: float) ##Called when this event is loaded. 
#Example: "Change Character" event is loaded, then "custom_events/Change Character.gd" will call this method.

```


* # General Methods
```gdscript
func onCreate() ##When the script is created

func onCreatePost()  ##When the every assets of the game is loaded (Strum Notes, Notes, scripts, events, etc)

func onUpdate(delta: float) ##When the game is updating frame. (Called before update Notes, Events, Icons, etc)

func onUpdatePost(delta: float) ##When the game is ending the update (Called after update Notes, Events, Icons, etc)

func onUpdateScore() ##Called when the score was updated (when the player hits or miss a note)
```

* # Combo Callbacks
```gdscript
func onComboCreated(combo_sprite: Node2D, rating: int(0 = epic, 1 = sick, 2 = good, 3 = bad)):

func onNumComboCreated(num_sprite: Node2D, number: int, index: int) 
```

* # Song Callbacks
```gdscript
func onSongStart() ##When the song starts.

func onEndSong() ##When the song ends. Use "return Function_Stop" to cancel the exit to the menu.

func onStepHit() ##When a step is hit.

func onBeatHit() ##When a beat is hit.

## Emitted every time the section is passed during a change.
## If the section changes from 3 to 6, this signal will be emitted for sections 4, 5, and 6
func onSectionHit()

func onSectionHitOnce() ## Emitted once after the full section change is completed. Use this if you only need a single notification per section change.
```


* # Tasks Completed
```gdscript
func onTweenCompleted(tag: String) ##Called when a tween ends.

func onTimerCompleted(tag: String, loops_left: int) ##Called when a timer ends.
```


* #  Script Callbacks
```gdscript
func onScriptAdded(script_tag: String)

func onScriptRemoved(script_tag: String)

func onDestroy() ##Called when the script is being removed, normally called when restarting or exiting the song.
```

* # Stage Callbacks
```gdscript
func onMoveCamera(to_character: String) #Called when the camera is moved to a character.

func onLoadStage(stage_name: String) #Called when a stage is loaded.
```

* # Cutscene Callbacks
```gdscript
func onEndCutscene(cutscene_path: String) ##Called when a cutscene ends.

func onSkipCutscene(cutscene_path: String) ##Called when the player skips the cutscene.
```


* # Game Over Callbacks
```gdscript
func onGameOver() ##Called when the game tries to give game over. Use "return Function_Stop" to prevent this.

func onGameOverStart() ##Called when the game over state starts.
```



* # Key Callbacks
```gdscript
func onKeyEvent(event: InputEventKey) ##Called when [_unhandle_input](https://docs.godotengine.org/en/4.4/classes/class_node.html#class-node-private-method-unhandled-input) is called.
```