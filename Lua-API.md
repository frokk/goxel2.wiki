you can extend goxel2 or procedurally generate art using Lua. currently Lua API is very basic with only 2 functions available but it will get mature by time.

---
### API

1. Create a box at x, y, z position:

```lua
GoxCreateBoxAt(x, y, z)
```

or Use the [vector3 library](https://github.com/pegvin/goxel2/wiki/Vector3-Library) provided by goxel2:

```lua
myPosition = Vector3.New(0, 0, 0)
GoxCreateBoxAt(myPosition:Get())
```

The function doesn't give any errors when the positions are out of bound.

2. Remove a box at x, y, z position:

```lua
GoxRemoveBoxAt(x, y, z)
```

3. Set color:

```lua
GoxSetColor(r, g, b)
```

The function changes the color which will be used when calling functions like `GoxCreateBoxAt`.

**Note**: the function clamps the given r, g, b between 0 to 255.

