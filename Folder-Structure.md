This is a description of how your game folder should be structured so that Tidalpp understands it.

Hidden folders will be ignored.

In case-sensitive Unicode alphabetic order, the files and folders in the root will be loaded. If it comes upon a folder, the contents of that are loaded before continuing (recursively). If it comes upon a file, based on the extension of the filename certain behaviour occurs:

**.bmp** | **.jpg** | **.png** | **.svg**: Loaded as a texture for use as a sprite later

**.json**: An object is created based on the details in this file, see the Defining Objects page

**.ttf**: Loaded as a font for use as UI later

**.wav** | **.sfx**: Loaded as audio for an object to play later

Make sure the file extension matches the actual contents, because Tidalpp will probably process it based on the extension. Other file formats will be added in the future. The order files are loaded doesn't really matter, as all assets are loaded before objects are analyzed and the game starts doing stuff. The only thing that matters is the object with the lowest layer, which is explained there.