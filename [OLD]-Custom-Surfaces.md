# Custom Surfaces
To add a custom surface to your game. First you need to [locate the ModsData folder of EAI](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/Locate-the-local-game-folder#how-to-locate-the-local-game-folder), once you find it you can create a folder in it and name it `CustomSurfaces`. You can now create a new folder in this `CustomSurfaces` folder, this folder is the category of your surface.

This category folder can have one of these names : `Brick`, `Concrete`, `Grass`, `Ground`, `Misc`, `Pavement`, `Rock`, `Sand`, `Tiles`, `Water` & `Wood`.

In the category folder you just create, create a new folder and name it with the name of your surface and in this folder you need to at least have `_BaseColorMap.png`, the other file : `_MaskMap.png`, `_NormalMap.png`, `icon.png` & `surface.json` (this one is highly recommended) are optional.

You can find examples of `surface.json` [here](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/The-JSON) and [here](https://github.com/AlphaGaming7780/ExtraAssetsImporter/tree/main/ExempleJSON) or in any mod that add custom surfaces.

I recommend you to use texture of 512×512 to 1024x1024.

> [!NOTE]  
> The mod automatically resize the icon to 128x128 and if there is no `icon.png` in the folder, the mod create one using the `_BaseColorMap.png`.

You can also put a JSON file next to the PNG file, to control all the parameter of your surface. You can find examples of JSON in the [ELT-Surfaces](https://github.com/AlphaGaming7780/ELT-Surfaces) mod or if you want to see the game surface go [here](https://github.com/AlphaGaming7780/ExtraLandscapingTools/tree/DEV/ExempleJSONSurface).

## _BaseColorMap
The base colour map, is the texture of the surface, here is some example of _BaseColorMap  
![_BaseColorMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools/assets/69048433/5f3381bb-e913-4d4b-aef8-a95e365efc3b)
![_BaseColorMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools/assets/69048433/87e3b156-12f6-4def-a9db-b9fa1d883137)

## _NormalMap
The normal map, is the texture that add shadow to the surface, to create a 3D effect. It usually looks blue, but for the game it's pink.
Unity already made a wiki on that [here](https://docs.unity3d.com/2018.3/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html).
For an unknown reason, you need to linear invert the colour of the red channel of this texture to make it work properly.
Here is some example of _NormalMap :  
![_NormalMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools/assets/69048433/1afc4be5-6f32-4025-86b7-f4c48100315a)
![_NormaMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools/assets/69048433/0ca57df1-007b-429f-8eea-3b2deb7b2566)


## _MaskMap
This texture is a combination of multiple one, Unity made a good wiki for that [here](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@14.0/manual/Mask-Map-and-Detail-Map.html#mask-map)
Here is some example of _MaskMap:  
![_MaskMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools/assets/69048433/6584809a-4981-4720-8a35-c5e01afc9779)
![_MaskMap](https://github.com/AlphaGaming7780/ExtraLandscapingTools/assets/69048433/8a9812b7-1b45-42ec-a4fb-128caf805cf8)