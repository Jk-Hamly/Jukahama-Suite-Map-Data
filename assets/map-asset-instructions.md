# Map assets: handoff guide for the addon

This is for whoever builds the in-game map addon. MapGen (this project) renders a topographic map of the WoW: Forever
open-world continents from the game's own terrain files and ships it into your addon's `assets` folder. This guide
covers:

- what is in that folder;
- how to load the data;
- how to draw the tiles;
- how to line the map up with in-game world coordinates.

Everything here is produced by MapGen; don't edit the files by hand, because the next ship overwrites them.

> **Changed on 2026-11-27: three zoom levels, not four.** If your addon was built against the earlier data:
>
> | Level | Before | Now |
> |---|---|---|
> | 0 | 0.5208 yd/px | 0.5208 yd/px (unchanged) |
> | 1 | 1.0417 yd/px | 1.0417 yd/px (unchanged) |
> | 2 | 2.0833 yd/px | **4.1667 yd/px** (the old level 3, renamed) |
> | 3 | 4.1667 yd/px | **gone** |
>
> - The 2.08 yd/px level was dropped. The old level 3 is now level 2, with the same pixels and the same tiles.
> - `map.levels` has keys 0, 1, 2. Texture paths use the new number: `...\surface\2\x_y` is 4.17 yd/px.
> - Levels no longer halve in resolution one step at a time: level 2 is **4x** coarser than level 1. Anything that
>   computed a level's size as `2^L` (yards per pixel, pixels per terrain tile, tile offsets) is wrong for level 2.
>   Read `map.levels[L].ypp` instead, everywhere.
> - Caves (`underground`) exist **only at level 0**. At levels 1 and 2 the cave map view is the dimmed surface.
> - Picking a level by zoom: use the nearest level on a log scale (section 4), not "the next level is double".

> **New on 2026-11-29: dungeon and raid maps.** `MapGenData.dungeons` (from `Dungeons.lua`) holds an indoor floor map
> of every dungeon and raid, keyed by its Map ID. They are shown on their own, not on the world map (section 6b).
> **Test first** whether the game gives the player's position inside an instance (section 6b, "Test in game first").

> **Changed on 2026-11-28: no `borders` layer.** Zone and subzone borders are no longer drawn or shipped.
> `map.layers` has `surface` and `underground` only; the views are surface = `surface`, subterranean = `surface`
> dimmed, then `underground`. Remove any code that draws `borders` tiles. Zones still come with the data: the zone
> lookup and names (section 6) tell you which zone a point is in.

---

## 0. The map we want: one world, Google Maps style

**Not** the default WoW behaviour. There is no stepping between a world view, continent maps and zone maps, no clicking
into a zone and no right-click to go back out. Instead:

- **One continuous map.** Kalimdor and the Eastern Kingdoms lie on one plane, separated by open sea, laid out like the
  in-game Azeroth map: Kalimdor in the west, the Eastern Kingdoms in the east and a little higher, a wide ocean between
  them. The layout is in the data (`map.atlas`, section 3). Use it as given; don't place the continents yourself.
- **Pan by dragging,** anywhere, including across the sea from one continent to the other.
- **Zoom with the mouse wheel,** smoothly and centred on the cursor, from the whole world down to the finest level
  (0.52 yards per pixel). The detail level of the tiles changes by itself as you zoom (section 4). The player never picks
  a continent, zone or level.
- **Never jump.** Opening the map, or the player crossing to another zone or continent, never changes the view by
  itself, except for an optional "centre on me" button or setting.
- **Clamp panning** to the world's bounds plus a margin (the union of every map's `atlas.bounds`), so the map can't be
  lost off-screen.
- **Everything else sits on top as overlays,** placed by world position (section 3): the player arrow, party members,
  pins and later labels. Zone names can show on hover, from the zone lookup (section 6), not by switching maps.
- **One toggle for the underground view:** draw the `subterranean` view instead of `surface` for the whole world.

The game's own UiMap system (zone maps and their rectangles) is only for converting positions (section 3). It is not
for navigation.

---

## 1. What you get

After the Ship step (MapGen control page, Ship tab, or `python -m src.package --ship`), your addon folder contains:

