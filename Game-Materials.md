
# Materials Lists
Here you can find all the material in the game, this list as been update for 1.2.0f1 game version

```
Default
DefaultCutout
Windows
VegRoot
VegLeaves
VegImpostor
CharacterBody
CharacterDeformable
CharacterEye
CharacterHead
CharacterMouth
DefaultGlassDoubleSided
Grass
DefaultDoubleSided
DefaultCutoutDoubleSided
DefaultGlass
Curved
NetCompositionMeshLit
DefaultDecal
CurvedDecalDeterioration
CurvedDecal
CurvedOverlay
DefaultPipeline
CurvedPipeline
Base
HairApproximateDyed
CharacterGeneric
CharacterGenericTransparent
WaterGeneric
WaterStream
CurvedTransparent
CurvedCutout
CurvedDecalColorOnly
```

You can get this list using this
``` C#
foreach (MaterialLibrary.MaterialDescription material in AssetDatabase.global.resources.materialLibrary.m_Materials)
{
	Log.Info(material.m_Material.name); // print the name somewhere.
}
```

# Materials Description

You can get the following data by using this : 
``` C#
foreach (MaterialLibrary.MaterialDescription material in AssetDatabase.global.resources.materialLibrary.m_Materials)
{
	Logger.Info(material.m_Material.name);

	Logger.Info($"{material.m_Material.name} | Shader name : {material.m_Material.shader.name}");

	foreach (string s in material.m_Material.GetPropertyNames(UnityEngine.MaterialPropertyType.Int)) { Logger.Info($"{material.m_Material.name} | Int : {s}"); }
	foreach (string s in material.m_Material.GetPropertyNames(UnityEngine.MaterialPropertyType.Float)) { Logger.Info($"{material.m_Material.name} | Float : {s}"); }
	foreach (string s in material.m_Material.GetPropertyNames(UnityEngine.MaterialPropertyType.Vector)) { Logger.Info($"{material.m_Material.name} | Vector : {s}"); }
	foreach (string s in material.m_Material.GetPropertyNames(UnityEngine.MaterialPropertyType.Texture)) { Logger.Info($"{material.m_Material.name} | Texture : {s}"); }
	foreach (string s in material.m_Material.GetPropertyNames(UnityEngine.MaterialPropertyType.Matrix)) { Logger.Info($"{material.m_Material.name} | Matrix : {s}"); }
	foreach (string s in material.m_Material.GetPropertyNames(UnityEngine.MaterialPropertyType.ConstantBuffer)) { Logger.Info($"{material.m_Material.name} | ConstantBuffer : {s}"); }
	foreach (string s in material.m_Material.GetPropertyNames(UnityEngine.MaterialPropertyType.ComputeBuffer)) { Logger.Info($"{material.m_Material.name} | ComputeBuffer : {s}"); }

}
```

## DefaultDecal
Shader name : `BH/Decals/DefaultDecalShader`
```
Float : _Metallic
Float : _Smoothness
Float : colossal_DecalLayerMask
Float : _DecalColorMask0
Float : _DecalColorMask1
Float : _DecalColorMask2
Float : _DecalColorMask3
Float : _DrawOrder
Float : _AffectAlbedo
Float : _AffectNormal
Float : _AffectMetal
Float : _AffectSmoothness
Float : colossal_LodDistanceFactor
Float : _DecalMeshBiasType
Float : _DecalMeshDepthBias
Float : _DecalMeshViewBias
Float : _DecalStencilRef
Float : _DecalStencilWriteMask
Float : _MetallicAlphaSource
Float : _MetallicOpacity
Float : _NormalAlphaSource
Float : _NormalOpacity
Vector : _BaseColor
Vector : unity_Lightmaps_ST
Vector : unity_Lightmaps_TexelSize
Vector : unity_Lightmaps_HDR
Vector : unity_LightmapsInd_ST
Vector : unity_LightmapsInd_TexelSize
Vector : unity_LightmapsInd_HDR
Vector : unity_ShadowMasks_ST
Vector : unity_ShadowMasks_TexelSize
Vector : unity_ShadowMasks_HDR
Vector : _BaseColorMap_ST
Vector : _BaseColorMap_TexelSize
Vector : _BaseColorMap_HDR
Vector : _MaskMap_ST
Vector : _MaskMap_TexelSize
Vector : _MaskMap_HDR
Vector : _NormalMap_ST
Vector : _NormalMap_TexelSize
Vector : _NormalMap_HDR
Vector : _VTUVs0
Vector : _VTUVs1
Vector : colossal_MeshSize
Vector : colossal_TextureArea
Vector : DefaultPVTStack_ST
Vector : DefaultPVTStack_TexelSize
Vector : DefaultPVTStack_HDR
Texture : unity_Lightmaps
Texture : unity_LightmapsInd
Texture : unity_ShadowMasks
Texture : _BaseColorMap
Texture : _MaskMap
Texture : _NormalMap
Texture : DefaultPVTStack
```

## CurvedDecal
Shader name : `BH/Decals/CurvedDecalShader`
```
Float : _Metallic
Float : _Smoothness
Float : colossal_DecalLayerMask
Float : _DecalColorMask0
Float : _DecalColorMask1
Float : _DecalColorMask2
Float : _DecalColorMask3
Float : _DrawOrder
Float : _AffectAlbedo
Float : _AffectNormal
Float : _AffectMetal
Float : _AffectSmoothness
Float : colossal_LodDistanceFactor
Float : _DecalMeshBiasType
Float : _DecalMeshDepthBias
Float : _DecalMeshViewBias
Float : _DecalStencilRef
Float : _DecalStencilWriteMask
Float : _MetallicAlphaSource
Float : _MetallicOpacity
Float : _NormalAlphaSource
Float : _NormalOpacity
Float : _SmoothingDistance
Float : _TANGENTSPACE_OCTO
Vector : _BaseColor
Vector : unity_Lightmaps_ST
Vector : unity_Lightmaps_TexelSize
Vector : unity_Lightmaps_HDR
Vector : unity_LightmapsInd_ST
Vector : unity_LightmapsInd_TexelSize
Vector : unity_LightmapsInd_HDR
Vector : unity_ShadowMasks_ST
Vector : unity_ShadowMasks_TexelSize
Vector : unity_ShadowMasks_HDR
Vector : _BaseColorMap_ST
Vector : _BaseColorMap_TexelSize
Vector : _BaseColorMap_HDR
Vector : _MaskMap_ST
Vector : _MaskMap_TexelSize
Vector : _MaskMap_HDR
Vector : _NormalMap_ST
Vector : _NormalMap_TexelSize
Vector : _NormalMap_HDR
Vector : _VTUVs0
Vector : _VTUVs1
Vector : colossal_CurveParams
Vector : colossal_NetInfoviewColor
Vector : colossal_CurveScale
Vector : colossal_MeshSize
Vector : colossal_TextureArea
Vector : DefaultPVTStack_ST
Vector : DefaultPVTStack_TexelSize
Vector : DefaultPVTStack_HDR
Texture : unity_Lightmaps
Texture : unity_LightmapsInd
Texture : unity_ShadowMasks
Texture : _BaseColorMap
Texture : _MaskMap
Texture : _NormalMap
Texture : DefaultPVTStack
```