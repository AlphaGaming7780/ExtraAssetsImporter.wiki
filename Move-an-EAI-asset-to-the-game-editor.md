# Move an EAI asset to the game editor
This page explains how to replace an asset made with EAI by the same asset made with the game's editor, without breaking existing saves.

To make the asset itself in the editor (import, decal or surface setup, packaging and upload), follow the game's wiki:
- [Modding](https://cs2.paradoxwikis.com/Modding) (all the guides)
- [Assets: Setting Up Decals](https://cs2.paradoxwikis.com/Assets:_Setting_Up_Decals)
- [Assets: Common Asset Principles](https://cs2.paradoxwikis.com/Assets:_Common_Asset_Principles)
- [Assets: Package, Share and Upload](https://cs2.paradoxwikis.com/Assets:_Package,_Share_and_Upload), with the [Obsolete Identifiers](https://cs2.paradoxwikis.com/Assets:_Package,_Share_and_Upload#Obsolete_Identifiers) section

The only EAI-specific step is the **Obsolete Identifiers** component. It tells the game that your new asset replaces the EAI one, so the saves that use the EAI asset load the new one instead.

## 1. Find the EAI asset's ID
Saves find an asset by its **prefab ID**: a type, a name and a hash. All three must match exactly. This works the same for the [new importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers) and the old ones (`CustomDecals`, `CustomSurfaces`, `CustomNetLanes`).

| | Decals | Surfaces | Net lanes |
|---|---|---|---|
| **Type** | `StaticObjectPrefab` | `SurfacePrefab` | `NetLaneGeometryPrefab` |
| **Name** (new importers) | `<ModName> <Category> <Name> Decal` | `<ModName> <Category> <Name> Surface` | `<ModName> <Category> <Name> NetLaneDecal` |
| **Name** (old importers) | `<ModName> <Category> <Name> Decal` | `<ModName> <Category> <Name> Surface` | `<ModName> <Category> <Name> NetLane` |

The **hash** is computed from the name only, so it is the same on every PC and with both importers, but you can't compute it by hand. To get it:
1. Load the game once with your mod, with the EAI asset in it.
2. Open `ModsData/ExtraAssetsImporter/AssetsDatabase.json` in the [local game folder](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Locate-the-local-game-folder).
3. Search for your asset's name. Its `PrefabID` holds the three values, as `Type:Name (Hash)`:
    ```json
    "PrefabID": "StaticObjectPrefab:MyMod Graffiti Tag Decal (80d142360d0e77b1b6eaef4f5e735d43)"
    ```
    Here, the type is `StaticObjectPrefab`, the name `MyMod Graffiti Tag Decal` and the hash `80d142360d0e77b1b6eaef4f5e735d43`.

`AssetsDatabase.json` only lists the assets that the last game session loaded, under the name they had then. An older name (for example the `NetLane` name of a net lane you moved to the new importers) is only listed while an asset with this name is loaded: load the old version of the asset once to get it.

## 2. Add the Obsolete Identifiers in the editor
On the new asset, add the **Obsolete Identifiers** component. For **each name** the asset had, add two entries:

| Entry | Name | Type | Hash |
|---|---|---|---|
| Saves made with EAI | the name | the type | the hash from `AssetsDatabase.json` |
| Saves made before the editor update | the same name | the same type | *(empty)* |

Older saves store the asset without a hash, which is why the second entry has none.

The names the asset had:
- its current EAI name (see the table above);
- for a net lane moved from the old importer to the new one, its old `<ModName> <Category> <Name> NetLane` name (it is also in the `Game.Prefabs.ObsoleteIdentifiers` component of its `Prefab.json`, see [Upgrade from the old importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Upgrade-from-the-old-importers#4-keep-saves-working));
- any other name in the `Game.Prefabs.ObsoleteIdentifiers` component of its `Prefab.json`;
- the `ExtraAssetsImporter <Category> <Name> <Suffix>` name, if the asset was a local asset in the ModsData folder before you put it in a mod (see the **LocalAsset** [Compatibility Fix](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Settings-and-Database)).

## 3. Remove the EAI asset
Remove the asset's folder from your mod (`Decals/`, `Surfaces/`, `NetLanesDecal/`, or `CustomDecals/`, `CustomSurfaces/`, `CustomNetLanes/`) before you publish the new version. If both are loaded, they share the old ID: the game logs a "Duplicate prefab ID" warning and keeps the asset loaded first, which may be the EAI one.

> [!TIP]
> Keep the same **type** of asset in the editor (a decal stays a decal, a surface stays a surface), so the saves can use the new asset in the same places.
