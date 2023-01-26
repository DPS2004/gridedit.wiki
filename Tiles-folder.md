The tiles folder stores all of your tiles as individual images.
For more customizability, tiles may also be given a .lua file of the same name.

# Lua tile format
Just like config.lua, the program expects a table to be returned.

## char
A single character representation of the tile. **Must be present for every tile if using the .txt format!**
```lua
tile.char = 'b'
```