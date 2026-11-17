Texture sharing is a feature of the [new importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers). It lets several assets use the same texture, instead of a copy of it in each asset.  
This reduces both the **pack size** and its **database footprint**.

`path` and `CID` are two different ways to share a texture. Use one of them per file.

---

## How to use

Instead of a texture file (for example `_BaseColorMap.png`), put a **JSON file with the same name** and the `.json` extension (for example `_BaseColorMap.json`) in the asset folder.  
It works for `_BaseColorMap`, `_NormalMap` and `_MaskMap`. If both the `.png` and the `.json` are there, the `.png` is used.

Inside this JSON, use the template below, with `path` or `CID`. **Export default JSONs** in the settings writes this template too.

---

## JSON Template

```json
{
    "path": "ImporterFolder\\Category\\AssetName",
    "CID": "00000000000000000000000000000000"
}
```

---

## Usage

### 1. Using `path`
```json
{
    "path": "Decals\\Graffiti\\CRIME"
}
```

- `path` is relative to the root of **the same mod**: `<ImporterFolder>\<Category>\<AssetName>`.
- EAI reads the texture file with the same name in that folder. Here: `Decals\Graffiti\CRIME\_BaseColorMap.png`.
- The texture is imported only once, into the database folder of the asset it comes from (`CRIME` here). If that asset was already imported, its texture is reused; otherwise it is created.
- The texture is imported with the settings of the map you are replacing (color for `_BaseColorMap`, normal map for `_NormalMap`, linear for `_MaskMap`).
- Best when you want to share textures **inside a single pack**.

---

### 2. Using `CID`
```json
{
    "CID": "816357ca37d4b9f53a4aa36f2fc9c9b9"
}
```

- Looks for a texture asset with this ID in the game's **global asset database** (the game's textures, or textures from other loaded mods).
- If no texture has this ID, nothing is found and the asset has no texture for this map.
- Best when you want to use textures that exist **outside your pack**.

> [!NOTE]
> EAI does not support virtual textures (VT). Many of the game's own textures are streamed with VT; check in game that the texture you point to with a `CID` shows correctly.

---

### If both are set
EAI tries the `CID` first. If no texture is found with it, it then uses `path`.

---

## Visual Example

```
Asset A  ---- path --->  Texture (same pack)
Asset B  ---- CID ---->  Texture (global database)
```

---

## Comparison Table

| Feature            | `path` (same pack)                        | `CID` (global database)                |
|--------------------|-------------------------------------------|----------------------------------------|
| **Scope**          | Only within the same mod                  | Entire game database                   |
| **Auto-generate**  | ✅ Yes, imports the texture if needed      | ❌ No, must already exist in database   |
| **File location**  | `<ImporterFolder>\<Category>\<Asset>\<Texture>.png` | Direct DB lookup by ID       |
| **Best use case**  | Sharing textures inside one pack          | Using textures from the game or other mods |
| **Risk**           | Fails if the source PNG doesn't exist     | Fails if the texture is not in the database |
