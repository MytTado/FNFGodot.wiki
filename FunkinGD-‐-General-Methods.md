* # Camera Methods

```gdscript

createCamera(tag: String) -> CameraCanvas ##Create and returns a CameraCanvas

cameraSetTarget(target: String("boyfriend","girlfriend","dad")) -> void ##Sets the game camera target

##Effects
cameraFlash(cam: String | CameraCanvas, flashColor: String | Color, time: float = 1.0, force: _bool_ = false) -> void ##Do Camera Flash

cameraShake(cam: StringName, intensity: float = 0.0, time: float = 1.0) -> void ##Make a camera shake.


cameraFade(cam_name: StringName, color: String | Color = '000000', time: float = 1.0, force: bool = false, fadeIn: bool = true) -> void ##Make a fade in, or out, in the camera.

getCamera(camera: Variant) -> CameraCanvas ##Returns a [CameraCanvas] created using [method createCamera], or the game's camera, named with [param camera]
```



* # Property Methods



```gdscript
#region Setters

setProperty(property: Variant, value: Variant, target: Variant = null) -> void: ##Set a Property. If [param target] set, the function will try to set the property from this object.

setPropertyFromGroup(group: StringName, index: int, variable: StringName, value: Variant) -> void ##Set the [param variable] of the object at the [param index] in a [SpriteGroup] or [Array]

setPropertyFromClass(_class: String,variable: StringName,value: Variant) -> void ##Set a class property(can also be a property of a Godot's Class).

#region Getters
getProperty(property: String, from: Variant = null) -> Variant ##Get a Property.

getPropertyFromClass(_class: StringName, variable: StringName) -> Variant ##Get a Property From Class(can also acess the Godot's Class).

getPropertyFromGroup(group: StringName, index: int = 0, variable: StringName = "") -> Variant ##Get a Property from a [SpriteGroup] or [Array]. If [param variable] is not set, the function will return the element of the group.
```


* # Sprite Methods

```gdscript
#region Makers

makeSprite(tag: String, path: Variant = null, x: float = 0, y: float = 0) -> Sprite ##Creates and returns a [Sprite].

makeAnimatedSprite(tag: StringName, path: Variant = null, x: float = 0, y: float = 0) -> Sprite ##Creates and returns a animated [Sprite].

#region Adders
addSprite(object: String | Node, front: bool = false) -> void ##Add [Sprite] to the game.

addSpriteAt(object: Variant, order: int = -1) -> void ##Add a [Sprite] in a determined order.

addSpriteToCamera(object: Variant, camera: CameraCanvas | Node, front: bool = false) -> void ##Add a [Sprite] to a [param camera].

##Remove [Sprite] of the game. When [code]delete[/code] is true, the sprite will be remove completely.
removeSprite(object: Variant, delete: bool = false) -> void

#region Graphic
makeGraphic(object: Variant,width: float = 0.0,height: float = 0.0,color: StringName = 'FFFFFF') -> void

loadGraphic(object: String | Sprite, image: StringName, width: float = -1, height: float = -1) -> void ##Load image in the sprite.

##Changes the image size of the sprite.[br]
##[b]Note:[/br] Just works if the sprite is not animated.
setGraphicSize(object: String | Sprite, sizeX: float = -1, sizeY: float = -1) -> void

#region Order
setObjectOrder(object: Variant,order: int)  -> void ##Set the order of the object in the screen.

getObjectOrder(object: String | Node) -> int ##Returns the object's order.

#region Midpoint
getMidpointX(object: String | Sprite) -> float ##Returns the midpoint.x of the [param object]. See also [method getMidpointY].

getMidpointY(object: String | Sprite) -> float ##Returns the midpoint.y of the [param object]. See also [method getMidpointX].

#region Outro
spriteExists(tag: StringName) -> bool ##Returns if the sprite, created using [method makeSprite] or [method makeAnimatedSprite] or [method setVar], exists.

scaleObject(object: String | Sprite2D | Control, x: float | Vector2 = 1.0, y: float = 1.0, centered: bool = false) -> void: ##Scale the [param object].

setScrollFactor(object: String | Object, x: float = 1, y: float = 1) -> void ##Set the scroll factor from the sprite. This makes the object have a depth effect, [u]the lower the value, the greater the depth[/u].

setBlendMode(object: Variant, blend: StringName) -> void ##Set Object Blend mode, can be: [code]add,subtract,mix[/code]
```


