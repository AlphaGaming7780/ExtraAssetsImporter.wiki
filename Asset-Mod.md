# Asset Mod


First you need to [create your assets]().

Here is the step to create an AssetMod:  
1. Read the C:S 2 wiki on how to set up the [Modding Toolchain](https://cs2.paradoxwikis.com/Modding_Toolchain).

2. Once you have the modding toolchain ready, you can open Visual Studio 2022 and create a new project.
    <details>
    <summary>Image</summary>

    ![Create a new Project](Images/RadioMod/image.png)
    </details>

3. Search the `Cities: Skylines II` mod template, select it and click on `Next`.
    <details>
    <summary>Image</summary>

    ![Mod Template](Images/RadioMod/image-1.png)
    </details>

4. Setup your project.
    <details>
    <summary>Image</summary>

    ![Config Mod](Images/RadioMod/image-2.png)
    </details>

5. Setup more your project, you can already edit the desciption of your mod, you can also edit it later.
    <details>
    <summary>Image</summary>

    ![More config](Images/RadioMod/image-3.png)
    </details>

6. Now you need to add ExtendedRadio as dependency to your project.

    For That you need to double click on the project name (see image under), if you don't have this panel press `Ctrl + Alt + L`.
    <details>
    <summary>Image</summary>

    ![Dependency 1](Images/RadioMod/image-4.png)
    </details>

    Once you double click on it you should see that pop (see the image)
    <details>
    <summary>Image</summary>

    ![CODE](Images/RadioMod/image-5.png)
    </details>
    

    Add this code :

    ```cs
    <ItemGroup>
        <Reference Include="$(UserDataPath)\.cache\Mods\mods_subscribed\75862_*\ExtendedRadio.dll" Private="False" />
        <Reference Include="$(UserDataPath)\.cache\Mods\mods_subscribed\75862_*\0Harmony.dll" Private="False" />
    </ItemGroup>
    ```
    And the file should look like this and you should see the ExtendedRadio in your dependency.

    <details>
    <summary>Image</summary>

    ![Dependency](Images/RadioMod/image-6.png)
    ![Yep It's in it](Images/RadioMod/image-7.png)
    </details>

7. Since wa are in this file we are going to add the code needed to send your radio to PDX mod.

    For that you need copy/past this code in the file
    ```cs
    <Target Name="GetCustomRadiosFiles" AfterTargets="DeployWIP">
		<ItemGroup>
		  	<AdditionalFilesToDeploy Include="CustomRadios\**\*.*" />
		</ItemGroup>
		<Copy SourceFiles="@(AdditionalFilesToDeploy)" DestinationFiles="@(AdditionalFilesToDeploy->'$(DeployDir)\CustomRadios\%(RecursiveDir)%(Filename)%(Extension)')" />
	</Target>
    ```
    <details>
    <summary>and it should now look like this.</summary>

    ![Copy CustomRadios Files](Images/RadioMod/image-8.png)
    </details>

8. Now that you have ExtendedRadio as dependency we can create create the radio mod.
    
    For that double click on the Mod.cs file and start by adding this line before the OnLoad method (there is an image under).
    ```c#
    private string pathToCustomRadiosFolder;
    ```
    
    Next add this lines in the OnLoad method (there is an image under).
    ```c#
    pathToCustomRadiosFolder = $"{new FileInfo(asset.path).DirectoryName}\\CustomRadios" ;

    ExtendedRadio.CustomRadios.RegisterCustomRadioDirectory(pathToCustomRadiosFolder);
    ```
    And alos add this line in the OnDispose method (there is an image under).
    ```c#
    ExtendedRadio.CustomRadios.UnRegisterCustomRadioDirectory(pathToCustomRadiosFolder);
    ```
    <details>
    <summary>The content of the file should look like this.</summary>

    ![RadioMod](Images/RadioMod/image-9.png)
    </details>

9. Now let's add the custom radio to the mod. For that you need to move your `CustomRadios` folder in the project folder.
    <details>
    <summary>Like this</summary>

    ![CustomRadios folder](Images/RadioMod/image-10.png)  
    </details>

10. Let's Build our mod now.
    To do that right click on the project file
    <details>
    <summary>To do that right click on the project file and click on Build.</summary>

    ![CustomRadios folder](Images/RadioMod/image-4.png)  
    </details>

11. You can start the game and see listen to your radio.

12. To publish your radio mod [follow the step on the C:S 2 wiki](https://cs2.paradoxwikis.com/Modding_Toolchain#How_to_publish_a_Code_Mod) and for the Dependency ID put this one `75862`.

This mod also have an API, which let mod communicate with it. You can find everything you can do with this API in the [API section](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/API).

If you don't know how to create a mod, join one or the two discord mentioned in the [Community](https://github.com/AlphaGaming7780/ExtendedRadio#community) and asked people how to do it. There is also a lot of mod template for C:S2.