* Strum Notes/ Notes / Hold Notes
```json
{
    "notes": {
        "assetPath": "image_path",
        "scale": 0.7,
        "data": {
            "left": {"prefix": "left prefix", "frameRate": 24.0},
            "down": {"prefix": "noteDown", "frameRate": 24.0},
            "up": {"prefix": "noteUp", "frameRate": 24.0},
            "right": {"prefix": "noteRight",}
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


