* # Camera Methods
```gdscript

##Create and returns a CameraCanvas
createCamera(target: String) -> CameraCanvas

##Sets the game camera target
cameraSetTarget(target: String("boyfriend","girlfriend","dad")) -> void

##Do Camera Flash
cameraFlash(cam: String | CameraCanvas, flashColor: String | Color, time: float = 1.0, force: _bool_ = false) -> void

##Make a camera shake.
cameraShake(cam: StringName, intensity: float = 0.0, time: float = 1.0) -> void

##Make a fade in, or out, in the camera.
cameraFade(cam_name: StringName, color: String | Color = '000000', time: float = 1.0, force: bool = false, fadeIn: bool = true) -> void

##Returns a [CameraCanvas] created using [method createCamera], or the game's camera, named with [param camera]
getCamera(camera: Variant) -> CameraCanvas
```