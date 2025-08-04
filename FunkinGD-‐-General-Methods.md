* # Camera Methods

```gdscript


##Create and returns a CameraCanvas
createCamera(target: String) -> CameraCanvas

##Sets the game camera target
cameraSetTarget(target: String("boyfriend","girlfriend","dad")) -> void

##Do Camera Flash
cameraFlash(cam: String | CameraCanvas, flashColor: String | Color, time: float = 1.0, force: _bool_ = false) -> void

##Make a camera shake.
cameraShake(cam: StringName, intensity: float = 0.0, time: float = 1.0) -> void

##Make a fade in, or out, in the camera.
cameraFade(cam_name: StringName, color: String | Color = '000000', time: float = 1.0, force: bool = false, fadeIn: bool = true) -> void

##Returns a [CameraCanvas] created using [method createCamera], or the game's camera, named with [param camera]
getCamera(camera: Variant) -> CameraCanvas
```



* # Property Methods



```gdscript
#region Setters
##Set a Property. If [param target] set, the function will try to set the property from this object.
setProperty(property: Variant, value: Variant, target: Variant = null) -> void:


##Set the [param variable] of the object at the [param index] in a [SpriteGroup] or [Array]
setPropertyFromGroup(group: StringName, index: int, variable: StringName, value: Variant) -> void

##Set a class property(can also be a property of a Godot's Class).
setPropertyFromClass(_class: String,variable: StringName,value: Variant) -> void

#region Getters
##Get a Property.
getProperty(property: String, from: Variant = null) -> Variant

##Get a Property From Class(can also acess the Godot's Class).
getPropertyFromClass(_class: StringName, variable: StringName) -> Variant

##Get a Property from a [SpriteGroup] or [Array]. If [param variable] is not set, the function will return the element of the group.
getPropertyFromGroup(group: StringName, index: int = 0, variable: StringName = "") -> Variant

```


* # Sprite Methods

```gdscript
#region Makers
##Creates and returns a [Sprite].
makeSprite(tag: String, path: Variant = null, x: float = 0, y: float = 0) -> Sprite:

##Creates and returns a animated [Sprite].
makeAnimatedSprite(tag: StringName, path: Variant = null, x: float = 0, y: float = 0) -> Sprite

#region Adders
##Add [Sprite] to the game.
addSprite(object: String | Node, front: bool = false) -> void

##Add a [Sprite] in a determined order.
addSpriteAt(object: Variant, order: int = -1) -> void

##Add a [Sprite] to a [param camera].
addSpriteToCamera(object: Variant, camera: CameraCanvas | Node, front: bool = false) -> void

##Remove [Sprite] of the game. When [code]delete[/code] is true, the sprite will be remove completely.
removeSprite(object: Variant, delete: bool = false) -> void

#region Graphic
makeGraphic(object: Variant,width: float = 0.0,height: float = 0.0,color: StringName = 'FFFFFF') -> void

##Load image in the sprite.
loadGraphic(object: String | Sprite, image: StringName, width: float = -1, height: float = -1) -> void

##Changes the image size of the sprite.[br]
##[b]Note:[/br] Just works if the sprite is not animated.
setGraphicSize(object: String | Sprite, sizeX: float = -1, sizeY: float = -1) -> void




#region Order
##Set the order of the object in the screen.
setObjectOrder(object: Variant,order: int)  -> void

##Returns the object's order.
getObjectOrder(object: String | Node) -> int


#region Midpoint
##Returns the midpoint.x of the [param object]. See also [method getMidpointY].
getMidpointX(object: String | Sprite) -> float

##Returns the midpoint.y of the [param object]. See also [method getMidpointX].
getMidpointY(object: String | Sprite) -> float

#region Outro
##Returns if the sprite, created using [method makeSprite] or [method makeAnimatedSprite] or [method setVar], exists.
spriteExists(tag: StringName) -> bool

##Scale the [param object].
scaleObject(object: String | Sprite2D | Control, x: float = 1.0, y: float = 1.0, centered: bool = false) -> void:

##Set the scroll factor from the sprite.[br]
##This makes the object have a depth effect, [u]the lower the value, the greater the depth[/u].
setScrollFactor(object: String | Object, x: float = 1, y: float = 1) -> void
```


* # Sprite Groups
```gdscript
##Creates a [SpriteGroup]
createSpriteGroup(tag: StringName, index: int = game.dadGroup.get_index()) -> SpriteGroup
```


* # Animation Methods

```gdscript

##Add animation to a [Sprite] using the prefix of his image and returns the data.
addAnimationByPrefix(object: String | Sprite, animName: String, xmlAnim: String, frameRate: float = 24, loop: bool = false) -> Dictionary:

##Add [Animation] to a [Sprite] using the prefix of his image and can set the frames that will be played. Also returns the data.
addAnimationByIndices(object: String | Sprite, animName: String, xmlAnim: String, indices: Variant = [], frameRate: float = 24, loop: bool = false) -> Dictionary

##Add Animation Frames for the [param object], useful if you are creating custom [Icon]s
addAnimation(object: Variant, animName: StringName, frames: Array = [], frameRate: float = 24, loop: bool = false) -> Dictionary

##Makes the [param object] play a animation, if exists. If [param force] and the current anim as the same name, that anim will be restarted.
playAnim(object: String | Sprite, anim: StringName, force: bool = false, reverse: bool = false) -> void

##Add offset for the animation of the [param object].
addOffset(object: String | Sprite, anim: StringName, offsetX: float, offsetY: float) -> void
```


* # Text Methods
```gdscript
##Created Text
makeText(tag: String,text: Variant = '', width: float = 500, x: float = 0, y:float = 0) -> GDText

##Set the text string
setTextString(reference: Label | String, text: Variant = '') -> void:

##Returns the string of the Text
getTextString(tag: StringName) -> String

##Set the color from the text
setTextColor(text: Label | String, color: Color | String) -> void

##Set Text Border
setTextBorder(text: Label | String, border: float, color: Color | String= Color.BLACK)

##Set the Font of the Text
setTextFont(text: Label | String, font = 'vcr.ttf') -> void

##Set the Text Alignment
setTextAlignment(tag: Label | String, alignmentHorizontal: String= 'left', alignmentVertical: String= '') -> void

##Set the font's size of the Text
setTextSize(text: Label | String, size: float = 15) -> void

##Add Text to game
addText(text: Label | String, front: bool = false) -> void

##Check if the Text as created
textsExits(tag: StringName) -> bool
```