* # Sprite Groups
```gdscript
createSpriteGroup(tag: StringName, index: int = game.dadGroup.get_index()) -> SpriteGroup ##Creates a [SpriteGroup]
```


* # Animation Methods

```gdscript
addAnimationByPrefix(object: String | Sprite, animName: String, xmlAnim: String, frameRate: float = 24, loop: bool = false) -> Dictionary: ##Add animation to a [Sprite] using the prefix of his image and returns the data.


addAnimationByIndices(object: String | Sprite, animName: String, xmlAnim: String, indices: Variant = [], frameRate: float = 24, loop: bool = false) -> Dictionary ##Add [Animation] to a [Sprite] using the prefix of his image and can set the frames that will be played. Also returns the data.

addAnimation(object: Variant, animName: StringName, frames: Array = [], frameRate: float = 24, loop: bool = false) -> Dictionary ##Add Animation Frames for the [param object], useful if you are creating custom [Icon]s

playAnim(object: String | Sprite, anim: StringName, force: bool = false, reverse: bool = false) -> void ##Makes the [param object] play a animation, if exists. If [param force] and the current anim as the same name, that anim will be restarted.

addOffset(object: String | Sprite, anim: StringName, offsetX: float, offsetY: float) -> void ##Add offset for the animation of the [param object].
```


* # Text Methods
```gdscript
makeText(tag: String,text: Variant = '', width: float = 500, x: float = 0, y:float = 0) -> GDText ##Creates a Text

setTextString(reference: Label | String, text: Variant = '') -> void ##Set the text string

getTextString(tag: StringName) -> String ##Returns the string of the Text

setTextColor(text: Label | String, color: Color | String) -> void ##Set the color from the text

setTextBorder(text: Label | String, border: float, color: Color | String= Color.BLACK) ##Set Text Border

setTextFont(text: Label | String, font = 'vcr.ttf') -> void ##Set the Font of the Text

setTextAlignment(tag: Label | String, alignmentHorizontal: String= 'left', alignmentVertical: String= '') -> void ##Set the Text Alignment

setTextSize(text: Label | String, size: float = 15) -> void ##Set the font's size of the Text

addText(text: Label | String, front: bool = false) -> void ##Add Text to game

textsExits(tag: StringName) -> bool ##Check if the Text as created
```


