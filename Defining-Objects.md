Objects are what make a game more than a grey rectangle. In Tidalpp they are defined using .json files. Any file path values need to be relative to the root, for example `images/box.bmp`. Here are the values:

**sprite**: file: The path to a .bmp file that will be the visual for this object.

**width**: integer: The horizontal size of the object. This is also the size of the collision box and will stretch the image and text if it isn't the exact same size.

**height**: integer: Same as width but vertical.

**font**: file: The path to a .ttf file that will be the font the text is rendered as.

**text**: string: Some text that will be shown on top of the image.

**shape**: string: Currently has to be "box" but more options will be available in the future.

**sound**: file: The path to a .wav file that will be played when the game starts. Once events and actions are added to objects (in the future) then this will be able to be played dynamically.

If any of these are missing Tidalpp will error out (this will be fixed in the future). An example is provided in [example](../tree/main/example/)