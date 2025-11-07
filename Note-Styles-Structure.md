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


# Animation Names:

## Notes:
* `left`: left animation;  
* `down`: down animation;  
* `up`: up animation;  
* `right`: right animation;  

## Strum Notes:
* `leftStatic`: left static animation;
* `downStatic`: down static animation;
* `upStatic`: up static animation;
* `rightStatic`: right static animation;
---
* `leftPressed`: left pressed animation;
* `downPressed`: down pressed animation;
* `upPressed`: up pressed animation;
* `rightPressed`: right pressed animation;
---
* `leftStatic`: left static animation;
* `downStatic`: down static animation;
* `upStatic`: up static animation;
* `rightStatic`: right static animation;

## Hold Notes:
* `left`: left animation;  
* `down`: down animation;  
* `up`: up animation;  
* `right`: right animation;  
---
* `leftEnd`: left end animation;  
* `downEnd`: down end animation;  
* `upEnd`: up end animation;  
* `rightEnd`: right end animation;  


---

# Json Examples

## funkin.json (Notes Style)

```json
{
    "notes": {
        "assetPath": "noteSkins/notes",
        "scale": 0.7,
        "data": {
            "left": {"prefix": "noteLeft"},
            "down": {"prefix": "noteDown"},
            "up": {"prefix": "noteUp"},
            "right": {"prefix": "noteRight"}
        }
    },
    "strums": {
        "assetPath": "noteSkins/noteStrumline",
        "scale": 0.7,
        "data": {
            "leftStatic": {"prefix": "staticLeft"},
            "downStatic": {"prefix": "staticDown"},
            "upStatic": {"prefix": "staticUp"},
            "rightStatic": {"prefix": "staticRight"},
            "leftConfirm": {"prefix": "confirmLeft", "offsets": [40,40]},
            "downConfirm": {"prefix": "confirmDown", "offsets": [37,37]},
            "upConfirm": {"prefix": "confirmUp", "offsets": [40,40]},
            "rightConfirm": {"prefix": "confirmRight", "offsets": [40,40]},
            "leftPress": {"prefix": "pressLeft", "offsets": [-5,-5]},
            "downPress": {"prefix": "pressDown", "offsets": [-2,-5]},
            "upPress": {"prefix": "pressUp", "offsets": [-1,-1]},
            "rightPress": {"prefix": "pressRight", "offsets": [-3,-3]}
        }
    },
    "holdNote": {
        "assetPath": "noteSkins/NOTE_hold_assets",
        "offsets": [37,50],
        "data": {}
    }
}
```

## Hurt Notes Style (region example)

```json
{
    "notes": {
        "assetPath": "noteSkins/HURTNOTE_assets",
        "scale": 0.7,
        "data": {
            "left": {"prefix": "noteLeft"},
            "down": {"prefix": "noteDown"},
            "up": {"prefix": "noteUp"},
            "right": {"prefix": "noteRight"}
        }
    },
    "holdNote": {
        "assetPath": "noteSkins/HURTNOTE_hold_assets",
        "offsets": [37,50],
        "data": {			
            "left": {"region": [0,0,50,64]},
			"down": {"region": [0,0,50,64]},
			"up": {"region": [0,0,50,64]},
			"right": {"region": [0,0,50,64]},
			"leftEnd": {"region": [51,0,50,64]},
			"downEnd": {"region": [51,0,50,64]},
			"upEnd": {"region": [51,0,50,64]},
			"rightEnd": {"region": [51,0,50,64]}}
    }
}
```



