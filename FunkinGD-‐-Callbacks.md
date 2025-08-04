* # Character Methods
```gdscript
##Called when a character is loaded(using addCharacterToList from PlayState)
##character_node = Character Node
##type = Character String Type ("boyfriend", "dad" or "gf")
func onLoadCharacter(character_node: Character, type: String): pass

func onChangeCharacter(type: String, character_node: Character, oldChacter: Character): pass
```



* # Note Methods
```gdscript
func onLoadStrum(strum: StrumNote, opponent_strum: bool): pass ##Called when a strum is loaded.

func onLoadNote(note: Note): pass ##Called when a note is loaded

func onUpdateNote(note: Note): pass ##Called when a note is updated

func hitNote(note: Note): pass ##Called when a note is hit.

func goodNoteHit(note: Note): pass ##Called when a boyfriend note is hit

func opponentNoteHit(note: Note): pass ##Called when a dad note is hit
```

* # Event Methods
```gdscript
func onEvent(event: String, variables: Dictionary): pass ##Called whena event is trigged.

func onLoadEvent(event: String, variables: Dictionary): pass
```


* # General Methods
```gdscript
func onCreate(): pass ##When the script is created

func onCreatePost(): pass ##When the every assets of the game is loaded (Strum Notes, Notes, scripts, events, etc)

func onUpdate(delta: float): pass ##When the game is updating frame. (Called before update Notes, Events, Icons, etc)

func onUpdatePost(delta: float): pass ##When the game is ending the update (Called after update Notes, Events, Icons, etc)
```
* # Song Methods
```gdscript
func onStepHit(): pass ##When a step is hit.

func onBeatHit(): pass ##When a beat is hit.

## Emitted every time the section is passed during a change.
## If the section changes from 3 to 6, this signal will be emitted for sections 4, 5, and 6
func onSectionHit(): pass

## Emitted once after the full section change is completed.
## Use this if you only need a single notification per section change.
func onSectionHitOnce(): pass 
```

* # Tasks Completed
```gdscript
##Called when a tween ends.
func onTweenCompleted(tag: String):

##Called when a timer ends.
func onTimerCompleted(tag: String, loops_left: int)
```

* #  Script Methods
```gdscript
func onScriptAdded(script_tag: String)

func onScriptRemoved(script_tag: String)
```

* # Stage Callbacks
```gdscript
func onMoveCamera(to_character: String): pass #Called when the camera is moved to a character.
```
