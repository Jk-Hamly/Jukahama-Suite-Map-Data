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

> **Changed on 2026-12-09: smaller textures, same levels.** The data shrank from about 1.6 GB to about 0.6 GB, at
> some loss of sharpness. Nothing in the Lua data changed: the same levels, tile grid, `size` values and file names.
>
> | Textures | Before | Now |
> |---|---|---|
> | World `surface`, level 0 | 512 × 512 DXT1 | **256 × 256** DXT1, drawn over the same 512 px tile |
> | World `underground`, level 0 | 128 × 128 DXT5 | **64 × 64** DXT1 with 1-bit alpha, drawn over the same 128 px piece |
> | World `underground`, other levels | 128 × 128 DXT5 | 128 × 128 **DXT1 with 1-bit alpha** |
> | Dungeon floors, level -1 | 128 × 128 DXT5 | **64 × 64** DXT1 with 1-bit alpha, drawn over the same 128 px piece |
> | Dungeon floors, level 0 | 128 × 128 DXT5 | 128 × 128 **DXT1 with 1-bit alpha** |
>
> - Size every tile and piece from the layer's `size` (or `dun.size`) and the level's `ypp`, as `DrawLayer` does
>   (section 4), never from the texture's own pixel size; the game stretches the smaller textures to fit.
> - 1-bit alpha: each pixel is fully drawn or fully transparent, so cave and floor edges are hard (no soft fade).
>   Keep the same blend mode; no code change is needed. If a faint dark fringe shows along those edges when zoomed
>   in, that is the game's filtering of the transparent pixels; report it.
> - Details: section 5.

> **Not shipped (2026-12-08):** the navigation network (`MapGenData.navigation`, `Navigation.lua`) is no longer in
> the data. Section 6c describes it for when it returns; until then `MapGenData.navigation` is nil.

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

MapGen only ever rewrites or removes its own files in `assets`: `Tiles`, `Data_*.lua`, `Dungeons.lua`, `Navigation.lua`, `Root.lua`, `MapGenData.xml`,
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
| `MapGenData.navigation` | Route network: nodes, and links typed road / port / flight (section 6c) |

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
| `underground` | 128 | BLP2 DXT1 with 1-bit alpha, transparent | Caves and mines; level 0 only |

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

- **Format:** BLP2. `surface` is DXT1 without alpha, 512 × 512. `underground` and the dungeon floors are DXT1 with 1-bit alpha (each pixel fully drawn or fully transparent), 128 × 128. Every texture has its full mipmap chain down to 1 × 1.
- **Smaller textures at the finest level (2026-12-09):** world level 0 and dungeon level -1 are stored at half width and height (surface 256 × 256, pieces 64 × 64) and drawn stretched over the same tile. The levels, tile grid, `size` and file names are unchanged, so code that sizes each tile from `size` and the level (as `DrawLayer` does with `SetSize(s * k, s * k)`) needs no change. Never size a tile from its texture's own pixel size.
- **Size per texture:** surface about 176 KB (44 KB at level 0); underground pieces about 11 KB (3 KB at level 0).
- **Total:** about 0.6 GB for both continents and the dungeons (was 1.6 GB before 2026-12-09).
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

**Instances MapGen could not render use the default Blizzard map.** Inside an instance, take its Map ID (8th value of
`GetInstanceInfo()`) and pick, in this order:

