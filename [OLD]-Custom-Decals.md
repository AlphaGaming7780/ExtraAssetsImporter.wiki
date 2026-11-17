# Custom Decals (Old Importer)
> [!TIP]
> For new decals, use the [new Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Decals-Importer). It supports asset packs, localization and components. To move a pack to it, see [Upgrade from the old importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Upgrade-from-the-old-importers). This old importer is kept so existing packs keep working.

> [!NOTE]
> EAI does **not** support virtual textures (VT). The textures of custom decals are regular textures, loaded in memory in full.

To add a custom decal to your game, first [locate the ModsData folder of EAI](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Locate-the-local-game-folder#how-to-locate-the-local-game-folder). In it, there is a `CustomDecals` folder (EAI creates it when the old decals importer is on). An [asset mod](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Asset-Mod) can also have a `CustomDecals` folder in its root.

In `CustomDecals`, create a folder for the **category** of your decal. Use one of the categories listed on the [Decals Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Decals-Importer) page. It becomes a tab named `<Category> Decals` in the game's asset menu.

In the category folder, create a folder named after your decal. In this folder, you need at least `_BaseColorMap.png`. The other files are optional: `_MaskMap.png`, `_NormalMap.png`, `icon.png` and `decal.json` (highly recommended).
```
CustomDecals/
 └── Graffiti/
      └── Crime/
           ├── _BaseColorMap.png     (required)
           ├── _NormalMap.png        (optional)
           ├── _MaskMap.png          (optional)
           ├── icon.png              (optional)
           └── decal.json            (optional)
```
- A category or decal folder whose name starts with a `.` is skipped.
- The decal gets the prefab name `<ModName> <Category> <DecalName> Decal`. Don't rename the folders once the decal is used in saves.
- The textures, mesh and render prefab are cached in [EAI's database](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database), and built again only when a file of the decal changes.

You can find an example of `decal.json` [here](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/The-JSON) or in any mod that adds custom decals.

I recommend textures of 512×512 to 1024×1024.

> [!NOTE]  
> The mod automatically resizes the icon to 128×128, and if there is no `icon.png` in the folder, the mod creates one using the `_BaseColorMap.png`.

## decal.json
```json
{
    "UiPriority": 0,
    "Float": {},
    "Vector": {},
    "prefabIdentifierInfos": []
}
```
- `UiPriority`: the order of the decal in its menu tab. It can also be put in `Float`.
- `Float` / `Vector`: properties of the decal's material (`DefaultDecal`). See the defaults on [The JSON](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/The-JSON). Some keys also set up the decal: `colossal_MeshSize` (size of the decal box, default `1, 1, 1`), `colossal_TextureArea` (part of the texture used, default `0, 0, 1, 1`), `colossal_DecalLayerMask` (layers the decal is drawn on, default `1`) and `_DrawOrder` (draw order, default `0`).
- `prefabIdentifierInfos`: old names this decal replaces (`m_Name`, `m_Type`), to keep old saves working.

**Compatibility Fix.** The **Compatibility Fix** setting of the old importers (LocalAsset, ELT3, PreEditor; see [Settings and Database](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database)) only applies to decals that have a `decal.json`.

## _BaseColorMap
The base color map is the texture of the decal; its alpha is the decal's transparency. Here is an example of _BaseColorMap:  
![_BaseColorMap](https://github.com/AlphaGaming7780/ExtraAssetsImporter/assets/69048433/348c4f77-4169-4bb7-be73-89a66737a41d)

## _NormalMap
The normal map is the texture that adds shading to the decal, to create a 3D effect. Unity has a page on it [here](https://docs.unity3d.com/2018.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html).

The old decals importer imports `_NormalMap.png` with the game's texture importer, **as a normal map** (the same way the new importers do). Use a **standard (blue) normal map**.

> [!NOTE]
> Older versions of this page said to invert the red channel and use a "pink" normal map, like for [Custom Surfaces](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BOLD%5D-Custom-Surfaces). That trick is only needed for custom **surfaces**. If a decal's shading looks inverted, check that its normal map is a standard one.

## _MaskMap
The mask map packs several grayscale maps in its channels. For decals and net lane decals, the game uses this layout (from the [C:S2 wiki: Asset Pipeline: Decals](https://cs2.paradoxwikis.com/Asset_Pipeline:_Decals)):

| Channel | Map | What it does |
|---|---|---|
| R | Metallic | White is fully metallic, black is not metallic. Most decals keep it black. |
| G | Coat | Clear coat layer. Most decals keep it black. |
| B | Unused | Keep it black. |
| A | Glossiness | White is very glossy, black is matte (the inverse of roughness). |

Here is an example of _MaskMap:  
![_MaskMap](https://github.com/AlphaGaming7780/ExtraAssetsImporter/assets/69048433/8acb236a-9d6d-4401-a1be-c44146281100)
