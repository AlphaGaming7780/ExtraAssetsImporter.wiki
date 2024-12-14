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