The tiles folder stores all of your tiles as individual images.
For more customizability, tiles may also be given a .lua file of the same name.

# Lua tile format
Just like config.lua, the program expects a table to be returned.

## char
A single character representation of the tile. **Must be present for every tile if using the .txt format!**
```lua
tile.char = 'b'
```

## properties
Extra properties that can be edited from inside GridEdit.
```lua
tile.properties = {
	int_val = 'int',
	float_val = 'float',
	bool_val = 'bool',
	string_val = 'string'
}
```

## defaults
Can be used to set default values for properties
```lua
tile.defaults = {
	int_val = 0,
	float_val = 0.5,
	bool_val = true,
	string_val = 'string'
}
```