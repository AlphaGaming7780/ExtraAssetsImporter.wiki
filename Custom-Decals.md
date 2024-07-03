# Custom Decals
To add a custom decal to your game. First you need to [locate the ModsData folder of EAI](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Locate-the-local-game-folder#how-to-locate-the-local-game-folder), once you find it you can create a folder in it and name it `CustomDecals`. You can now create a new folder, this folder is the category of your decal.

This category folder can have one of these names : `Alphabet`, `Beach`, `Graffiti`, `Ground`, `Industry`, `Leaf`, `Misc`, `Numbers`, `Parking`, `Puddles`, `RoadAssets`, `RoadMarkings`, `Stains`, `Trash` and `WallDecor`.

In the category folder you just create, create a new folder and name it with the name of your decal and in this folder you need to at least have `_BaseColorMap.png`, the other file : `_MaskMap.png`, `_NormalMap.png`, `icon.png` & `decal.json` (this one is highly recommended) are optional.

You can find an example of `decal.json` [here](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/The-JSON) or in any mod that add custom decals.

I recommend you to use texture of 512×512 to 1024x1024.

> [!NOTE]  
> The mod automatically resize the icon to 128x128 and if there is no `icon.png` in the folder, the mod create one using the `_BaseColorMap.png`.

## _BaseColorMap
The base colour map, is the texture of the surface, here is some example of _BaseColorMap  
![_BaseColorMap](https://github.com/AlphaGaming7780/ExtraAssetsImporter/assets/69048433/348c4f77-4169-4bb7-be73-89a66737a41d)

## _NormalMap
The normal map, is the texture that add shadow to the surface, to create a 3D effect. It usually looks blue, but for the game it's pink.
Unity already made a wiki on that [here](https://docs.unity3d.com/2018.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html).
For an unknown reason, you need to linear invert the colour of the red channel of this texture to make it work properly.
Here is some example of _NormalMap :  
![_NormalMap](https://github.com/AlphaGaming7780/ExtraAssetsImporter/assets/69048433/384b8f30-ae66-478b-bdfb-b9c4a1f800f6)

## _MaskMap
This texture is a combination of multiple one, Unity made a good wiki for that [here](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@14.0/manual/Mask-Map-and-Detail-Map.html#mask-map)
Here is some example of _MaskMap:  
![_MaskMap](https://github.com/AlphaGaming7780/ExtraAssetsImporter/assets/69048433/8acb236a-9d6d-4401-a1be-c44146281100)