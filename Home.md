Very basic documentation for now, still a lot left to build

- for core Yarn and YarnSpinner commands, consult the [YarnSpinner documentation](https://github.com/thesecretlab/YarnSpinner/blob/master/Documentation/README.md)
- this wiki just covers the extra Yarn commands implemented by Ropework
- Ropework Yarn commands follows syntax `<<(command) @ (parameters)>>` (the RopeworkManager is a GameObject named "@")
- Ropework Yarn command parameters must be separated with commas

## example Ropework Yarn script

is in [Assets/Ropework/examples/yarnScripts/RopeworkExample.yarn.txt](https://github.com/radiatoryang/ropework/blob/master/Assets/Ropework/example/yarnScripts/RopeworkExample.yarn.txt)

## basic Ropework Yarn commands

### `<<Scene @ (spriteName)>>`
set background image to (spriteName)

### `<<Show @ (spriteName),(x),(y)>>`
show (spriteName) at (x,y) in normalized screenspace (0.0-1.0)
- 0.0 is like 0% left / bottom of screen, 1.0 is like 100% right / top of screen
- you can also use words like right/upper/top (0.75) or middle/center (0.5) or left/lower/bottom (0.25)

### `<<Show @ (spriteName)>>`
show (spriteName) at (0.5,0.5) in normalized screenspace (center of screen)

### `<<Hide @ (spriteName)>>`
hide any sprites called (spriteName)