1. `MapGenData.dungeons[mapID]` exists: its floor maps (this section).
2. Otherwise: do nothing. Leave Blizzard's own world map frame and behaviour completely untouched for that instance
   (don't hide it, don't draw over it, don't swap textures). This covers instances not released yet (encrypted in the
   game files), new instances added by a patch before MapGen renders them, ones whose render failed, and ones whose
   every floor the map maker marked not correct.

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
| `dun.levels[L]` | `L` = -1 (0.26 yd/px) and 0 (0.52 yd/px), since 2026-12-06: `ypp`. There is no coarser level; draw level 0 smaller when zoomed out (the textures carry their mipmaps), level -1 when zoomed in |
| `dun.size` | Piece size in level pixels: 128 (the level -1 textures are 64 × 64, drawn stretched over it) |
| `dun.texture` | `string.format` pattern: floor number, level, x, y; prefix it with `MapGenData.root` |
| `dun.floors[k]` | Floor `k` (lowest first within each wing; floors the map maker marked not correct are left out and the rest numbered 1..n): `name` (the floor's name, only when the map maker gave one: show it in the floor picker instead of "Floor k"), `wing`, `z_min`, `z_max` (world height range in yards), `tiles[L]["x_y"] = true` (its pieces), `labels` (room names from the game, `{name, x, y}` in world yards; only on floors that have named rooms; draw them as text at that position, like zone labels) |
| `dun.wings[w]` | Wing `w`: `floors` = its floor numbers (lowest first), `reached` (always true now; kept for older data), `name` = the wing's name when the map maker gave one (else nil). Wings are parts of the instance players can't walk between (Scarlet Monastery's four), parts split by a wing border the map maker set (Upper and Lower Blackrock Spire), or as the map maker drew them; most instances have one. Since 2026-12-07 also (each only when known): `key` (a stable short name, e.g. `"graveyard"`), `lfg` (the wing's dungeon-finder ID), `entrances` = `{x, y, z, floor}` where players appear when zoning into this wing (the server's zone-in points for the classic instances; for the WoW Forever instances, where the instance's exit portal stands, a few yards behind the spot players appear on), `links` = `{x, y, z, to, floor, to_floor}` where this wing joins wing `to` (a door or stair between two parts of one instance; `floor` on this side, `to_floor` on the other), `subzones` = the room names on its floors (the game's subzone text) |
| `dun.floors[k].cover` | Where floor `k` has drawn ground, for picking the floor from a position (2026-12-07): `{x0, y0, cell, runs}`, `cell` = 4 yd; each run `{ix, iy, n}` covers the cells `ix` along world X and `iy .. iy + n - 1` along world Y; a position (worldX, worldY) is cell `floor((worldX - x0) / cell)`, `floor((worldY - y0) / cell)` |
| `dun.entrances` | The entrance arrows the draw used (2026-12-06), each `{x1, y1, x2, y2, z, width}`: from the outside point `x1, y1` to the inside point `x2, y2` (world X north, world Y west, yards), `z` the height at the outside end (absent when unknown), `width` the portal's width in yards. Drawn by the map maker or found automatically at the entrance. Nil when the game's entrance triggers decided. Use them to mark where players come in (an arrow or a door symbol at `x1, y1` pointing to `x2, y2`) |

Coordinates are the continents' formula with no atlas shift: level pixel `x = (dun.H - worldY) / ypp`,
`y = (dun.H - worldX) / ypp` (section 3). Piece `x_y` covers level pixels `[x*128, (x+1)*128)` by `[y*128, (y+1)*128)`.

### Drawing a floor

- Give the dungeon map its own camera (centre in yards, `yps` as for the world map). On opening, fit it to the floor:
  take the smallest and largest `x` and `y` of `floor.tiles[0]`; the floor spans level-0 pixels `x0*128` to
  `(x1+1)*128` (and the same for `y`). Multiply by `dun.levels[0].ypp` to get yards.
- Fill the frame with parchment, `{226, 214, 180}`. The pieces are DXT1 with 1-bit transparency (hard edges): only what players can
  reach is drawn (opaque, with a dark wall line along its edge); everything else is transparent so the parchment
  shows.
- Pick the level with `PickLevel(dun, yps)` (section 4); it works on `dun.levels` as it does on `map.levels`.
- Draw every listed piece of the floor at that level, placed as in `DrawLayer` with `px0 = camX / ypp - (W / 2) / k`,
  `py0 = camY / ypp - (Hh / 2) / k` (no atlas shift), and the texture
  `MapGenData.root .. string.format(dun.texture, floorIndex, L, tx, ty)`. Pieces that are not listed are empty.
- Draw one floor at a time. Floors are found from the models' heights; each shows only the walkable surfaces in its
  height range, so ceilings and the floors above don't cover it. Only surfaces players can reach from an entrance
  are drawn (walking, swimming, wading through lava, dropping down); lava and water away from them are left out.
- An instance's terrain (open-air ones, harbours, courtyards) is part of its floor maps, in the same style; there
  is no separate outdoor map for instances.

### Choosing the floor

None of this is tested in game yet (see "Test in game first"). Pick the **wing** first, in this order, using the
first source that gives an answer:

1. **Dungeon finder:** if the player is in a dungeon-finder group, the wing whose `lfg` equals the group's dungeon ID
   (`GetLFGDungeonInfo`, or the ID the group was queued for). Only wings with `lfg` set.
2. **Subzone:** `GetSubZoneText()`, if it is in exactly one wing's `subzones`.
3. **Position** (tests 2 and 3 pass): the wing with a floor whose `cover` holds the player's cell (then floor as below).
   Just after zoning in, the wing whose `entrances` has a point within ~30 yd of the player.
4. **Otherwise:** wing 1, with wing buttons (`Wing 1` .. `Wing n`, or their names) when `#dun.wings > 1`. If the
   instance has no MapGen data at all, Blizzard's own map (section 6b, top).

Then the **floor** within the wing:

- **With a position and a height:** among the wing's floors whose `cover` holds the player's cell, the one whose
  `z_min`..`z_max` contains the player's height; if several do, the one with the most pieces (the main floor:
  everything with nothing walkable over it, at any height), unless the player is under something, which the addon
  can't tell; if none does, the nearest range. Floors' ranges can overlap (a courtyard and the wall walk above part
  of it), so keep the floor buttons available.
- **With a position but no height:** the wing's floor whose `cover` holds the cell; if several, the main floor.
- **Without a position:** a floor dropdown or buttons for the wing's floors (lowest first, labelled 1..n within the
  wing, or by `name`). Start on the floor of the wing's first `entrances` point when it has one, else the floor
  with the most pieces, and remember the last wing and floor per dungeon for the session.
