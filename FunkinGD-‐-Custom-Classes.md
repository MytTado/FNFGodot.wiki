custom `FunkinSprite` structure:
```gdscript
extends FunkinSprite
func _init() -> void:
	super._init(false,'') #_init(is_sprite_animated, image path) -> Obrigatory. If the super method is not called, the sprite will not load correctly.

func _ready():
	super._ready() -> #Obrigatory. If the super method is not called, the sprite will not process the position correctly.

func _process(delta: float) -> void:
	super._process(delta) -> #Obrigatory. If the super method is not called, the sprite will not process correctly(will not update position and animation).

func _notification(what: int) -> void:
	super._notification(what) #Obrigatory. If the super method is not called, the sprite will not process correctly.
```