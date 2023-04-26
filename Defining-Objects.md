Objects are what make a game more than a grey rectangle. In Tidalpp they are defined using .json files.

Any file path values need to be relative to the root, for example `images/box.bmp`. All these are optional, but if you don't put anything the object won't do anything. Here are the possible values:

**layer**: integer: Must be 0 or greater. If not included, defaults to 0. This represents the visual layer an object is on. An object on layer 1 will be drawn on top of an object on layer 0. The object in your game with the lowest layer value is the first object the engine spawns for you, and then it needs to spawn the rest. If two objects tie for lowest, the first found in the folder structure is used. Best practice would be to reserve layer 0 for this first object, and have it be a setup object that defines gravity, the background music and stuff like that. You could probably have pretty high layer values, like if you wanted something to always be on top, but I imagine this would cause a performance hit, so maybe keep things neat and next to each other on the layer stack.

**width**: integer: The horizontal size of the object. Defaults to 0. This is the size of the collision box and will transform the sprite if it isn't the exact same size.

**height**: integer: Same as width but vertical.

**sprite**: file: The path to a texture file that will be the visual for this object. If not included, the object will be invisible.

**font**: file: The path to a .ttf file that will be the font used if the text value is defined. Required for the text value.

**text**: string: Some text that will be shown, with the top left corner starting at the x and y of the object. Font size is currently not configurable. If an object has this and a sprite, the text is shown above the sprite.

**shape**: string: Can either be "box" or "wall" but more options will be added in the future. If not included, this object won't have any physics associated with it, including collisions. The "box" shape gives a collision box exactly equal to the width and height of the object, and "wall" is the same except the object isn't affected by gravity.

**ui**: WIP

**events**: object (a JSON object not a Tidalpp object): This is the meat of an object, and is complicated enough to have it's own page, so go read that.

To help you better understand, an example is provided in [example](../tree/main/example/)