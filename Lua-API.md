you can extend goxel2 or procedurally generate art using Lua. currently Lua API is very basic with only 2 functions available but it will get mature by time.

---
### API

1. Create a box at x, y, z position:

```lua
x = 0
y = 0
z = 0
GoxCreateBoxAt(x, y, z)
```

The function doesn't give any errors when the positions are out of bound.

2. Remove a box at x, y, z position:

```lua
x = 0
y = 0
z = 0
GoxRemoveBoxAt(x, y, z)
```

The function doesn't give any errors when the positions are out of bound.