- Crossing a wing `links` point (a position within ~10 yd of it) means the player may now be in wing `to`, on
  `to_floor`: re-check with the order above.

### Known limits

- Floors come from the trace of where players walk (2026-12-05): everything with no walkable surface over it is one
  main floor, at any height, so it can span a wide range of heights; only ground under a bridge, cliff path or upper
  storey is a floor of its own. Since 2026-12-08 a traced floor under 2,000 yd² is merged into a neighbouring one,
  so expect fewer, larger floors. The map maker can instead set floors as height ranges, or flatten an instance into
  one floor (where surfaces overlap, the top one shows; its `z_min`..`z_max` then spans the whole instance, so with a
  height just show that one floor). On 2026-12-08 Krol'dok Stronghold, Ruins of Lordaeron, Stratholme, The Drowned
  City, The Shaper's Terrace and Excavation Site: Wetlands were flattened this way.
- Open-air ones (Zul'Gurub, Ruins of Ahn'Qiraj) draw their open ground as floor, with the
  temples and ruins.
- Wings come from where the entrances are (the game's AreaTrigger table), or from areas the map maker drew by hand.
  Most new Forever instances list no entrance; since 2026-12-08 their exit portals (placed in the game files) mark
  where players start, and a part reached only by a portal or a lift is left out unless the map maker draws it in.
  Blackmaw Hold, Alcaz Prison, Hall of Thanes and Dalaran City place no portal yet.
- No boss markers in the shipped data (MapGen's boss positions come from a reference source that is never shipped).
  Room names (`labels`) and entrances (`dun.entrances`, `wings[w].entrances`) are in the data.

## 6c. Navigation: routes and directions

The map maker places a route network by hand on MapGen's control page: **nodes** (crossroads, towns, docks, flight
masters) joined by **links** of three kinds: `road`, `port` (a boat between two docks) and `flight` (a flight path
between two flight masters). The network spans both continents: ports and flight paths may join nodes on different
maps. Use it to find a route from the player to a destination and to draw it on the world map, like a satnav.

### The data

`local nav = MapGenData.navigation`:

| Field | Meaning |
|---|---|
| `nav.build` | Game build of the data it shipped with |
| `nav.nodes[id]` | One node per string id: `map` (map key, e.g. `"azeroth"`), `mapID` (Map table ID, as `UnitPosition`'s 4th value), `x`, `y` (world X north, world Y west, yards on that map: the same coordinates as `UnitPosition`), `name` (may be empty), `links` (indexes into `nav.links`) |
| `nav.links[i]` | `a`, `b` (node ids; links are **undirected**), `type` (`"road"`, `"port"` or `"flight"`), `length` (straight-line yards; only when both nodes are on the same map, nil otherwise) |

There is no fixed number of nodes; expect a few hundred to a few thousand. Nodes with a name are the ones worth
showing in a destination list; unnamed nodes are bends and junctions along a road.

### Positions on the world map

A node is a world point on its map, so place it like the player (section 3):

```lua
local function NodeAtlas(node)
  local map = MapGenData.maps[node.map]
  return (map.H - node.y) + map.atlas.east, (map.H - node.x) + map.atlas.south   -- atlasX, atlasY (yards)
end
```

Nodes on a map with no `atlas` (none today) are not on the world map; skip them.

### Finding a route

Build nothing: each node already lists its links. Give every link a cost, then run Dijkstra (or A* with the
straight-line distance on one map as the estimate) from the start node to the goal node.

Suggested costs, in seconds (tune them in game):

| Link | Cost |
|---|---|
| `road` | `length / 7` (running speed 7 yd/s; use the player's real speed with `GetUnitSpeed("player")` when mounted) |
| `flight` | `length / 30` on one map (flights cover roughly 30 yd/s), plus 10 s for take-off and landing; 120 s when `length` is nil |
| `port` | 120 s for the crossing plus 60 s average wait for the boat |

```lua
local function LinkCost(link)
  if link.type == "road" then return (link.length or 0) / 7 end
  if link.type == "flight" then return link.length and (link.length / 30 + 10) or 120 end
  return 180                                           -- port: crossing + waiting
end

-- Dijkstra over the network: returns the list of link indexes from start to goal, or nil
local function FindRoute(startID, goalID, allowed)   -- allowed(link) -> true to use it (e.g. skip unknown flights)
  local nav, dist, prev, done = MapGenData.navigation, { [startID] = 0 }, {}, {}
  while true do
    local cur, best = nil, math.huge
    for id, d in pairs(dist) do if not done[id] and d < best then cur, best = id, d end end
    if not cur then return nil end                     -- unreachable
    if cur == goalID then break end
    done[cur] = true
    for _, li in ipairs(nav.nodes[cur].links) do
      local link = nav.links[li]
      if not allowed or allowed(link) then
        local nxt = link.a == cur and link.b or link.a
        local d = best + LinkCost(link)
        if not done[nxt] and d < (dist[nxt] or math.huge) then dist[nxt], prev[nxt] = d, li end
      end
    end
  end
  local route, id = {}, goalID
  while id ~= startID do
    local li = prev[id]; table.insert(route, 1, li)
    local link = nav.links[li]; id = link.a == id and link.b or link.a
  end
  return route
end
```

This simple version scans every reached node each step; it is fast enough for a few thousand nodes when run once per
request. For more, or when re-routing often, use a binary heap. Run it outside combat or spread it over frames
(`C_Timer.After(0, ...)`) if it ever takes noticeable time.

### Start and goal

- **Start:** the nearest node to the player on the same map: `local x, y, _, mapID = UnitPosition("player")`
  (x north, y west, section 3), then the node with `node.mapID == mapID` and the smallest
  `(node.x - x)^2 + (node.y - y)^2`. Draw a dashed line from the player to that node: the network does not cover
  every step.
- **Goal:** a named node picked from a list or search box, or the nearest node to a point the player clicks on the
  world map (convert the click back to world coordinates with section 3's "Back to world coordinates").
- If `UnitPosition` returns nil (inside an instance), there is no start: hide the route.

### Flight paths the player can use

A `flight` link is only usable when the player has discovered the flight masters at both ends. The game tells you only
while the flight map is open at a flight master (**not yet tested in Forever**): on `TAXIMAP_OPENED`, for
`i = 1, NumTaxiNodes()`, `TaxiNodeName(i)` is the name and `TaxiNodeGetType(i)` is `"CURRENT"`, `"REACHABLE"` or
`"NONE"` (not discovered). Save the discovered names per character (SavedVariables). The map maker names flight-master
nodes after the game's taxi node names, so match `node.name` against them, and pass
`allowed = function(l) return l.type ~= "flight" or (known[nav.nodes[l.a].name] and known[nav.nodes[l.b].name]) end`
to `FindRoute`. Until a character has opened a flight map, treat flights as unknown (roads and ports only).

### Drawing the route

- Draw each link of the route as a line between its two nodes' atlas points, above the map tiles and below the player
  arrow: `local line = frame:CreateLine()`, `line:SetStartPoint("TOPLEFT", frame, sx1, -sy1)`,
  `line:SetEndPoint("TOPLEFT", frame, sx2, -sy2)`, `line:SetThickness(3)`, with screen points from section 4
  ("Player arrow"). Release the lines with the tiles when the view changes.
- Style by type, as the control page shows them: road solid orange `{0.85, 0.57, 0.25}`, port dashed blue
  `{0.23, 0.56, 0.86}`, flight dotted green `{0.27, 0.75, 0.48}`. A dashed or dotted look can be made from short line
  pieces, or a solid line in the type's colour is fine.
- A port or flight link between continents is a long straight line across the sea: draw it as such; it shows where
  the boat or flight goes.
- **Directions:** walk the route and merge consecutive links of the same type: "Follow the road to Goldshire",
  "Take the boat from Menethil Harbor to Theramore", "Fly from Ironforge to Southshore". Use the names of the nodes
  where the type changes or where a named node is passed; unnamed nodes are only bends.
- Re-route when the player gets far (e.g. 100 yd) from the route, at most every few seconds.

### Known limits

- The network is only as complete as the map maker has made it; areas without nodes have no route. Fall back to a
  straight line to the goal when `FindRoute` returns nil.
- Boats and zeppelins run on timetables MapGen doesn't know; the port cost is an average.
- Roads are drawn link by link as straight segments between nodes; bends need more nodes.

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
7. **Navigation:** stand on a named node (a crossroads, a dock), print `UnitPosition("player")`, and check it is within
   a few yards of that node's `x`, `y`. Open a flight map and check `TaxiNodeName` / `TaxiNodeGetType` (section 6c).

**If something is off:** a constant offset, mirrored movement or exactly half a pixel all point to a convention mistake
(swapped axes, a sign, or a half pixel). **Fix the formula; never add a correction offset.** Report what you found
(the printed values, where you stood, the expected and actual pixel) so MapGen's coordinate notes can be updated.

---

## 8. Updates

- **When the game patches:** MapGen re-renders what changed, re-converts only those tiles, and the next Ship copies only changed files.
- **`map.build`:** says which game build the data matches.
- **Stable between versions:** `MapGenData.maps[key]`, the layer names, the tile naming and the coordinate formula. New data (labels, flight points, zone rectangles) will be added as new fields.
- **The world layout can be tuned:** the continents' placement may change (`ATLAS` in MapGen's `src/package.py`). Always read the shifts from `map.atlas`; never hard-code them. Save positions such as user pins in world coordinates plus the map ID, not atlas coordinates, so they survive a layout change.
