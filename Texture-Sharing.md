Texture sharing is a feature of the importer that allows multiple assets to reference the same texture, instead of duplicating it for each asset.  
This reduces both the **pack size** and its **database footprint**.

⚠️ `path` and `CID` are two different ways to do texture sharing, but **they cannot be used at the same time**.

---

## How to use

To enable texture sharing, instead of providing a texture file (e.g. `_BaseColorMap.png`), you must **replace it with a JSON file** named the same but with the `.json` extension (e.g. `_BaseColorMap.json`).  

Inside this JSON, you insert the template below depending on whether you want to use `path` or `CID`.

---

## JSON Template

```json
{
    "path": "ImporterID\\Category\\AssetName",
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

- Works **only within the same pack/mod**.  
- If the texture is not yet generated, it will be created automatically.  
- The mod will then look for the texture in the following location:  
  ```
  Decals\Graffiti\CRIME\_BaseColorMap.png
  ```
- Best when you want to share textures **inside a single pack**.  

---

### 2. Using `CID`
```json
{
    "CID": "816357ca37d4b9f53a4aa36f2fc9c9b9"
}
```

- Searches the **global database** (all game assets).  
- If the texture is not present in the database, nothing is found.  
- Best when you want to reference textures that exist **outside your pack**.  

---

## Visual Example

```
Asset A  ---- path --->  Texture (same pack)
Asset B  ---- CID ---->  Texture (database-wide)
```

- With `path`, the texture must exist in the same pack (or it will be generated).  
- With `CID`, the texture must already exist in the database.  

---

## Comparison Table

| Feature            | `path` (same pack)                        | `CID` (database-wide)                  |
|--------------------|-------------------------------------------|----------------------------------------|
| **Scope**          | Only within the same pack/mod             | Entire game database                   |
| **Auto-generate**  | ✅ Yes, generates texture if missing       | ❌ No, must already exist in database   |
| **File location**  | Looks for `Category\Asset\_Texture.png`   | Direct DB lookup by ID                 |
| **Best use case**  | Sharing textures inside one pack          | Referencing global textures            |
| **Risk**           | None (texture always created if missing)  | Fails if texture is not in database    |