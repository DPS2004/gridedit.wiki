Projects are placed in the data folder for GridEdit. It is suggested to make a copy of the template project instead of starting from scratch.

# config.lua
This is where the basic information about your project is stored. All configuration is stored as a Lua table.

## projectname
The name of your project. This is how it will appear in the project selector.
```lua
config.projectname = 'Template'
```

## tilesize
The resolution for a tile in your project. If tile images go beyond this size, they will be anchored at the bottom left of the image.
```lua
config.tilesize.x,config.tilesize.y = 16, 16
```

## camera
Enables or disables the camera function. If enabled, GridEdit will allow you to set the size of the camera, and will let you pan with the arrow keys.
This is most useful for large maps.
```lua
config.camera = false
```

## outputformat
GridEdit can export data as json or a custom .txt format. Specify the format you want to use here.
```lua
config.format = 'json'
```

# palette.lua
Palettes are stored here.

Palettes are on a per layer basis. In order to define a single palette for all layers, set the layer number to -1.

Tile names should be the same as the filenames in /tiles/ without any extensions.

