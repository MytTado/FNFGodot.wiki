## Why These Functions Were Not Added?
Some functions were not created because they could already be used, either internally or in a way that already exists.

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