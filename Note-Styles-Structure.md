# Data Structure
```json
{  
	"assetPath": "image_path",
	"scale": 1.0,
	"data": {"anim_name": {}},
	"offsets": [100,100],
	"frameRate": 24.0
}
```

## Properties Info

`assetPath`: Image Path. ($\color{#FFAAAA}{Essential!}$ _If it's not in the json, the game will crash)_

---

`scale`: Image scale. _(Optional. If not set, that value will be 1.0)._

---

`data: Dictionary`: Contains all the animations. ($\color{#FFAAAA}{Essential!}$ _If it's not in the json, the game will crash)_  
See more about in [Animation Data Structure](https://github.com/iMytDev/FNFGodot/wiki/Note-Styles-Structure#animation-data-structure)

---

`offsets: Array[x,y]`: Image Offset

---

`frameRate`: Animations Frame Rate. _(Optional. If not set, that value will be 24.0)._

---



# Animation Data Structure
```gdscript
{
	"prefix": "xml name"
	"region": [x,y,width,height] #The region of the image that will be cut. Note that this only works if the prefix is ​​not set or is invalid.
	"offsets": [x,y]
	"frameRate": 24.0 #Optional. If not set, the default value is 24.0.
}
```

# Notes Json
### Properties

* `notes`: Notes Data
* `holdNotes`: Sustain Notes Data
* `strums`: Strum Notes Data

---



