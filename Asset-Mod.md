# Asset Mod


First you need to [create your assets]().

Here is the step to create an AssetMod:  
1. Read the C:S 2 wiki on how to set up the [Modding Toolchain](https://cs2.paradoxwikis.com/Modding_Toolchain).

2. Once you have the modding toolchain ready, you can open Visual Studio 2022 and create a new project.
    <details>
    <summary>Image</summary>

    ![Create a new Project](Images/AssetMod/image.png)
    </details>

3. Search the `Cities: Skylines II` mod template, select it and click on `Next`.
    <details>
    <summary>Image</summary>

    ![Mod Template](Images/AssetMod/image-1.png)
    </details>

4. Setup your project.
    <details>
    <summary>Image</summary>

    ![Config Mod](Images/AssetMod/image-2.png)

    </details>

5. Setup more your project, you can already edit the desciption of your mod, you can also edit it later.
    <details>
    <summary>Image</summary>

    ![More config](Images/AssetMod/image-3.png)
    </details>

6. Now you need to add ExtraAssetImporter as dependency to your project.

    For That you need to double click on the project name (see image under), if you don't have this panel press `Ctrl + Alt + L`.
    <details>
    <summary>Image</summary>

    ![Dependency 1](Images/AssetMod/image-4.png)
    </details>

    Once you double click on it you should see that pop (see the image)
    <details>
    <summary>Image</summary>

    ![CODE](Images/AssetMod/image-5.png)
    </details>
    

    Add this code :

    ```cs
    <ItemGroup>
        <Reference Include="$(UserDataPath)\.cache\Mods\pdx_mods\80529_*\ExtraAssetsImporter.dll" Private="False" />
    </ItemGroup>
    ```
    And the file should look like this and you should see the ExtraAssetsImporter in your dependency.

    <details>
    <summary>Image</summary>

    ![Dependency](Images/AssetMod/image-6.png)
    ![Yep It's in it](Images/AssetMod/image-7.png)
    </details>

7. Since wa are in this file we are going to add the code needed to send your assets to PDX mod.

    For that you need copy/past this code in the file
    ```cs
    <Target Name="GetCustomAssetsFiles" AfterTargets="DeployWIP">
		<ItemGroup>
		  	<AdditionalFilesToDeploy Include="CustomAssets\**\*.*" />
		</ItemGroup>
		<Copy SourceFiles="@(AdditionalFilesToDeploy)" DestinationFiles="@(AdditionalFilesToDeploy->'$(DeployDir)\%(RecursiveDir)%(Filename)%(Extension)')" />
	</Target>
    ``` 
    <details>
    <summary>and it should now look like this.</summary>

    ![Copy CustomAssets Files](Images/AssetMod/image-8.png)
    </details>

8. Now that you have ExtraAssetsImporter as dependency we can create create the asset mod.
    
    For that double click on the Mod.cs file and start by deleting all the content in the `OnLoad` and in the `OnDispose` function, also delete `public static ILog Log` line (there is an image under). 
    
    Now add this line before the OnLoad method (there is an image under).
    ```c#
    private string pathToModFolder;
    ```
    
    Next add these lines in the OnLoad method (there is an image under).
    ```c#
    if (!GameManager.instance.modManager.TryGetExecutableAsset(this, out var asset)) return;

    pathToModFolder = $"{new FileInfo(asset.path).DirectoryName}";

    ExtraAssetsImporter.EAI.LoadCustomAssets(pathToModFolder);
    ```
    > [!NOTE]
    > Older versions of this guide also called `ExtraAssetsImporter.EAI.UnLoadCustomAssets(pathToModFolder);` in the `OnDispose` method. This method is now obsolete and does nothing useful: you don't need it anymore, and you can remove it from existing mods.

    <details>
    <summary>The content of the file should look like this at the end.</summary>

    ![AssetMod](Images/AssetMod/image-9.png)

    </details>

9. Now let's add the custom assets to the mod. For that you need to create your `CustomAssets` folder in the project folder and then move all your custom assets folders in this `CustomAssets` folder. Everything in `CustomAssets` is copied to the root of your mod when you build it.

    - For the [new importers](https://github.com/AlphaGaming7780/ExtraAssetsImporter/wiki/%5BNEW%5D-Importers) (recommended): `Decals`, `Surfaces`, `NetLanesDecal`, `Localization`, and the `AssetPack.json` file (with its optional `<ModName>.svg` icon).
    - For the old importers: `CustomSurfaces`, `CustomDecals`, `CustomNetLanes`.

    ```
    CustomAssets/
     ├── AssetPack.json
     ├── Localization/
     ├── Decals/
     ├── Surfaces/
     └── NetLanesDecal/
    ```

    > [!IMPORTANT]
    > The name of your mod's `.dll` (before the first `_`) is part of the prefab name of every asset. Don't rename your project once your assets are released, or they will be missing in existing saves.
    <details>
    <summary>Like this</summary>

    ![CustomAssets folder](Images/AssetMod/image-10.png)  
    </details>

10. Let's Build our mod now.
    To do that right click on the project file
    <details>
    <summary>To do that right click on the project file and click on Build.</summary>

    ![CustomAssets folder](Images/AssetMod/image-4.png)  
    </details>

11. You can start the game and place your custom assets.

12. To publish your assets mod read the [important information on the game wiki](https://cs2.paradoxwikis.com/Modding_Toolchain#Important_to_note) and [follow the step on the C:S 2 wiki](https://cs2.paradoxwikis.com/Modding_Toolchain#How_to_publish_a_Code_Mod) and for the Dependency ID put this one `80529`.

If you need help, join one or the two discord mentioned in the [Community](https://github.com/AlphaGaming7780/ExtraAssetsImporter#community)