* # Tween Methods
```gdscript
startTween(tag: StringName,object: Variant, what: Dictionary,time = 1.0, easing: String = '') -> Tween

startTweenMethod(tag: StringName, from: Variant, to: Variant, time, ease: StringName, method: Callable) -> Tween ##Similar to [method Tween.tween_method].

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


cancelTween(tag: String) ##Cancel the Tween. See also [method startTween].

isTweenRunning(tag: StringName) -> bool ##Detect if the a Tween is running by its tag.

doTweenZoom(tag:StringName ,object: Variant, toZoom, time = 1.0, tweenEase: StringName = 'linear') -> Tween ##Create a TweenZoom for cameras.

##Create a Tween changing the x value, can be usefull not just for positions, but for anothers variables too, the same for the different tweens.
##Example: [codeblock]
##doTweenX('tween','boyfriend',2) #Make a tween of the boyfriend position.
##doTweenX('tween','boyfriend.offset',2) #Make a tween of the boyfriend offset.
##[/codeblock]
doTweenX(tag: StringName,object: Node2D | Node3D | Control | String, to: Variant, time: float = 1.0, tweenEase: StringName = 'linear') -> Tween

doTweenY(tag: StringName,object: Node2D | Node3D | Control | String, to: Variant, time = 1.0, tweenEase: StringName = 'linear') -> Tween

doTweenAlpha(tag: StringName, object: CanvasItem | String, to: float, time = 1.0, tweenEase: StringName = 'linear') -> Tween

doTweenColor(tag: StringName, object: CanvasItem | String,color: Variant, time = 1.0, tweenEase: StringName = 'linear') -> Tween

doTweenAngle(tag: StringName, object: Variant, to, time = 1.0, tweenEase: StringName = 'linear') -> Tween

#region Note Tweens
startNoteTween(tag: StringName,noteID, properties: Dictionary, time = 1.0, tweenEase: StringName = 'linear') -> Tween

noteTweenX(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween

noteTweenY(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween

noteTweenAlpha(tag: StringName,noteID,target = 0.0,time: float = 1.0,tweenEase: StringName = 'linear') -> Tween

noteTweenAngle(tag: StringName,noteID,target = 0.0,time: float = 1.0,tweenEase: StringName = 'linear') -> Tween

noteTweenDirection(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween

noteTweenColor(tag: StringName,noteID,target = 0.0,time = 1.0,tweenEase: StringName = 'linear') -> Tween
```


* # Note Methods
```gdscript
createStrumNote(image_path: StringName, note_data: int = 0, tag: String = '') ##Returns a new Strum Note. If you want to add the Strum to a group, see also [method addSpriteToGroup].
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

removeSpriteShader(object: Variant) -> void ##Remove the current shader from the object

#region Shader Values Methods
addShaderFloat(shader: Variant, parameter: StringName, value: float) ##Add [code]value[/code] to a [u][float] parameter[/u] of a [code]shader[/code] created using [method initShader].
		
setShaderParameter(shader: StringName, shaderVar: StringName, variable: Variant) -> void ##Sets the parameter of the [param shader].

getShaderFloat(shader: StringName, shaderVar: StringName) -> float ##Gets Shader Float

getShaderBool(shader: StringName, shaderVar: StringName) -> bool ##Get Shader Bool, see also [method initShader]
```


* # Game Methods
```gdscript
startCountdown() -> void ##Get Shader Bool, see also [method initShader]

endSong(skip_transition: bool = false) -> void ##Ends the song.

setHealth(value: float) -> void ##Sets the game health

getHealth() -> float: ##Returns the game health

startVideo(path: Variant, isCutscene: bool = true) -> VideoStreamPlayer ##Starts a Video.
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

scriptIsRunning(path: String) -> bool ##Detects if a script[u],created using [method addScript],[/u] is running.

getScript(path: String) -> Object ##Gets a script created from the [method addScript].

removeScript(path: String) ##Removes the script using its path.

##Calls a function in the script, returning a [Variant] that the function returns.
callScript(script: Variant,function: StringName = '', parameters: Array = []) -> Variant

##Calls a function for every script created, 
##returns a [Array] with the values returned from then if [code]return_values[/code] is true.
callOnScripts(function: StringName, parameters: Array = [], return_values: bool = false) -> Variant

callMethod(object: Object | String, function: String, variables: Array = []) -> Variant ##Calls a object method, if exists, and returns his value.

##Trigger Event, if [code]value2[/code] is setted, [variables] will be considered as a value1;[br]
##Example: [codeblock]
##triggerEvent('eventName','value1','value2') #Similar to the old versions of Psych Engine, more limited.
##
##triggerEvent('eventName',{'x': 0.0,'y': 0.0,'angle': 0.0}) #Can set multiply variables, useful for complex events
##[/codeblock]
triggerEvent(event: StringName,variables: Variant = '', value2: Variant = '')

##Disables a callback, useful if you no longer need to use them. 
##Example:
##[codeblock]
##disableCallback(self,'onUpdate') #This disable the game to call "onUpdate" in this script
##[/codeblock]
disableCallback(script: String | Object, function: String)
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
