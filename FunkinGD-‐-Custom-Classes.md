custom `FunkinSprite` structure:
```gdscript
extends FunkinSprite
func _init() -> void:
    super._init(false,'') #_init(is_sprite_animated, image path) -> Obrigatory. If the super method is not called, the sprite will not load correctly.

func _process(delta: float) -> void:
    super._process(delta) -> Obrigatory. If the super method is not called, the sprite will not process correctly(will not update position and animation).
```