# Normal-Mapped 47-Tile Biomes Pack (CC0 — Godot 4)

![4 Normal-Mapped Biomes Preview](preview_1280x720.png)

Four **100% free CC0**, seamless **32x32 Blob-47** autotile biomes for **Godot 4.x**, pre-wired with **CanvasTexture** (diffuse + OpenGL tangent-space 2D normal maps), all **47 `terrains_peering_bit/*` rules**, and optional `physics_layer_0` collision polygons.

## Included Biomes (CC0 1.0 Universal)

| Folder | Biome | Maps & Files |
| --- | --- | --- |
| `lush_grass/` | Emerald Meadow Grass | Diffuse, Normal, Height, AO, Base 32x32, `.tres`, `.tsx`, JSON |
| `mossy_cobble/` | Mossy Cobblestone | Diffuse, Normal, Height, AO, Base 32x32, `.tres`, `.tsx`, JSON |
| `obsidian_brick/` | Obsidian Castle Brick | Diffuse, Normal, Height, AO, Base 32x32, `.tres`, `.tsx`, JSON |
| `magma_crust/` | Volcanic Magma Crust | Diffuse, Normal, Height, AO, Base 32x32, `.tres`, `.tsx`, JSON |

## 10-Second Godot 4 Usage

1. Install via Godot's **AssetLib** (or copy `addons/tilesmith47_cc0_biomes/` into your project's `addons/` folder).
2. Add a **`TileMapLayer`** node to your scene (or `TileMap` in Godot 4.0-4.2).
3. Assign any biome's `.tres` file as the **TileSet**, e.g.:
   `res://addons/tilesmith47_cc0_biomes/mossy_cobble/mossy_cobble.tres`
4. Open the **Terrains** tab and paint — all 47 `peering_bits`, `CanvasTexture` 2D normals, and collision polygons are already configured!
5. Add a **`PointLight2D`** node over your map to see dynamic 2D bevel lighting react to your tiles in real time.

## More Free Biomes & Custom Tile Generator

All 4 biomes were synthesized offline in under 1 second with **TileSmith 47**:

- **Free Dual-Grid 16 Sci-Fi & Fantasy Biomes (CC0):** https://dontunsubai.itch.io/4-free-dual-grid-16-tile-sci-fi-fantasy-biomes-cc0
- **Full 20-Biome Normal-Mapped Mega Pack (CC0, 940 tiles):** https://dontunsubai.itch.io/20-normal-mapped-biomes-cc0
- **New Year Complete Bundle (TileSmith 47 Pro + all 20 biomes, $9.99):** https://itch.io/s/254586/new-year-godot-4-tilemap-complete-bundle
- **Free Browser Demo (drop your own PNG + live 2D torch):** https://tilesmith-47.netlify.app/

## License

All assets and TileSet files in this repository are dedicated to the public domain under **CC0 1.0 Universal**. Commercial and personal use allowed with no attribution required.
