* # Camera Methods

```gdscript

createCamera(target: String) -> CameraCanvas ##Create and returns a CameraCanvas

cameraSetTarget(target: String("boyfriend","girlfriend","dad")) -> void ##Sets the game camera target


cameraFlash(cam: String | CameraCanvas, flashColor: String | Color, time: float = 1.0, force: _bool_ = false) -> void ##Do Camera Flash

cameraShake(cam: StringName, intensity: float = 0.0, time: float = 1.0) -> void ##Make a camera shake.


cameraFade(cam_name: StringName, color: String | Color = '000000', time: float = 1.0, force: bool = false, fadeIn: bool = true) -> void ##Make a fade in, or out, in the camera.

getCamera(camera: Variant) -> CameraCanvas ##Returns a [CameraCanvas] created using [method createCamera], or the game's camera, named with [param camera]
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

##Set Object Blend mode, can be: [code]add,subtract,mix[/code]
setBlendMode(object: Variant, blend: StringName) -> void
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
##Creates a Text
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


* # Tween Methods
```gdscript
startTween(tag: StringName,object: Variant, what: Dictionary,time = 1.0, easing: String = '') -> Tween


##Similar to [method Tween.tween_method].
startTweenMethod(tag: StringName, from: Variant, to: Variant, time, ease: StringName, method: Callable) -> Tween

##Do Tween for a [ShaderMaterial].[br][br]
##[code]shader[/code] can be a [ShaderMaterial] or a tag([String]) used in [method initShader].
##Example of Code:[codeblock]
##var shader_material: ShaderMaterial = Paths.loadShader('ChromaticAbberration')
##setShaderFloat(shader_material,'strength',0.005)
##doShaderTween(shader_material,'strength',0.0,0.2,'linear','chrom_tag')
##
##initShader('ChromaticAbberation','chrom')
##setShaderFloat('chrom','strength',0.01)
##doShaderTween('chrom','strength',0.0,0.2,'linear','chrom_tag')[/codeblock]
doShaderTween(shader: Variant, parameter: StringName, value: float, time: float, ease: StringName = 'linear', tag: StringName = '') -> Tween

##Cancel the Tween. See also [method startTween].
cancelTween(tag: String)

##Detect if the a Tween is running by its tag.
isTweenRunning(tag: StringName) -> bool

##Create a TweenZoom for cameras.
doTweenZoom(tag:StringName ,object: Variant, toZoom, time = 1.0, tweenEase: StringName = 'linear') -> Tween

##Create a Tween changing the x value, can be usefull not just for positions, but for anothers variables too, the same for the different tweens.
##Example: [codeblock]
##doTweenX('tween','boyfriend',2) #Make a tween of the boyfriend position.
##doTweenX('tween','boyfriend.offset',2) #Make a tween of the boyfriend offset.
##[/codeblock]
##See also [method doTweenY] and [method doTweenAngle].
doTweenX(tag: StringName,object: Variant, to: Variant, time: float = 1.0, tweenEase: StringName = 'linear') -> Tween

##Create a Tween for the y value. See also [method doTweenX] and [method doTweenAngle].
doTweenY(tag: StringName,object: Variant, to: Variant, time = 1.0, tweenEase: StringName = 'linear') -> Tween

##Creates a Tween for the alpha of a [Node]. See also [method doTweenColor].
doTweenAlpha(tag: StringName, object: Variant, to: Variant, time = 1.0, tweenEase: StringName = 'linear') -> Tween
	
##Creates a Tween for the color of a [Node]. See also [method doTweenAlpha].
doTweenColor(tag: StringName, object: Variant,color: Variant, time = 1.0, tweenEase: StringName = 'linear') -> Tween

##Creates a Tween for the rotation of a [Node]. See also [method doTweenX] and [method doTweenY].
doTweenAngle(tag: StringName, object: Variant, to, time = 1.0, tweenEase: StringName = 'linear') -> Tween

#region Note Tweens
##Start Note Tween. See also [method startTween].
startNoteTween(tag: StringName,noteID, properties: Dictionary, time = 1.0, tweenEase: StringName = 'linear') -> Tween

