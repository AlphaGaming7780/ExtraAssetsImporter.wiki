## Folder structure
Under the `Decals` root, each category (`Alphabet`, `Beach`, `Graffiti`, `Ground`, `Industry`, `Leaf`, `Misc`, `Numbers`, `Parking`, `Puddles`, `RoadAssets`, `RoadMarkings`, `Stains`, `Trash` and `WallDecor`) has subfolders for each decal asset. For example:
```
Decals/
 └── Ground/
      ├── Gravel/
      │    ├── _BaseColorMap.png
      │    ├── _NormalMap.png
      │    ├── _MaskMap.png
      │    ├── icon.png
      │    ├── Material.json
      │    └── Prefab.json
      └── Asphalt/
           ├── _BaseColorMap.png
           ├── _NormalMap.png
           ├── _MaskMap.png
           ├── Material.json
           └── Prefab.json
           (etc.)
```
- `_BaseColorMap.png` – Optional. The base color texture for the decal (diffuse/albedo).
- `_NormalMap.png` – Optional. Normal map texture for the decal. If provided, it will be imported and applied; otherwise the decal will have no normal - mapping.
- `_MaskMap.png` – Optional. Mask map texture (RGA channels encode Metallic, Coat and Glossiness, see [C:S2 Official wiki](https://cs2.paradoxwikis.com/Asset_Creation_Guide)). If provided, it will be imported and applied.
- `icon.png` – Optional. A custom icon for this decal in the UI. If absent, the importer will auto-generate a thumbnail icon from the base color texture (resized to 128×128 pixels).
- `Material.json` – Optional. 
- `Prefab.json` – Optional.

## Prefab.json
```json
{
    "Components": {}
}
```

## Material.json
```json
{
    "MaterialName": "DefaultDecal",
    "ShaderName": null,
    "Float": {
        "_Metallic": 1,
        "_Smoothness": 1,
        "colossal_DecalLayerMask": 0,
        "_DecalColorMask0": 15,
        "_DecalColorMask1": 15,
        "_DecalColorMask2": 11,
        "_DecalColorMask3": 8,
        "_DrawOrder": 0,
        "_AffectAlbedo": 1,
        "_AffectNormal": 1,
        "_AffectMetal": 1,
        "_AffectSmoothness": 1,
        "colossal_LodDistanceFactor": 1,
        "_DecalMeshBiasType": 0,
        "_DecalMeshDepthBias": 0,
        "_DecalMeshViewBias": 0,
        "_DecalStencilRef": 16,
        "_DecalStencilWriteMask": 16,
        "_MetallicAlphaSource": 0,
        "_MetallicOpacity": 1,
        "_NormalAlphaSource": 0,
        "_NormalOpacity": 1,
        "_TANGENTSPACE_OCTO": 0
    },
    "Vector": {
        "_BaseColor": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "unity_Lightmaps_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_Lightmaps_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "unity_Lightmaps_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_LightmapsInd_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_LightmapsInd_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "unity_LightmapsInd_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_ShadowMasks_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "unity_ShadowMasks_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "unity_ShadowMasks_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_BaseColorMap_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_BaseColorMap_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "_BaseColorMap_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_MaskMap_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_MaskMap_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "_MaskMap_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_NormalMap_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "_NormalMap_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "_NormalMap_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "DefaultPVTStack_atlasParams0": {
            "x": 0,
            "y": 0,
            "z": 0,
            "w": 0
        },
        "DefaultPVTStack_atlasParams1": {
            "x": 0,
            "y": 0,
            "z": 0,
            "w": 0
        },
        "colossal_MeshSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 0
        },
        "colossal_TextureArea": {
            "x": 0,
            "y": 0,
            "z": 1,
            "w": 1
        },
        "DefaultPVTStack_ST": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        },
        "DefaultPVTStack_TexelSize": {
            "x": 1,
            "y": 1,
            "z": 1,
            "w": 1
        },
        "DefaultPVTStack_HDR": {
            "x": 1,
            "y": 1,
            "z": 0,
            "w": 0
        }
    }
}
```