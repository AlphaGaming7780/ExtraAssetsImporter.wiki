# Asset Pack Importer (New)
The Asset Pack Importer groups all the assets of your mod in an **asset pack**, so players can find them together in the game's asset menu.

It is a **pre-importer**: it runs before the asset importers, so each asset can be added to the pack when it is built.

## Files
Put an `AssetPack.json` file in the root of your mod:
```
<YourMod>/
 ├── AssetPack.json
 ├── <ModName>.svg        (optional, pack icon)
 ├── Decals/
 └── Surfaces/
```

## AssetPack.json
```json
{
    "PackName": "Asset Pack Name"
}
```
- `PackName`: the name of the pack shown in the game. It is used as both the name and the description of the pack.
  - To translate them, or to give a different description, use the [Localization Importer](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Localization-Importer) with the keys `Assets.NAME[<ModName> AssetPack]` and `Assets.DESCRIPTION[<ModName> AssetPack]`.

## Details
- The pack's prefab name is `<ModName> AssetPack` (see [New Importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers) for how the mod name is found).
- **Icon:** put a `<ModName>.svg` file next to `AssetPack.json`. Without it, the pack gets the game's default icon.
- Every asset that the new importers load from the same mod (decals, net lane decals, surfaces) is added to the pack.
- Assets made by the old importers are not added to a pack.
- The local `ModsData/ExtraAssetsImporter` folder can have its own `AssetPack.json` too. Its prefab name is `ExtraAssetsImporter AssetPack`, and EAI already translates its name as "EAI Local Assets Pack".
