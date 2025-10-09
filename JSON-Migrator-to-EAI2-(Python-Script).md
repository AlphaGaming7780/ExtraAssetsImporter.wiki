# 🧰 JSON Migrator to EAI2

This [Python script](https://github.com/AlphaGaming7780/ExtraAssetsImporter/blob/Extra4/Misc/JsonMigratorToEAI2.py) allows you to **migrate old importer folders** (used by the ExtraAssetsImporter for Cities: Skylines II) into the **new split format**, using template-based overrides.

It can:
- Convert legacy `surface.json`, `decal.json`, and `netlane.json` files to the new `Prefab.json` + `Material.json` structure.
- Automatically fix pink Normal Maps for surfaces.
- Optionally convert textures to 8-bit to reduce file size.
- Share identical textures across assets by replacing duplicates with a small JSON reference.

---
## 📝 Notes
- The script automatically looks for `_DefaultJson` templates locally or in the default Cities: Skylines II LocalLow path.
- If templates are missing, it will raise an error and skip conversion for that format.
- The texture sharing step creates small `.json` files containing only a `path` property pointing to the shared texture location, to reduce disk usage.


---

## ⚡ Quick Start

```bash
# Install dependencies
pip install pillow numpy imagequant
```
Place the script **next to your old importer folders** (e.g. `CustomSurfaces`, `CustomDecals`, `CustomNetLanes`) and run :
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

| Argument                                              | Required                                | Description                                                                                     |
| ----------------------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `--format {surfaces,decals,netlanes}`                 | ✅ if using `--input` or `--input-dir`   | Specifies which asset type to process.                                                          |
| `--input PATH`                                        | ⛔ mutually exclusive with `--input-dir` | Path to a single JSON file to migrate.                                                          |
| `--input-dir DIR`                                     | ⛔ mutually exclusive with `--input`     | Path to a folder containing old JSON files (processed recursively).                             |
| `--out-dir DIR`                                       | ❌                                       | Output base directory. Defaults to `Surfaces`, `Decals` or `NetLanesDecal` depending on format. |
| `--prefab-template PATH`                              | ❌                                       | Path to the Prefab.json template. Auto-detected if not provided.                                |
| `--material-template PATH`                            | ❌                                       | Path to the Material.json template. Auto-detected if not provided.                              |
| `--fail-fast`                                         | ❌                                       | Stop the script on the first error instead of continuing.                                       |
| `--force-8bit` / `--no-force-8bit`                    | ❌                                       | Enable or disable automatic conversion of textures to 8-bit. **Enabled by default.**            |
| `--force-8bit-types {BaseColorMap,MaskMap,NormalMap}` | ❌                                       | Specify which texture types to apply 8-bit conversion to. Defaults to all three.                |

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
python JsonMigratorToEAI2.py --force-8bit-types BaseColorMap NormalMap
```

---

## 📁 Expected Folder Structure
```
MyModFolder/ 
│ 
├─ JsonMigratorToEAI2.py 
├─ CustomSurfaces/ 
│ └─ Category/AssetName/surface.json + textures 
├─ CustomDecals/ 
│ └─ ... 
├─ CustomNetLanes/ 
│ └─ ...
```
After migration, the output will look like: ( NOTE : I removed the old folder, but the script doesn't remove them)
```
MyModFolder/ 
├─ Surfaces/ 
│ └─ Category/AssetName/Prefab.json + Material.json + textures 
├─ Decals/ 
│ └─ ... 
├─ NetLanesDecal/ 
│ └─ ...
```
---

## 🧠 License
MIT License — Feel free to modify and distribute this script.