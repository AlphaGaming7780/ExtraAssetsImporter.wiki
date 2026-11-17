# 🧰 JSON Migrator to EAI2

This [Python script](https://github.com/AlphaGaming7780/ExtraAssetsImporter/blob/Extra4/Misc/JsonMigratorToEAI2.py) allows you to **migrate old importer folders** (used by the ExtraAssetsImporter for Cities: Skylines II) into the **new format** of the current EAI. See also [Upgrade from the old importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Upgrade-from-the-old-importers).

It can:
- Convert the old `surface.json`, `decal.json` and `netLane.json` files:
  - **Decals:** `Prefab.json` (`UIObject` priority, `ObsoleteIdentifiers`) + `Material.json` (`Float` / `Vector`).
  - **Net lanes:** same as decals, plus the old `<ModName> <Category> <Name> NetLane` name in `ObsoleteIdentifiers` (so existing saves keep the asset), `m_PathfindPrefab` and `UtilityLane`. `curveProperties` goes to the `CurveProperties` component of `RenderPrefab.json`. The old net lanes read their material from `decal.json`: it goes to `Material.json`.
  - **Surfaces:** `Prefab.json` only. `m_Roundness` and the `Float` / `Vector` values (`_DrawOrder`, `colossal_UVScale`, `_BaseColor`…) go to the `RenderedArea` component. Surfaces don't use `Material.json` any more.
- Automatically fix pink Normal Maps for surfaces.
- Optionally convert the surfaces' mask maps from sRGB to linear (`--surface-maskmap-linear`).
- Optionally convert textures to 8-bit to reduce file size (**Enabled by default**).
- Share identical textures across assets by replacing duplicates with a small JSON reference.

---
## 📝 Notes
- **Templates are required.** Click **Export default JSONs** in EAI's settings (with the latest EAI) before running the script. The script reads the default value of every component and material property from these templates, and leaves out the values equal to them, so the JSON files only hold what you changed. It looks for them in `_DefaultJson` next to the script, then in the game's `ModsData/ExtraAssetsImporter/_DefaultJson`.
  - **Surfaces:** `Surfaces/Prefab.json`.
  - **Decals:** `Decals/Prefab.json` and `Decals/Material.json`.
  - **Net lanes:** `NetLanesDecal/Prefab.json`, `NetLanesDecal/Material.json` and `NetLanesDecal/RenderPrefab.json`.
  - If a template is missing or outdated, the script doesn't migrate that asset type and tells you to export the templates again.
- **Errors.** If an asset or an asset type can't be migrated, the script lists the errors at the end and tells you not to remove the old folders yet. Fix the errors and run it again.
- **Mod name.** The old net lane names start with the mod name. The script finds it like EAI: the first `.dll` next to the old folders (part before the first `_`), else the name of that folder. Use `--mod-name` if it is wrong.
- The texture sharing step creates small `.json` files containing only a `path` property pointing to the shared texture location (for example `Decals\Graffiti\Tag`), to reduce disk usage.
- Category or asset folders whose name starts with a `.` get no JSON files, like in EAI.
- If `imagequant` isn't installed, the 8-bit conversion uses Pillow instead (with a warning).
- The script prints the values it couldn't move. Check them after the migration.


---

## ⚡ Quick Start

```bash
# Install dependencies
pip install pillow numpy imagequant
```
In the game, click **Export default JSONs** in EAI's settings (required, see Notes). Then place the script **next to your old importer folders** (e.g. `CustomSurfaces`, `CustomDecals`, `CustomNetLanes`) and run :
```bash
python JsonMigratorToEAI2.py
```
---

## 📦 Installation

Make sure you have **Python 3.8+** installed, then run:

```bash
# Install required libraries
pip install pillow numpy imagequant
```

## 🧼 Uninstallation
Remove the script from your hard drive and then run:
```bash
pip uninstall pillow numpy imagequant -y
```

---

## 🚀 Basic Usage

Place the script **next to your old importer folders** (e.g. `CustomSurfaces`, `CustomDecals`, `CustomNetLanes`) and run:

```bash
python JsonMigratorToEAI2.py
```

---

## 📝 Command-line Arguments

| Argument                               | Required                                    | Description                             |
| -------------------------------------- | ------------------------------------------- | --------------------------------------- |
| `--format {surfaces,decals,netlanes}`  | ✅ if using `--input-dir` or `--output-dir` | Specifies which asset type to process.  |
| `--input-dir DIR`                      | ❌ | Path to old importer folder (processed recursively). |
| `--output-dir DIR`                     | ❌ | Output base directory. Defaults to `Surfaces`, `Decals` or `NetLanesDecal` depending on format. |
| `--fail-fast`                          | ❌ | Stop the script on the first error instead of continuing. |
| `--force-8bit` / `--no-force-8bit`     | ❌ | Enable or disable automatic conversion of textures to 8-bit. **Enabled by default.** |
| `--force-8bit-types {_BaseColorMap,_MaskMap,_NormalMap}`| ❌ | Specify which texture types to apply 8-bit conversion to. Defaults to all three. |
| `--force-8bit-method {PIL,libimagequant}` | ❌ | Quantization library for the 8-bit conversion. Defaults to `libimagequant`. |
| `--mod-name NAME`                      | ❌ | Mod name used in the old net lane names. Defaults to the name EAI uses (see Notes). |
| `--surface-maskmap-linear`             | ❌ | Convert the RGB channels of the surfaces' `_MaskMap` from sRGB to linear. The old surfaces importer loaded the mask map as sRGB, the new one as linear: this keeps the old look. |

---

## 🧪 Examples

### 1. Convert everything automatically
```bash
python JsonMigratorToEAI2.py
```

### 2. Convert only surfaces
```bash
python JsonMigratorToEAI2.py --format surfaces
```
### 2.1. Convert only surfaces from a specific folder
```bash
python JsonMigratorToEAI2.py --format surfaces --input-dir "C:\path\to\CustomSurfaces"
```

### 3. Convert only decals
```bash
python JsonMigratorToEAI2.py --format decals
```

### 4. Disable 8-bit conversion
```bash
python JsonMigratorToEAI2.py --no-force-8bit
```

### 5. Force 8-bit conversion only on BaseColorMap and NormalMap
```bash
python JsonMigratorToEAI2.py --force-8bit-types _BaseColorMap _NormalMap
```

### 6. Keep the look of the old surfaces' mask maps
```bash
python JsonMigratorToEAI2.py --surface-maskmap-linear
```

---

## 📁 Expected Folder Structure
```
MyModFolder/ 
├─ JsonMigratorToEAI2.py 
├─ CustomSurfaces/ 
│ └─ Category/AssetName/surface.json + textures 
├─ CustomDecals/ 
│ └─ ... 
├─ CustomNetLanes/ 
│ └─ ...
```
After migration, the output will look like this. The script doesn't remove the old folders: **remove them yourself** once you checked the result, so the old and new assets are not loaded together.
```
MyModFolder/ 
├─ Surfaces/ 
│ └─ Category/AssetName/Prefab.json + textures 
├─ Decals/ 
│ └─ Category/AssetName/Prefab.json + Material.json + textures 
├─ NetLanesDecal/ 
│ └─ Category/AssetName/Prefab.json + Material.json + RenderPrefab.json + textures 
```
---

## 🧠 License
MIT License — Feel free to modify and distribute this script.