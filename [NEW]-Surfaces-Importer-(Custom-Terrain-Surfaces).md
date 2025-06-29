**Folder structure**: Under the Surfaces root, each category (`Brick`, `Concrete`, `Grass`, `Ground`, `Misc`, `Pavement`, `Rock`, `Sand`, `Tiles`, `Water` & `Wood`) has subfolders for each surface asset. For example:
```
Surfaces/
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
-  `_BaseColorMap.png` – Optional. The base color texture for the surface (diffuse/albedo).
- `_NormalMap.png` – Optional. Normal map texture for the surface. If provided, it will be imported and applied; otherwise the surface will have no normal - mapping.
- `_MaskMap.png` – Optional. Mask map texture (RGBA channels typically encode Metallic, Smoothness, etc., depending on the shader). If provided, it will be imported and applied.
- `icon.png` – Optional. A custom icon for this surface in the UI. If absent, the importer will auto-generate a thumbnail icon from the base color texture (resized to 128×128 pixels).
- `Material.json` – Optional. 
- `Prefab.json` – Optional.