##Create a Tween for the rotation of a Note. See also [method noteTweenY] and [method noteTweenAngle].
noteTweenX(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween

##Creates a Tween for the rotation of a Note. See also [method noteTweenX] and [method noteTweenAngle].
noteTweenY(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween

##Creates a Tween for the rotation of a Note. See also [method noteTweenColor].
noteTweenAlpha(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween

##Creates a Tween for the rotation of a Note. See also [method noteTweenY] and [method noteTweenAngle].
noteTweenAngle(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween

##Create sa Tween for the rotation of a Note. See also [method noteTweenY] and [method noteTweenAngle].
noteTweenDirection(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween

##Creates a Tween for the color of a Note. See also [method noteTweenAlpha].
noteTweenColor(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween
```


* # Note Methods
```gdscript
##Returns a new Strum Note. If you want to add the Strum to a group, see also [method addSpriteToGroup].
createStrumNote(image_path: StringName, note_data: int = 0, tag: String = '')
```


* # Shader Methods
```gdscript
initShader(shader: StringName, tag: StringName = '', obrigatory: bool = false) -> ShaderMaterial
	
##Add [Material] to a [code]camera[/code], [code]shader[/code] can be a [String] or a [Array].[br][br]
##[b]OBS:[/b] If the [code]shader[/code] was not started using [method initShader], this function will call automatically.
##[br][br]Example of code:[codeblock]
##var shader_material1 = ShaderMaterial.new()
##var shader_material2 = ShaderMaterial.new()
##addShaderCamera('game',shader_material1)
##addShaderCamera('game',shader_material2)
###or
##addShaderCamera('game',[shader_material1,shader_material2])
###or
##addShaderCamera('game',['ChromaticAberration',shader_material2])
##[/codeblock][br]
##If you want to add the same shader in more cams:
##[codeblock]
##addShaderCamera(['game','hud'],shader_material2)
##[/codeblock]
##[b]Note:[/b] The same works for [method removeShaderCamera].
##[br][br]See also [method setSpriteShader].
addShaderCamera(camera: Variant, shader: Variant) -> void
	
##Remove shader from the camera, [code]shader[/code] can be a [String] or a [Array].
##[br]See also [method addShaderCamera].
removeShaderCamera(camera: Variant, shader: Variant) -> void

##Set the sprite's shader, [code]shader[/code] can be a [ShaderMaterial] or a [String].
##[br][br]See also [method addShaderCamera].
setSpriteShader(object: Variant, shader: Variant) -> void

##Remove the current shader from the object
removeSpriteShader(object: Variant) -> void

#region Shader Values Methods
##Add [code]value[/code] to a [u][float] parameter[/u] of a [code]shader[/code] created using [method initShader].
addShaderFloat(shader: Variant, parameter: StringName, value: float)
		
##Sets the parameter of the [param shader].
setShaderParameter(shader: StringName, shaderVar: StringName, variable: Variant) -> void

##Gets Shader Float
getShaderFloat(shader: StringName, shaderVar: StringName) -> float

##Get Shader Bool, see also [method initShader]
getShaderBool(shader: StringName, shaderVar: StringName) -> bool
```


* # Game Methods
```gdscript
##Starts the song count down.
startCountdown() -> void: game.startCountdown()


##Ends the song.
endSong(skip_transition: bool = false) -> void

##Sets the game health
setHealth(value: float) -> void

##Returns the game health
getHealth() -> float:


##Starts a Video.
startVideo(path: Variant, isCutscene: bool = true) -> VideoStreamPlayer
```


* # Script Methods

```gdscript
##Returning a new [Object] with the script created, useful if you want to call a function without using [method callScript] or want to change a variable of the script.
##Example of code:[codeblock]
##var script = addScript('ghosting_trail')
##script.time = 0.5
##script.createTrail()
##[/codeblock]
addScript(path: String) -> Object

##Detect if a script[u],created using [method addScript],[/u] is running.
scriptIsRunning(path: String) -> bool

##Get a script created from the [method addScript].
getScript(path: String) -> Object

##Remove the script using its path.
removeScript(path: String)

##Calls a function in the script, returning a [Variant] that the function returns.
callScript(script: Variant,function: StringName = '', parameters: Array = []) -> Variant

##Calls a function for every script created, 
##returns a [Array] with the values returned from then if [code]return_values[/code] is true.
callOnScripts(function: StringName, parameters: Array = [], return_values: bool = false) -> Variant

##Calls a object method, if exists, and returns his value.
callMethod(object: Variant, function: String, variables: Array = []) -> Variant

##Trigger Event, if [code]value2[/code] is setted, [variables] will be considered as a value1;[br]
##Example: [codeblock]
###Similar to the old versions of Psych Engine, more limited.
##triggerEvent('eventName','value1','value2')
##
###Can set multiply variables, useful for complex events
##triggerEvent('eventName',{'x': 0.0,'y': 0.0,'angle': 0.0})
##[/codeblock]
triggerEvent(event: StringName,variables: Variant = '', value2: Variant = '')
```



* # Color Methods
```gdscript
##Return [Color] using Hex
getColorFromHex(color: StringName, default: Color = Color.WHITE) -> Color

##Returns a [Color] using a [Array][[color=red]r[/color], [color=green]g[/color], [color=blue]b[/color]]:
##Example:[codeblock]
##getColorFromArray([255,255,255],true)# Returns Color.WHITE (Color(1,1,1))
##getColorFromArray([1,1,1],false) #Also returns Color.WHITE (Color(1,1,1))
##getColorFromArray([255,0,0])# Returns Color(1,0,0)
##[/codeblock]
getColorFromArray(array: Array, divided_by_255: bool = true)-> Color

##Returns a [Color] using his name:
##Example:[codeblock]
##getColorFromName('red')# Returns Color.RED (Color(1,0,0))
##getColorFromName('white') #Returns Color.WHITE (Color(1,1,1))
##getColorFromName('BLACK') #Returns Color.BLACK (Color(0,0,0))
##getColorFromName('invalid color') #Returns Color.WHITE(default)
##getColorFromName([255,0,0])# Returns Color(1,0,0)
##[/codeblock]
getColorFromName(color_name: StringName, default: Color = Color.WHITE) -> Color:
```
