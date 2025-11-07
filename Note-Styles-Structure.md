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
```json
{
	"assetPath": "",
	"prefix": "xml name",
	"region": [x,y,width,height],
	"offsets": [x,y],
	"frameRate": 24.0
}
```

## Properties Info

`assetPath`: Image Path. _(Optional. If not set, the sprite will use the default assetPath set in )._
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

# Notes Json
### Properties

* `notes`: Notes Data
* `holdNotes`: Sustain Notes Data
* `strums`: Strum Notes Data

---



