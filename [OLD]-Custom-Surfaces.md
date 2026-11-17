# Custom Surfaces (Old Importer)
> [!TIP]
> For new surfaces, use the [new Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer). It is cached (faster to load), uses standard normal maps and supports asset packs, localization and components. To move a pack to it, see [Upgrade from the old importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Upgrade-from-the-old-importers). This old importer is kept so existing packs keep working.

> [!NOTE]
> EAI does **not** support virtual textures (VT). The textures of custom surfaces are regular textures, loaded in memory in full.

To add a custom surface to your game, first [locate the ModsData folder of EAI](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Locate-the-local-game-folder#how-to-locate-the-local-game-folder). In it, there is a `CustomSurfaces` folder (EAI creates it when the old surfaces importer is on). An [asset mod](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Asset-Mod) can also have a `CustomSurfaces` folder in its root.

In `CustomSurfaces`, create a folder for the **category** of your surface. Use one of the categories listed on the [Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer) page. It becomes a tab named `<Category> Surfaces` in the game's asset menu.

In the category folder, create a folder named after your surface. In this folder, you need at least `_BaseColorMap.png`. The other files are optional: `_MaskMap.png`, `_NormalMap.png`, `icon.png` and `surface.json` (highly recommended).
```
CustomSurfaces/
 └── Ground/
      └── Gravel/
           ├── _BaseColorMap.png     (required)
           ├── _NormalMap.png        (optional, see the warning below)
           ├── _MaskMap.png          (optional)
           ├── icon.png              (optional)
           └── surface.json          (optional)
```
- A category or surface folder whose name starts with a `.` is skipped.
- The surface gets the prefab name `<ModName> <Category> <SurfaceName> Surface`. Don't rename the folders once the surface is used in saves.
- Nothing is cached: the old surfaces importer builds every surface again at each launch.

You can find examples of `surface.json` [here](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/The-JSON) and [here](https://github.com/AlphaGaming7780/ExtraAssetsImporter/tree/main/ExempleJSON), or in any mod that adds custom surfaces. To see the game surfaces, go [here](https://github.com/AlphaGaming7780/ExtraLandscapingTools-BepInEx/tree/DEV/ExempleJSONSurface).

I recommend textures of 512×512 to 1024×1024.

> [!NOTE]  
> The mod automatically resizes the icon to 128×128, and if there is no `icon.png` in the folder, the mod creates one using the `_BaseColorMap.png`.

## surface.json
```json
{
    "UiPriority": 0,
    "m_Roundness": 0.5,
    "Float": {},
    "Vector": {},
    "prefabIdentifierInfos": []
}
```
- `UiPriority`: the order of the surface in its menu tab. It can also be put in `Float`.
- `m_Roundness`: roundness of the area's corners.
- `Float` / `Vector`: properties of the surface's material (`Shader Graphs/AreaDecalShader`). Keys the material doesn't have are ignored. See the defaults on [The JSON](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/The-JSON).
- `prefabIdentifierInfos`: old names this surface replaces (`m_Name`, `m_Type`), to keep old saves working.

**Draw order.** By default, `_DrawOrder` is set from the category name: `Ground` -100, `Grass` -99, `Sand` -98, `Concrete` and `Wood` -97, `Pavement` -96, `Tiles` -95, any other name -100. Set `_DrawOrder` in `Float` to change it.

**Compatibility Fix.** The **Compatibility Fix** setting of the old importers (see [Settings and Database](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database)) only applies to surfaces that have a `surface.json`.

## _BaseColorMap
The base color map is the texture of the surface. Its alpha is the surface's transparency. Here are some examples of _BaseColorMap:  
![_BaseColorMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools-BepInEx/assets/69048433/5f3381bb-e913-4d4b-aef8-a95e365efc3b)
![_BaseColorMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools-BepInEx/assets/69048433/87e3b156-12f6-4def-a9db-b9fa1d883137)

## _NormalMap
The normal map is the texture that adds shading to the surface, to create a 3D effect. Unity has a page on it [here](https://docs.unity3d.com/2018.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html).

> [!WARNING]
> **The old surfaces importer needs a "pink" normal map, not a standard blue one.**
>
> This importer loads `_NormalMap.png` as a plain color image: the raw pixels go into an sRGB texture, with **none of the processing the game applies to normal maps**. A standard (blue) normal map is therefore read wrong, and the shading comes out inverted or broken.
>
> To make a normal map for this importer, linearly invert the red channel of a standard normal map. The result looks pink. This is how all the existing packs made for this importer were authored.
>
> This is a known, historical bug, and it is **kept on purpose**: fixing it would break the shading of every surface already published for this importer. Don't expect it to change.
>
> The [new Surfaces Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Surfaces-Importer) imports normal maps properly and expects **standard blue** normal maps. Don't use pink normal maps there.

Here are some examples of _NormalMap made for this importer:  
![_NormalMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools-BepInEx/assets/69048433/1afc4be5-6f32-4025-86b7-f4c48100315a)
![_NormalMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools-BepInEx/assets/69048433/0ca57df1-007b-429f-8eea-3b2deb7b2566)

## _MaskMap
The mask map packs several grayscale maps in its channels. Surfaces use their **own layout**, different from decals and buildings (from the [C:S2 wiki: Asset Pipeline: Surfaces](https://cs2.paradoxwikis.com/Asset_Pipeline:_Surfaces)):

| Channel | Map | What it does |
|---|---|---|
| R | Metallic | White is fully metallic, black is not metallic. Natural ground keeps it black; only metal or very wet surfaces go toward white. |
| G | Metallic mask | Where the surface's own metallic (R) and glossiness (A) are used. White uses them fully; black lets the terrain under the surface show through instead. Usually white. |
| B | Normal mask | Where the surface's normal map is used. White uses it fully; black keeps the terrain's own normals. Usually white. |
| A | Glossiness | White is very glossy, black is matte. Dry ground (grass, dirt) is near black; concrete or pavement is mid grey. |

Like the normal map, this old importer loads the mask map as a plain sRGB image (the new importer loads it as linear data), so the values the game reads are not exactly the ones you painted. Existing packs were tuned for this; keep it in mind when you reuse a mask map between the two importers.

Here are some examples of _MaskMap:  
![_MaskMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools-BepInEx/assets/69048433/6584809a-4981-4720-8a35-c5e01afc9779)
![_MaskMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools-BepInEx/assets/69048433/8a9812b7-1b45-42ec-a4fb-128caf805cf8)
