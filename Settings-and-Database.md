# Settings and Database
The settings of EAI are in the game's **Options → Extra Assets Importer**. They have two tabs: **Main** and **DataBase**.

## Main tab

### New importers
| Setting | Default | What it does |
|---|---|---|
| **Use new EAI importers** | On | Turns on the [new importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers). |
| **Compatibility Fix** | None | Adds old names to the new assets so old saves find them (see below). |
| **Save prefabs (BETA)** | Off | Also saves the finished prefab of each asset in the database, so the next launch loads it from there instead of building it again. The render prefab (mesh) is always saved, with or without this setting. Only available when the new importers are on and the database is in a folder named `.Database`. |
| **Simultaneous texture imports** | Auto | How many textures are imported at the same time, by the new and old importers. **Auto** uses your number of CPU cores minus 1 (4 cores or less) or minus 2 (more than 4 cores), and at most 4 if your PC has less than 12 GB of RAM. Lower it if the game runs out of memory while loading. |
| **Export default JSONs** | – | Writes the templates of every importer and of [Texture Sharing](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Texture-Sharing) into `ModsData/ExtraAssetsImporter/_DefaultJson`. |
| **Reload database (BETA)** | – | Runs the new importers again without restarting the game, to see your changes. Greyed out while an import is running, or when the database is not in a folder named `.Database`. The old importers are not reloaded. |

**Compatibility Fix (new importers)**
- **None**: nothing is added.
- **LocalAsset**: each new asset also answers to `ExtraAssetsImporter <Category> <AssetName> <Suffix>`, the name it had when it was a local asset in the ModsData folder. Use it after moving local assets into a mod.
- **PreEditor**: each asset also answers to its own full prefab name, for saves made before the editor update.

The option goes back to **None** by itself once an import has applied it.

### Old importers
| Setting | Default | What it does |
|---|---|---|
| **Use old EAI importers** | On | Turns on the old importers ([Custom Surfaces](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Surfaces), [Custom Decals](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Decals), [Custom NetLanes](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-NetLanes)). |
| **Custom Surfaces** / **Custom Decals** / **Custom NetLanes** | On | Turns each old importer on or off. Takes effect after a restart. |
| **Compatibility Fix** (Missing Prefab Fixer) | None | Adds old names to the assets of the old importers (see below). |

**Compatibility Fix (old importers)**
- **None**: nothing is added.
- **ELT2** (surfaces only): name used by Extra Landscaping Tools 2 (the surface folder name).
- **ELT3**: name used by Extra Landscaping Tools 3 (`ExtraLandscapingTools_mods_<Category>_<AssetName>`).
- **PreEditor**: the asset's own full name, for saves made before the editor update.
- **LocalAsset**: `ExtraAssetsImporter <Category> <AssetName> <Suffix>`, the name of a local asset in the ModsData folder.

For the old importers, the compatibility names are only added to assets that have a `surface.json`, `decal.json` or `netLane.json`.

## DataBase tab
| Setting | Default | What it does |
|---|---|---|
| **Database location** | `ModsData/ExtraAssetsImporter/.Database` | Where EAI keeps its database. Pick a folder: when you quit the game, EAI moves the database to a `.Database` folder inside it. |
| **Delete not loaded assets.** | On | When you quit the game, deletes the cache of assets whose source is gone. |
| **Delete database on close** | – | Deletes the whole database when you quit the game. Everything is built again on the next launch. EAI only deletes a folder named `.Database`. |

## The database
The new importers (and parts of the old importers) build their assets once and keep the result in EAI's database:
- **Index:** `ModsData/ExtraAssetsImporter/AssetsDatabase.json` lists every asset EAI built, with the hash of its source folder.
- **Data:** the `.Database` folder (by default in `ModsData/ExtraAssetsImporter`) holds the built textures, surfaces, meshes and render prefabs, and the prefabs when **Save prefabs** is on. An old `Database` folder (without the dot) is moved to `.Database` automatically.

### When is an asset built again?
At each launch, EAI computes a hash of each asset folder from the **names, sizes and last write times** of its files. If the hash is the same as in the index, the asset is loaded from the cache. If you change, add or remove a file, the asset is built again.

### Cleanup
When you quit the game, with **Delete not loaded assets.** on, EAI removes the cache of an asset when:
- its mod folder doesn't exist anymore, or
- its importer folder was scanned and the asset wasn't in it.

The cache of assets from a mod that is only **disabled** is kept, so turning the mod back on is fast.

### Problems with the cache
If an asset looks wrong or out of date, use **Delete database on close**, then restart the game: EAI builds everything again.

### What the old importers cache
- **Custom Decals** and **Custom NetLanes**: the textures, mesh and render prefab are cached in the database. The prefab itself is built at each launch.
- **Custom Surfaces**: nothing is cached; the surfaces are built at each launch.
