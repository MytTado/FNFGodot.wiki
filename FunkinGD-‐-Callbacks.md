# Character Callbacks
```gdscript
##Called when a character is loaded(using addCharacterToList from PlayState)
onLoadCharacter(character_node: Character, type: String("boyfriend", "dad", "gf"))

##Called when a character is changed.
onChangeCharacter(type: String, character_node: Character, oldChacter: Character)
```

# Note Callbacks
### onLoadStrum(strum: $\color{#FFBBFF}{StrumNote}$, opponent_strum: $\color{#FFBBFF}{bool}$) 
Called when a strum is loaded.

### onLoadNote(note: $\color{#FFBBFF}{Note}$) 
Called when a note is loaded

--- 

### onUpdateNote(note: $$\color{#FFBBFF}{Note}$$) 
Called when a note is updated

### onSpawnNote(note: $\color{#FFBBFF}{Note}$) 
Called when a note was spawned.

---

### Note Hit Callbacks
### onHitNote(note: $\color{#FFBBFF}{Note}$, character: $\color{#FFBBFF}{Character}$) 
Called when a note is hit.

## onPreHitNote(note: $\color{#FFBBFF}{Note}$, character: $\color{#FFBBFF}{Character}$) ##Called before hit any note. 
This method is called before score calculation and before the character play his sing animation.

onHitThisNote(note: Note) ##Called in the script of the note's type. 
##Example: If a "Hurt Note" type is pressed, this method will be called in "custom_notetypes/Hurt Note.gd"

onHitThisNote(note: Note) ##Called in the script of the note's type. 
##Example: If a "Hurt Note" type is pressed, this method will be called in "custom_notetypes/Hurt Note.gd"

goodNoteHit(note: Note) ##Called when a boyfriend note is hit

opponentNoteHit(note: Note) ##Called when a dad note is hit

onNoteMiss(note: Note) ##Called when the player miss a note.

goodNoteHitPre(note: Note) ##Called before hit the note. 
##This method is called before score calculation and before the character play his sing animation.

opponentNoteHitPre(note: Note) ##Called before hit the note. 
##This method is called before score calculation and before the character play his sing animation.

onNoteMissPre(note: Note)##Called before miss the note. 
##This method is called before score calculation and before the character play his sing animation.

# Splash Callbacks
```gdscript
onSplashCreated(splash: NoteSplash) ##Called when a splash is created or become visible.
```

# Event Callbacks
```gdscript
onEvent(event: String, variables: Dictionary[StringName, Variant]) ##Called when a event is trigged.

onLoadEvent(event: String, variables: Dictionary[StringName,Variant], position: float) ##Called when a event is loaded.

onLocalEvent(variables: Dictionary[StringName,Variant]) ##Called when the event is trigged, but this method is only called in the script event.
#Example: If "Change Character" event is trigged, then "custom_events/Change Character.gd" will call this method.

onLoadThisEvent(variables: Dictionary, position: float) ##Called when this event is loaded. 
#Example: "Change Character" event is loaded, then "custom_events/Change Character.gd" will call this method.

```


* # General Methods
```gdscript
onCreate() ##When the script is created

onCreatePost()  ##When the every assets of the game is loaded (Strum Notes, Notes, scripts, events, etc)

onUpdate(delta: float) ##When the game is updating frame. (Called before update Notes, Events, Icons, etc)

onUpdatePost(delta: float) ##When the game is ending the update (Called after update Notes, Events, Icons, etc)

onUpdateScore() ##Called when the score was updated (when the player hits or miss a note)
```

# Combo Callbacks
```gdscript
onComboCreated(combo_sprite: Node2D, rating: int(0 = epic, 1 = sick, 2 = good, 3 = bad)):

onNumComboCreated(num_sprite: Node2D, number: int, index: int) 
```

# Song Callbacks
```gdscript
onSongStart() ##When the song starts.

onEndSong() ##When the song ends. Use "return Function_Stop" to cancel the exit to the menu.

onStepHit() ##When a step is hit.

onBeatHit() ##When a beat is hit.

## Emitted every time the section is passed during a change.
## If the section changes from 3 to 6, this signal will be emitted for sections 4, 5, and 6
onSectionHit()

onSectionHitOnce() ## Emitted once after the full section change is completed. Use this if you only need a single notification per section change.
```


# Tasks Completed
```gdscript
onTweenCompleted(tag: String) ##Called when a tween ends.

onTimerCompleted(tag: String, loops_left: int) ##Called when a timer ends.
```


#  Script Callbacks
```gdscript
onScriptAdded(script_tag: String)

onScriptRemoved(script_tag: String)

onDestroy() ##Called when the script is being removed, normally called when restarting or exiting the song.
```

# Stage Callbacks
```gdscript
onMoveCamera(to_character: String) #Called when the camera is moved to a character.

onLoadStage(stage_name: String) #Called when a stage is loaded.
```

# Cutscene Callbacks
```gdscript
onEndCutscene(cutscene_path: String) ##Called when a cutscene ends.

onSkipCutscene(cutscene_path: String) ##Called when the player skips the cutscene.
```


# Game Over Callbacks
```gdscript
onGameOver() ##Called when the game tries to give game over. Use "return Function_Stop" to prevent this.

onGameOverStart() ##Called when the game over state starts.
```



# Key Callbacks
```gdscript
onKeyEvent(event: InputEventKey) ##Called when [_unhandle_input](https://docs.godotengine.org/en/4.4/classes/class_node.html#class-node-private-method-unhandled-input) is called.
```