```
<YourAddon>/
  <YourAddon>.toc            yours
  assets/                    written by MapGen
    MapGenData.xml           loader: Root.lua, then one Data_<map>.lua per map
    Root.lua                 MapGenData.root = "Interface\AddOns\<YourAddon>\assets\"
    Data_azeroth.lua         Eastern Kingdoms: coordinates, tile lists, views, zones
    Data_kalimdor.lua        Kalimdor
    Dungeons.lua             dungeon and raid floor maps (section 6b)
    Tiles/<map>/<layer>/<level>/<x>_<y>.blp
    Tiles/<dungeon>/floor<k>/<level>/<x>_<y>.blp
    README.md                short version of this guide
    map-asset-instructions.md   this file
    ship.json                what was shipped, when, from which game build
```

MapGen only ever rewrites or removes its own files in `assets`: `Tiles`, `Data_*.lua`, `Dungeons.lua`, `Root.lua`, `MapGenData.xml`,
`README.md`, this file and `ship.json`. Anything else you put there is left alone.

### Load it

Add one line to your `.toc`, before your own files that use the data:

```
assets\MapGenData.xml
```

This defines one global table, `MapGenData`:

| Field | Meaning |
|---|---|
| `MapGenData.root` | Texture path prefix, e.g. `Interface\AddOns\YourAddon\assets\` |
| `MapGenData.atlas` | The one world map: `sea` = {r, g, b} background colour (0–255), `maps` = map keys from west to east |
| `MapGenData.maps["azeroth"]` | Eastern Kingdoms |
| `MapGenData.maps["kalimdor"]` | Kalimdor |
| `MapGenData.dungeons[mapID]` | Dungeon and raid floor maps, keyed by Map ID (section 6b) |

A raid whose map is open terrain (the Emerald Dream) may also appear in `MapGenData.maps` with no `atlas`. Draw only the
maps listed in `MapGenData.atlas.maps` on the world map.

The Lua data is about 1.2 MB and is loaded at login. The textures are loaded only when you create them.

---

## 2. The data of one map

`local map = MapGenData.maps["azeroth"]`:

| Field | Type | Meaning |
|---|---|---|
| `map.build` | string | Game build the map was rendered from, e.g. `"1.60.1.71037"` |
| `map.name` | string | Display name, e.g. `"Eastern Kingdoms"` |
| `map.id` | number | Map table ID, the 4th value of `UnitPosition` on this continent (0 Eastern Kingdoms, 1 Kalimdor) |
| `map.atlas` | table | Where this map lies on the one world map: `east`, `south` (shift in yards), `shift` (the same in terrain tiles), `bounds` = {x0, y0, x1, y1} in world-map yards |
| `map.H` | number | 17066.666…: half the width of the world grid, in yards |
| `map.T` | number | 533.333…: one terrain tile, in yards |
| `map.texture` | string | `string.format` pattern: layer, level, x, y; prefix it with `MapGenData.root` |
| `map.levels[L]` | table | `L` = 0, 1, 2: `ypp` (yards per pixel; read it, never compute it from `L`), `range` = {x0, y0, x1, y1} (512 px tile range; x1, y1 exclusive) |
| `map.layers[name]` | table | `name` = `surface`, `underground`; see below |
| `map.views` | table | `surface` and `subterranean`: the layers to draw, bottom to top |
| `map.zones` | table | Zone lookup per 33.3 yd chunk; see section 6 |
| `map.areas[id]` | table | `{name, parentAreaID, zoneAreaID}` for each AreaTable ID |

### Levels

| L | Yards per pixel (exact) | Pixels per terrain tile | Yards per 512 px tile | Notes |
|---|---|---|---|---|
| 0 | 0.5208 (= 533.33 / 1024) | 1024 | 266.67 | Most detailed: roads, props, buildings sharp. The only level with caves (`underground`) |
| 1 | 1.0417 (= 533.33 / 512) | 512 | 533.33 | Minimap resolution; one 512 px tile = one terrain tile |
| 2 | 4.1667 (= 533.33 / 128) | 128 | 2133.33 | Most zoomed out; source resolution of the height data (one pixel per height cell) |

- There are three levels (since 2026-11-27; the 2.08 yd/px level was dropped and the old level 3 renamed 2).
- Level 1 is 2x coarser than level 0, but level 2 is **4x** coarser than level 1. Always read `map.levels[L].ypp`;
  never compute it from `L`.
- `map.levels[L].ypp` is exact (a 64-bit float); the decimals above are rounded.
- Each level is drawn separately for its own scale (line widths, detail), so it is not just a shrunken copy of level 0.
- 128 px pieces (`underground`, level 0 only) cover a quarter of a 512 px tile's width: 66.67 yards.

### Layers

| Layer | `size` (px) | Format | Content |
|---|---|---|---|
| `surface` | 512 | BLP2 DXT1, opaque | Terrain colour, hillshade, contours and cliffs, water, roads, clouds over unfinished areas |
| `underground` | 128 | BLP2 DXT5, transparent | Caves and mines; level 0 only |

- `map.layers[name].tiles[L]["x_y"] == true` means the texture exists.
- For `surface` only: if a tile is missing, look in `map.layers.surface.fill[L]["x_y"]`. That is `{r, g, b}` (0–255), a tile of one flat colour, almost always open sea. Draw it with `SetColorTexture(r/255, g/255, b/255)`, or skip it when it equals `MapGenData.atlas.sea` and your background is that colour. If neither table has the key, nothing is there and the sea background shows.
- **Sea edges:** areas where the game has no terrain at all are painted as open sea, in exactly the sea colour the terrain uses near its edges. So the continents float in one seamless ocean of `MapGenData.atlas.sea`.
- `underground`: a missing tile means that piece is empty. Empty pieces are not shipped.
- Every texture has its full mipmap chain, down to 1 × 1.

### Views

| View | Draw, bottom to top |
|---|---|
| `surface` (normal map) | `surface` |
| `subterranean` (cave map) | `surface` dimmed with `SetVertexColor(0.35, 0.35, 0.35)`, then `underground` (caves exist only at level 0: zoomed out, this view is the dimmed surface) |

`map.views[view]` lists the same as `{layer = name, dim = 0.35}` entries.

---

## 3. Coordinates

All of MapGen uses one coordinate system. It is the game's own world coordinates, with no projection and the same scale
on both axes.

### World axes

- **World X grows north. World Y grows west.** Z is height.
- (0, 0) is the centre of the 64 × 64 grid of terrain tiles. The grid spans ±`H` = ±17066.67 yards on both axes.

### World to map pixel, at level L

```
px = (H - worldY) / ypp(L)        -- east is +px
py = (H - worldX) / ypp(L)        -- south is +py
```

`ypp(L)` is `map.levels[L].ypp`: 0.5208, 1.0417 or 4.1667.

- Pixel (0, 0) is the north-west corner of the whole grid, where worldX = worldY = +H. North is up.
- These are continuous coordinates: pixel `i` covers `[i, i+1)` and its centre is `i + 0.5`. Use the formula as it is; **don't add or subtract 0.5**.
- A tile `x_y` of a layer with tile size `s` covers pixels `[x*s, (x+1)*s)` by `[y*s, (y+1)*s)`.

### Map pixel to world

```
worldX = H - py * ypp(L)
worldY = H - px * ypp(L)
```

### The one world map (atlas coordinates)

Each continent has its own world coordinates, and both are centred on (0, 0), so they would overlap. On the one world
map, each map is shifted by its `map.atlas.east` and `map.atlas.south` (yards):

```
atlasX = (H - worldY) + map.atlas.east       -- yards east of the world map's origin
atlasY = (H - worldX) + map.atlas.south      -- yards south of it
pixel at level L:  ax = atlasX / ypp(L),  ay = atlasY / ypp(L)
```

- **One plane for everything:** the view, panning, zoom, the player arrow and pins all use atlas coordinates, so both continents share them.
- **Tile numbers:** the shifts are whole multiples of a level-2 tile (2133.3 yards). So a map's tiles stay on the world map's tile grid at every level and in every layer:
  - at level L, the map's tile `x_y` of size `s` is at world-map tile `x + east / (s * ypp(L))`, `y + south / (s * ypp(L))`;
  - those offsets are whole numbers.
- **Background:** fill everything with `MapGenData.atlas.sea`, then draw each map's tiles shifted.
- **The current layout:**
  - Kalimdor is not shifted.
  - The Eastern Kingdoms are 56 terrain tiles (29,867 yd) east and 12 (6,400 yd) north.
  - That matches the in-game world map's arrangement at true scale. The in-game art is not to scale: it draws the Eastern Kingdoms larger.
- **Back to world coordinates:** work out which map's `atlas.bounds` contains the point, then
  `worldY = H - (atlasX - map.atlas.east)` and `worldX = H - (atlasY - map.atlas.south)`.

### Where the player is

The game names `UnitPosition`'s values Y first, X second, but in **this** guide's terms the first value is the
north coordinate:

```lua
local north, west, _, mapID = UnitPosition("player")
-- north = worldX (grows north), west = worldY (grows west), mapID = Map table ID (0 = Eastern Kingdoms, 1 = Kalimdor)
```

This order is taken from how HereBeDragons, the widely used addon library, reads `UnitPosition` against
`C_Map.GetWorldPosFromMapPos`. **It has not been checked in game for this project yet. Do the checks in section 7
before relying on it.**

Find the map with `map.id == mapID`: 0 is `"azeroth"` (Eastern Kingdoms) and 1 is `"kalimdor"`. Then the player's
spot on the one world map is `atlasX = (map.H - west) + map.atlas.east`, `atlasY = (map.H - north) + map.atlas.south`.

Inside instances `UnitPosition` is expected to return nil (not yet checked in this game). Dungeons and raids are not
part of the world map; they have their own floor maps (section 6b).

### Blizzard zone maps (UiMap) on this map

You can place anything that has Blizzard zone-map coordinates, such as the 0–1 positions from `C_Map`, quest pins or
flight points. Convert a zone-map position to world coordinates with the game itself:

```lua
local _, pos = C_Map.GetWorldPosFromMapPos(uiMapID, CreateVector2D(mapX, mapY))  -- mapX, mapY in 0..1
local worldX, worldY = pos:GetXY()   -- first = north (worldX), second = west (worldY), as HereBeDragons uses it
```

Then use the formula above. MapGen's own data doesn't include zone rectangles, labels, flight points or points of
interest yet.

---

## 4. Drawing

### Pick a level

Let `yps` be the yards your map frame shows per screen pixel (zoom). Use the level whose `ypp` is nearest to it, on a
log scale (the control page's viewer does the same):

```lua
local function PickLevel(map, yps)
  local best, bestd
  for L = 0, #map.levels do                       -- levels are [0] .. [2]; # counts from [1]
    local d = math.abs(math.log(map.levels[L].ypp / yps))
    if not bestd or d < bestd then best, bestd = L, d end
  end
  return best
