# Info:
Some functions were omitted because Godot already implements them natively or they can be accessed in other ways.  

Below is a list of the functions:

## Color Methods
[getColorFromHex()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getcolorfromhex----colorhtml)  
[getColorFromName()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getcolorfromname---colorfrom_string)  

## Keyboard Methods
[keyboardPressed()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#keyboardpressed---inputis_key_pressed)

## Random Methods
[getRandomFloat()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getrandomfloat---randf_range)  
[getRandomInt()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getrandomint---randi_range)

## Object Methods
[setObjectCamera()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getrandomint---randi_range)
[loadGraphic()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#loadgraphic----objecttexture)
[setGraphicSize()]
## Shader Methods
[setSpriteShader()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#setspriteshader----objectmaterial)  
[removeSpriteShader()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#removespriteshader----objectmaterial)

[setShader*()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#setspriteshader----objectmaterial)  
[getShader*()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#removespriteshader----objectmaterial)

# Color Methods
### `getColorFromHex` - > [Color.html](https://docs.godotengine.org/en/stable/classes/class_color.html#class-color-method-html)()
```gdscript
getColorFromHex('FFFFFFF') # Discarded ❌
Color.html('ffffff') # New Way✅
Color("ffffff") # Also works
```



**Note:** `Color()` does not accept strings starting with `0xFF`.
Instead of writing `0xFF000000`, just use `000000` (the last 6 characters).

### `getColorFromName` -> [Color.from_string](https://docs.godotengine.org/en/stable/classes/class_color.html#class-color-method-from-string)()
```gdscript
getColorFromName('RED') ## Discarded ❌
Color.from_string('red') ## New way ✅
```


# Keyboard Methods

### `keyboardPressed` -> [Input.is_key_pressed](https://docs.godotengine.org/en/stable/classes/class_input.html#class-input-method-is-key-pressed)()
```gdscript
keyboardPressed('b') ## Discarded ❌
Input.is_key_pressed(KEY_B) ## New way ✅
```

**Note:** `Input.is_key_pressed()` does not accept strings, instead, she uses keycodes; take a look at the full list _[here](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-key)_.


# Random Methods
### `getRandomFloat` -> [randf_range](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html#class-globalscope-method-randf-range)
```gdscript
getRandomFloat(50.0) ## Discarded ❌
randf_range(0.0,50.0) ## New way ✅
```

### `getRandomInt` -> [randi_range](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html#class-globalscope-method-randi-range)
```gdscript
getRandomInt(50) ## Discarded ❌
randf_range(0,50) ## New way ✅
```

## Object Methods

### `setObjectCamera` - > `addSprite(object, front, camera)`
```gdscript
setObjectCamera('sprite','hud') ## Discarded ❌
addSprite('sprite', false, 'hud') ## New way ✅
```

### `loadGraphic` - > `object.texture`
```gdscript
loadGraphic("sprite","image") ## Discarded ❌
setProperty("sprite.texture", Paths.texture(image)) ## New way ✅
```

### `setGraphicSize` - > `object.region_rect.size`
```gdscript
setGraphicSize("sprite",0.5,0.5) ## Discarded ❌
setProperty("sprite.region_rect.size", Vector2(0.5,0.5) ## New way ✅
```

## Shader Methods

## `setShader*` -> `setShaderParameter`
```gdscript
setShaderFloat("grey","strength",0.5) ## Discarded ❌
setShaderParameter("grey","strength",0.5) ## New way ✅

setShaderBool("grey","inverted", true) ## Discarded ❌
setShaderParam("grey","inverted", true) ## New way ✅
```

## `getShader*` -> `getShaderParameter`
```gdscript
getShaderFloat("grey","strength") ## Discarded ❌
getShaderParameter("grey","strength",0.5) ## New way ✅

getShaderBool("grey","inverted") ## Discarded ❌
setShaderParameter("grey","inverted") ## New way ✅
```

### `setSpriteShader` - > `object.material`
```gdscript
setSpriteShader(object, "Greyscale") ## Discarded ❌

var shader = initShader("Greyscale")
setProperty("object.material", shader) ## New way ✅
```

### `removeSpriteShader` - > `object.material`
```gdscript
removeSpriteShader(object) ## Discarded ❌
setProperty("object.material", null) ## New way ✅
```