# Info:
Some functions were omitted because Godot already implements them natively or they can be accessed in other ways.  

Below is a list of the functions:

## Color Methods
[getColorFromHex()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getcolorfromhex----colorhtml)  
[getColorFromName()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getcolorfromname---colorfrom_string)  

## Group Methods
[setPropertyFromGroup()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#setpropertyfromgroup---setproperty)  
[getPropertyFromGroup()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getpropertyfromgroup---getproperty) 

## Keyboard Methods
[keyboardJustPressed()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#keyboardpressed---inputis_key_pressed)

## Random Methods
[getRandomFloat()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getrandomfloat---randf_range)  
[getRandomInt()](https://github.com/iMytDev/FNFGodot/wiki/FunkinGD-%E2%80%90-Lua-Function-Equivalents-with-Godot-Functions#getrandomint---randi_range)

# Color Methods
### `getColorFromHex` - > Color.[html](https://docs.godotengine.org/en/stable/classes/class_color.html#class-color-method-html)()
```gdscript
getColorFromHex('FFFFFFF') # Discarded ❌
Color.html('ffffff') # or Color.WHITE ✅
```

**Note:** `Color.html()` does not accept strings starting with `0xFF`.
Instead of writing `0xFF000000`, just use `000000`, the last 6 characters.

### `getColorFromName` -> Color.[from_string](https://docs.godotengine.org/en/stable/classes/class_color.html#class-color-method-from-string)()
```gdscript
getColorFromName('RED') ## Discarded ❌
Color.from_string('red') ## Correct way ✅
```

# Group Methods 

#### `setPropertyFromGroup` -> `setProperty`
This is not added because `setProperty` already lets you access group elements directly using array indexing + dot syntax.

Example: 
```gdscript
setPropertyFromGroup('playerStrums',0,'x',0.0) ## Discarded ❌
setProperty('playerStrums.members[0].x', 0.0) ## Correct way  ✅
```

#### `getPropertyFromGroup` -> `getProperty`

This is not added because `getProperty` already lets you get group properties directly using array indexing + dot syntax.

Example: 
```gdscript
getPropertyFromGroup('playerStrums',0,'x') ## Discarded ❌
getProperty('playerStrums.members[0].x') ## Correct way ✅
```


# Keyboard Methods

### `keyboardPressed` -> Input.[is_key_pressed](https://docs.godotengine.org/en/stable/classes/class_input.html#class-input-method-is-key-pressed)()
```gdscript
keyboardPressed('b') ## Discarded ❌
Input.is_key_pressed(KEY_B) ## Correct way ✅
```

**Note:** `Input.is_key_pressed()` does not accept strings, instead, she uses keycodes; take a look at the full list _[here](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-key)_.


# Random Methods
### `getRandomFloat` -> [randf_range](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html#class-globalscope-method-randf-range)
```gdscript
getRandomFloat(50.0) ## Discarded ❌
randf_range(0.0,50.0) ## Correct way ✅
```

### `getRandomInt` -> [randi_range](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html#class-globalscope-method-randi-range)
```gdscript
getRandomInt(50) ## Discarded ❌
randf_range(0,50) ## Correct way ✅
```