end
```

That draws level 0 up to about 0.74 yd per screen pixel, level 1 up to about 2.08, and level 2 beyond. Level 2 is shown
from 2× enlarged (just after the switch) down to a few percent with the whole world on screen. The full mipmap chain
keeps every level smooth at any size.

### Place the tiles

The view is one camera over the whole world: centred on the atlas point (`camX`, `camY`) in yards (section 3), at
`yps` yards per screen pixel. Each frame:

1. Fill the frame with `MapGenData.atlas.sea`.
2. For each layer of the view, draw that layer of every map.

Dragging moves (`camX`, `camY`) by the mouse movement × `yps`. The wheel changes `yps` by a factor (e.g. ×1.25 per
notch), keeping the atlas point under the cursor fixed.

```lua
local function DrawLayer(map, layerName, L, frame, camX, camY, yps, pool, dim)
  local layer, lv = map.layers[layerName], map.levels[L]
  local s, ypp = layer.size, lv.ypp
  local k = ypp / yps                                   -- screen pixels per level pixel
  local W, Hh = frame:GetWidth(), frame:GetHeight()
  -- this map's own level pixel at the frame's top-left corner (atlas yards -> the map's yards -> pixels)
  local px0 = (camX - map.atlas.east) / ypp - (W / 2) / k
  local py0 = (camY - map.atlas.south) / ypp - (Hh / 2) / k
  local x0, x1 = math.floor(px0 / s), math.floor((px0 + W / k) / s)
  local y0, y1 = math.floor(py0 / s), math.floor((py0 + Hh / k) / s)
  local tiles = layer.tiles[L]
  local fills = layer.fill and layer.fill[L]
  for ty = y0, y1 do
    for tx = x0, x1 do
      local key = tx .. "_" .. ty
      local tex
      if tiles[key] then
        tex = pool:Acquire()
        tex:SetTexture(MapGenData.root .. string.format(map.texture, layerName, L, tx, ty), "CLAMP", "CLAMP", "TRILINEAR")
      elseif fills and fills[key] then
        local c = fills[key]
        tex = pool:Acquire()
        tex:SetColorTexture(c[1] / 255, c[2] / 255, c[3] / 255)
      end
      if tex then
        local left, top = (tx * s - px0) * k, (ty * s - py0) * k
        tex:ClearAllPoints()
        tex:SetPoint("TOPLEFT", frame, "TOPLEFT", left, -top)
        tex:SetSize(s * k, s * k)
        if dim then tex:SetVertexColor(dim, dim, dim) else tex:SetVertexColor(1, 1, 1) end
        tex:Show()
      end
    end
  end
end
```

```lua
local function DrawWorld(frame, camX, camY, yps, viewName, pool)
  local c = MapGenData.atlas.sea                       -- background: the ocean between the continents
  frame.bg:SetColorTexture(c[1] / 255, c[2] / 255, c[3] / 255)
  for _, step in ipairs(MapGenData.maps.azeroth.views[viewName]) do   -- views are the same for every map
    for _, key in ipairs(MapGenData.atlas.maps) do
      local map = MapGenData.maps[key]
      DrawLayer(map, step.layer, PickLevel(map, yps), frame, camX, camY, yps, pool, step.dim)
    end
  end
end
```

`DrawLayer` only visits the tile positions inside the frame and only creates textures for tiles that exist, so a
continent off-screen costs almost nothing.

Notes:

- **Draw order:** draw the layers of a view in order, giving each layer a higher draw sublevel (or its own child frame) than the one below.
- **Release off-screen tiles:**
  - Create textures only for visible tiles, and release them when they leave the view (a texture pool).
  - Level 0 of Eastern Kingdoms alone is about 1,800 surface textures plus a few thousand cave pieces.
  - At 1920×1080 you need at most about 15 surface textures, plus some cave pieces in the cave view.
- **Hairline gaps:** if thin gaps show between tiles at some zooms, snap each tile's edges to whole screen pixels. Round its left and right edges, and use their difference as the width. Don't overlap tiles.
- **Clipping:** clip to your frame (`frame:SetClipsChildren(true)`).
- **Player arrow:** take the player's atlas point (section 3), then screen x = `W/2 + (atlasX - camX) / yps` and screen y = `Hh/2 + (atlasY - camY) / yps`. Every overlay is placed this way.

---

## 5. Texture facts

- **Format:** BLP2. `surface` is DXT1 without alpha, 512 × 512. `underground` is DXT5, 128 × 128. Every texture has its full mipmap chain down to 1 × 1: 10 levels for surface tiles, 8 for the 128 px pieces.
- **Size per texture:** surface about 176 KB; underground pieces about 23 KB each.
- **Total:** about 1.5 GB for both continents, 30,500 files.
- **Mip chain:** the first version shipped only one mipmap. Zoomed out past the coarsest level the game then drew garbage, because it samples the smaller copies. Since 2026-11-25 every texture carries the full chain (about 6.5% more size); no addon change is needed.

---

## 6. Zones

`map.zones`:

| Field | Meaning |
|---|---|
| `chunk_yd` | 33.333 yards: one terrain chunk |
| `origin_chunk` | `{col, row}`: global chunk index of the lookup's north-west chunk |
| `size` | `{cols, rows}` |
| `rle` | `{areaID, count, areaID, count, ...}`: run-length encoded, row by row from the north-west; areaID 0 = no data |

```lua
local function ZoneAt(map, worldX, worldY)
  local z = map.zones
  local col = math.floor((map.H - worldY) / z.chunk_yd) - z.origin_chunk[1]
  local row = math.floor((map.H - worldX) / z.chunk_yd) - z.origin_chunk[2]
  if col < 0 or row < 0 or col >= z.size[1] or row >= z.size[2] then return nil end
  local idx, i = row * z.size[1] + col, 1          -- 0-based cell index
  while i <= #z.rle do                             -- decode once into an array if you call this often
    if idx < z.rle[i + 1] then
      local id = z.rle[i]
      return id ~= 0 and id or nil
    end
    idx = idx - z.rle[i + 1]; i = i + 2
  end
end
-- local a = map.areas[id]  -> a[1] name, a[2] parent area ID, a[3] zone area ID (map.areas[a[3]][1] = zone name)
```

These are the same zone IDs the game itself uses for each chunk. Zone borders are not drawn on the map (since
2026-11-28); if you want to show them, you can outline zones yourself from this lookup.

---

## 6b. Dungeons and raids

Every dungeon and raid has its own floor map, drawn from the game's model files with each model's own textures (the
same way MapGen draws Undercity and Ironforge). These maps don't sit on the world map. Show one **instead of** the
world map while the player is inside that instance.

### Test in game first

Several things this depends on are unknown in Forever. Run these tests and report the printed values before building
the full feature:

1. **Which dungeon is this?** Inside a dungeon (e.g. the Deadmines or Shadowfang Keep), run
   `/dump GetInstanceInfo()`. The 8th value is the Map ID. `MapGenData.dungeons[thatID]` must exist and have the
   right `name`. Deadmines is 36, Shadowfang Keep 33, Naxxramas 533.
2. **Is there a player position?** In the same place, run `/dump UnitPosition("player")`.
   - **nil (expected):** the game hides positions inside instances. There is no player arrow and no automatic floor.
     Show the map, start on the largest floor and let the player switch floors (see "Without a position" below).
   - **Four values:** check them as in section 7: walk north, the first value grows; walk west, the second grows.
     The 4th value must be the same Map ID as in test 1. Then stand on an obvious spot (a doorway, the centre of a
     round room) and check that the arrow lands on it at level 0.
3. **Is there a height?** If test 2 gave values, run it again on two floors, e.g. at the bottom of the Deadmines and
   on the ship's deck. If the 3rd value changes by roughly the height difference, use it to pick the floor
   automatically. If it is always 0, it can't.
4. **Other sources** (only if test 2 gave nil): `/dump C_Map.GetBestMapForUnit("player")` and
   `/dump C_Map.GetPlayerMapPosition(C_Map.GetBestMapForUnit("player") or 0, "player")`. Forever has no dungeon
   maps of its own, so expect nil or the outdoor zone; report what you get.

Report: the dungeon, where you stood, and the output of each `/dump`.

### The data

`local dun = MapGenData.dungeons[mapID]`:

| Field | Meaning |
|---|---|
| `dun.id` | Map table ID: the 8th value of `GetInstanceInfo()`, and the 4th of `UnitPosition` if it works |
| `dun.key` | MapGen's folder name for the map, e.g. `"deadminesinstance"` |
| `dun.name`, `dun.kind` | Display name; `"dungeon"` or `"raid"` |
| `dun.H` | 17066.666…, as `map.H` |
| `dun.levels[L]` | `L` = 0 (0.52 yd/px) and 1 (1.04 yd/px): `ypp`. There is no coarser level; draw level 1 smaller when zoomed out |
| `dun.size` | Piece size in pixels: 128 |
| `dun.texture` | `string.format` pattern: floor number, level, x, y; prefix it with `MapGenData.root` |
| `dun.floors[k]` | Floor `k` (1 = lowest): `z_min`, `z_max` (world height range in yards), `tiles[L]["x_y"] = true` (its pieces) |

Coordinates are the continents' formula with no atlas shift: level pixel `x = (dun.H - worldY) / ypp`,
`y = (dun.H - worldX) / ypp` (section 3). Piece `x_y` covers level pixels `[x*128, (x+1)*128)` by `[y*128, (y+1)*128)`.

### Drawing a floor

- Give the dungeon map its own camera (centre in yards, `yps` as for the world map). On opening, fit it to the floor:
  take the smallest and largest `x` and `y` of `floor.tiles[1]`; the floor spans level-1 pixels `x0*128` to
  `(x1+1)*128` (and the same for `y`). Multiply by `dun.levels[1].ypp` to get yards.
- Fill the frame with parchment, `{226, 214, 180}`. The pieces are DXT5 with transparency: the floors are opaque,
  hatched rock fades out around the walls, and everything else is transparent so the parchment shows.
- Pick the level with `PickLevel(dun, yps)` (section 4); it works on `dun.levels` as it does on `map.levels`.
- Draw every listed piece of the floor at that level, placed as in `DrawLayer` with `px0 = camX / ypp - (W / 2) / k`,
  `py0 = camY / ypp - (Hh / 2) / k` (no atlas shift), and the texture
  `MapGenData.root .. string.format(dun.texture, floorIndex, L, tx, ty)`. Pieces that are not listed are empty.
- Draw one floor at a time. Floors are found from the models' heights; each shows only the walkable surfaces in its
  height range, so ceilings and the floors above don't cover it.

### Choosing the floor

- **With a position and a height** (tests 2 and 3 pass): use the floor whose `z_min`..`z_max` contains the player's
  height; if none does, the nearest one.
- **Without a position:** a floor dropdown or buttons (`Floor 1` .. `Floor n`, lowest first). Start on the floor with
  the most pieces at level 1, and remember the last floor per dungeon for the session.

### Known limits

- Floors come from height ranges, so a tall building can put two storeys into one floor where they overlap
  (Shadowfang Keep's tower). Its houses outside also show up as small separate rooms away from the keep.
- Open-air ones (Zul'Gurub, Ruins of Ahn'Qiraj) show their temples and ruins as floors, not the open ground
  between them. The Emerald Dream is open terrain only and has no floor map.
- No labels, boss markers or entrances yet.

---

## 7. Lining up with the game: checks to run

MapGen's maths matches the game's data files exactly. The continent IDs come from the game's Map table (0 =
Eastern Kingdoms, 1 = Kalimdor), and Elwynn Forest's zone map is UiMap 1429 in this build. Still unconfirmed in a
running client: the order of `UnitPosition`'s values, and that its 4th value is that map ID. Check these before building on them:

1. **Axes:** stand anywhere and print `UnitPosition("player")`.
   - Walk north: the first value must grow.
   - Walk west: the second value must grow.
   - If not, the order in section 3 is swapped. Fix it in one place, your `UnitPosition` reading.
2. **Continent IDs:** print the 4th value on each continent. Expect 0 in the Eastern Kingdoms and 1 in Kalimdor.
3. **Landmark:**
   - Stand on a sharp feature: the end of a dock, a bridge centre, or a road crossing such as the one at Goldshire.
   - Draw the player arrow with the formula, at level 0.
   - It must sit on that feature within about 1 pixel at level 2 (4 yards) or a few pixels at level 0.
   - Check a second landmark far away (e.g. Booty Bay or Ironforge's gate) to rule out a scale error.
4. **Zone map:**
   - Convert the corners of a Blizzard zone map to world coordinates with `C_Map.GetWorldPosFromMapPos(uiMapID, CreateVector2D(0, 0))` and `(1, 1)`, e.g. Elwynn Forest, uiMapID 1429.
   - Draw that rectangle on this map. It should frame the zone: check with the zone lookup (section 6) that the points
     inside report Elwynn Forest.
5. **Underground:** in a mine (e.g. Fargodeep Mine in Elwynn), switch to the subterranean view. The arrow should follow the cave passages.
6. **Dungeons:** the tests in section 6b ("Test in game first").

**If something is off:** a constant offset, mirrored movement or exactly half a pixel all point to a convention mistake
(swapped axes, a sign, or a half pixel). **Fix the formula; never add a correction offset.** Report what you found
(the printed values, where you stood, the expected and actual pixel) so MapGen's coordinate notes can be updated.

---

## 8. Updates

- **When the game patches:** MapGen re-renders what changed, re-converts only those tiles, and the next Ship copies only changed files.
- **`map.build`:** says which game build the data matches.
- **Stable between versions:** `MapGenData.maps[key]`, the layer names, the tile naming and the coordinate formula. New data (labels, flight points, zone rectangles) will be added as new fields.
- **The world layout can be tuned:** the continents' placement may change (`ATLAS` in MapGen's `src/package.py`). Always read the shifts from `map.atlas`; never hard-code them. Save positions such as user pins in world coordinates plus the map ID, not atlas coordinates, so they survive a layout change.
