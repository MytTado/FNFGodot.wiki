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

`data`: Contains all the animations. ($\color{#FFAAAA}{Essential!}$ _If it's not in the json, the game will crash)_  
See more about in [Animation Data Structure](https://github.com/iMytDev/FNFGodot/wiki/Note-Styles-Structure#animation-data-structure)

---

`offsets: Array[x,y]`: Offset _(Optional. If not set, that value will be [100,100])._

---

`frameRate`: Animations Frame Rate. _(Optional. If not set, that value will be 24.0)._

---



# Animation Data Structure
```json
{
	"assetPath": "",
	"prefix": "xml name",
	"region": [0.0,0.0,0.0,0.0],
	"offsets": [0.0,0.0],
	"frameRate": 24.0
}
```

## Properties Info

`assetPath`: Image Path. _(Optional. If not set, the sprite will use the default `assetPath` set in its [Data](https://github.com/iMytDev/FNFGodot/wiki/Note-Styles-Structure#data-structure))._

---

`scale`: Image scale. _(Optional. If not set, that value will be 1.0)._

---

`prefix`: Animation's xml name 

---

`region: Array[x,y,width,height]`: The part of the image that will be displayed in the sprite.  
**Note**: This value is only used when the `prefix`has not been set.

---

`offsets: Array[x,y]`: Animation Offset _(Optional. If not set, The sprite will use the `offset` set in the [Data](https://github.com/iMytDev/FNFGodot/wiki/Note-Styles-Structure#data-structure)).__

---

`frameRate`: Animations Frame Rate. _(Optional. If not set, the sprite will use the default `frameRate` set in its [Data](https://github.com/iMytDev/FNFGodot/wiki/Note-Styles-Structure#data-structure))._

---

# Json Properties
## Notes
* `notes`: Notes Data.
* `holdNotes`: Sustain Notes Data.
* `strums`: Strum Notes Data.

## Splashes
* `holdNoteCover`: Splash Data from Sustain Note.
* `noteSplash`: Splash from Hit Notes.


#Animation Names:

## Notes:
`left`: left animation;
'down': down animation;
'down': down animation;
---



