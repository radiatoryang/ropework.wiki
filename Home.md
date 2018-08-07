Very basic documentation for now, still a lot left to build

- for core Yarn and YarnSpinner commands, consult the [YarnSpinner documentation](https://github.com/thesecretlab/YarnSpinner/blob/master/Documentation/README.md)
- this wiki just covers the extra Yarn commands implemented by Ropework
- Ropework Yarn commands follows syntax `<<(command) @ (parameters)>>` (the RopeworkManager is a GameObject named "@")
- Ropework Yarn command parameters must be separated with commas

# example Ropework Yarn script

is in [Assets/Ropework/examples/yarnScripts/RopeworkExample.yarn.txt](https://github.com/radiatoryang/ropework/blob/master/Assets/Ropework/example/yarnScripts/RopeworkExample.yarn.txt)

# basic Ropework Yarn commands

### `<<Scene @ (spriteName)>>`
set background image to (spriteName)

### `<<Show @ (spriteName),(x),(y)>>`
show (spriteName) at (x,y) in normalized screenspace (0.0-1.0)
- 0.0 is like 0% left / bottom of screen, 1.0 is like 100% right / top of screen
- for x or y, you can also use keywords like "right", "upper", "top" (0.75) or "middle", "center" (0.5) or "left", "lower", "bottom" (0.25)
- when x and/or y are omitted (e.g. `<<Show @ TreeSprite>>`) then they default to values of 0.5... thus, omitting both x and y would set the position to (0.5, 0.5) in normalized screenspace (center of the screen)

### `<<Hide @ (spriteName)>>`
hide any sprites called (spriteName)

### `<<Act @ (actorName),(spriteName),(x),(y)>>` (implemented in v0.2.0)
kind of like `<<Show>>` except it also has (actorName), which links the sprite to that character name
- anytime a character named (actorName) talks in a Yarn script, this sprite will automatically highlight
- also good for changing expressions, e.g. calling `<<Act @ Dog,dog_happy,left>>` and then `<<Act @ Dog,dog_sad>>` will change the Dog's sprite and preserve its positioning... this is better than tediously calling `<<Show @ dog_happy>>` and then `<<Hide @ dog_happy>>` and then `<<Show @ dog_sad>>`

### `<<ActExit @ (actorName)>>` (not implemented yet)
hide any sprite with any sprite name, as long as it was linked to (actorName)
- for example, if you called `<<Act @ Cat,cat_happy>>` or `<<Act @ Cat,cat_sad>>`, then you could remove the cat with `<<ActExit @ Cat>>` and it doesn't matter whether it's happy or sad 


# audio / video playback

### `<<Audio @ (audioClipName),("loop")>>` (not implemented yet)
plays an audio clip named (audioClipName)... if "loop" is present, it will loop the audio until stopped

### `<<AudioStop @ (audioClipName)>>` (not implemented yet)
stop playing any active audio clip named (audioClipName)... if (audioClipName) is "*" then it will stop playing all audio clips with any name

### `<<Video @ (videoClipName),("foreground"/"background"),("loop")>>` (not implemented yet)
plays a full screen video clip named (videoClipName)... if "loop" is present, it will loop the video until stopped
- your video can play on "foreground" layer (blocks all sprites but not text) or "background" layer (only blocks background image)... if omitted, defaults to "foreground"

### `VideoStop @ (videoClipName)>>` (not implemented yet)
stop playing any active video clip named (videoClipName)... if (videoClipName) is "*" then it will stop playing all video clips with any name



