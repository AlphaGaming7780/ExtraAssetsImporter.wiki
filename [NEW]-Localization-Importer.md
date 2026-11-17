# Localization Importer (New)
The Localization Importer adds your own translated text to the game: the names and descriptions of your assets, of your asset pack, or any other localization key.

It is a **pre-importer**: it runs before the asset importers, so your text is ready when the assets are built.

## Folder structure
Create a `Localization` folder in the root of your mod (or in the local `ModsData/ExtraAssetsImporter` folder), with one JSON file per language:
```
<YourMod>/
 └── Localization/
      ├── en-US.json
      ├── fr-FR.json
      └── de-DE.json
```
- Each file is named after a locale ID the game supports (`en-US`, `fr-FR`, `de-DE`, `es-ES`, `it-IT`, `ja-JP`, `ko-KR`, `pl-PL`, `pt-BR`, `ru-RU`, `zh-HANS`, `zh-HANT`…). **Export default JSONs** writes one template file for each locale the game supports, so you can check the exact names there.
- Files for a locale the game doesn't know are ignored.
- Always provide `en-US.json`: it is the game's fallback language, used when a player's language has no file. EAI writes a warning in the log when it is missing.

## File format
Each file is a flat list of `"key": "text"` pairs:
```json
{
    "Assets.NAME[MyMod Ground Gravel Surface]": "Gravel",
    "Assets.DESCRIPTION[MyMod Ground Gravel Surface]": "Loose gravel for paths and parking lots.",
    "Assets.NAME[MyMod AssetPack]": "My Mod",
    "Assets.DESCRIPTION[MyMod AssetPack]": "Surfaces and decals made by me."
}
```

## Asset names and descriptions
The keys for an asset use its prefab name (see [New Importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers)):
- `Assets.NAME[<ModName> <Category> <AssetName> <Suffix>]`
- `Assets.DESCRIPTION[<ModName> <Category> <AssetName> <Suffix>]`

The suffix is `Decal`, `NetLaneDecal` or `Surface`.

By default, EAI names each asset after its folder and uses the same text as description. A key you set in your `en-US.json` replaces that default. Keys you only set in other languages are used for those languages, and the default stays for the others.
