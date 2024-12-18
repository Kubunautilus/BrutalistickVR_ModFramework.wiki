## Creating a Custom Map
You can always check out the scene **CustomMapExample** found in the folder CustomMapExample/Scene if you need a reference for the steps. Or you can just copy the whole folder and start replacing things in there.
1. Copy the folder **ModMapTemplate** from the folder **Modding**. This will be referenced as _ModMapFolder_ further in the tutorial. Inside that folder are two folders, Resources and Scene. The Resources folder is where you'll be placing all the assets that are needed for your mod to work and it also contains a few basic materials and blocks for building your map. Everything that the map uses (textures, materials, models, etc.) should be contained in this folder. The scene folder should only contain that single scene and nothing else.
2. Rename the **ModMapTemplate** folder to your preferred name but this is mostly for your own convenience so you can easily find it.
3. Open the scene in the folder _ModMapFolder/Scene_. You can now start creating the level. I recommend using the blocks found in the _ModMapFolder/Resources/Prefabs_ folder to create most of it. Place these under at least one parent game object to make it easier to handle later on. You can use the **EnemyDimensions** from the _Modding/MapPrefabs_ folder to get a sense for the scale.  
For glass objects, you have to set the layer to **7: Glass**. Glass uses a different shader in-game so none of the material properties will carry over and instead it'll use the base game's glass material.  
![image](https://github.com/user-attachments/assets/9b6796a2-6c38-424d-a661-484dcef64c9a)  
  
    In case you want to use custom models, make sure to check out the [Using Custom Models](#using-custom-models) section below.  
  
4. In the scene, on the game object **CustomMap** there is a component called **Mod Map Wrapper**. Navigate to your _ModMapFolder/Resources/ScriptableObjects_ folder and drag the CustomMapTemplate scriptable object to the **Mod Map Wrapper**'s **Map Scriptable Object** slot. Then change the **CustomMapTemplate** scriptable object's **Your Steam ID** to your Steam ID. The easiest way to find this is to use [SteamIDFinder](https://www.steamidfinder.com/) and look under steamID3, the numbers after "U:1:" are what we're looking for. Please note that this is a different number from your steamID64 that's displayed in the URL of your profile. This is to help prevent other users from downloading your mods and reuploading them under their own names.  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/e48bdb96-7d69-4a5a-92d6-5b964dfd5766)  
    Additionally, check out the [Map Skyboxes](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/wiki/Map-Skyboxes) section to see which skybox you'd like to use.  
5. Once you've placed all the blocks that make up your level, open up the Modding Tools Tab from the menu bar on top of the window. This contains multiple helper methods and buttons to organize the level for the mod loader.  
![image](https://github.com/user-attachments/assets/ae11b690-b06c-43aa-a440-40a5fb840750)  
  
    Refer to the [Modding Tools Tab Cheat Sheet](#modding-tools-tab-cheat-sheet) below for more information on this tab.  
  
6. Place the **MenuUIPlaceholder**, **WeaponWallPlaceholder** and **PlayerSpawnPoint** in your preferred spots on the level. Make sure to leave the names untouched and make sure all of them are direct children of the **CustomMap** object
7. Under **CustomMap/SpawnPoints** game object, you can start copying and pasting the SpawnPoint (1) object to your preferred spots, just make sure they're above the ground. These will be the spawn points that enemies will randomly be spawned in. There's no limit to the amount of them but since the enemies will be spawned with a small offset from the spawn point anyway, there's no need to go crazy with the density of spawn points.
8. Now select the **CustomMap/NavMeshSurface** game object and press the bake button. Check if the whole generated navigation mesh is actually connected and feasible. Particularly doorways and such. If not, try playing with the Voxel Size, lower values will give a higher resolution navigation mesh but consume more memory and take longer to bake. Once you're satisfied with your result, navigate to the _ModMapFolder/Scene_ folder and inside, there should be another folder with your scene's name. Copy the resulting nav mesh from there into your _ModMapFolder/Resources_ folder. Otherwise the asset bundle will fail to build later on.


### Lighting
Now, these next steps are optional but go a long way to making your map look pretty with much better lighting all around.
1. Edit the Light Probe Group on the game object **LightProbes** so there's a nice distribution of light probes on the scene. This assures that after baking the light in the next steps, dynamic objects such as characters, weapons, and props are properly lit as well.
2. All the existing building blocks are already set up to receive and contribute to GI. If you have custom object(s), select the object(s) and under the component **Mesh Renderer**, under the **Lighting** tab enable Contribute Global Illumination and Receive Global Illumination should be set to Lightmaps.
3. Under the Lighting tab, in the Scene submenu, the selected Lighting Settings Asset (CustomMapExample) has a pretty good baseline. You can play around with these values to your liking but the only thing that should be left untouched is Max Lightmap Size, which has to be set to 512, otherwise you risk breaking the blood painting. Also the recommended Lightmapper is Progressive GPU, which is a _LOT_ faster than the Progressive CPU.<br>
![image](https://github.com/user-attachments/assets/c57b10ec-5281-4f41-b233-16808773480a)
4. Click the **Generate Lighting** button and wait for it to finish.
5. By default, it'll place the *.lighting file in the _ModMapFolder/Scene_ folder, make sure to move it into _ModMapFolder/Resources_ instead, otherwise the asset bundle will fail to build later on.


### Using Props
To use any props you've created according to the [Props section](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/wiki/Props) in your maps, all you have to do is just place the prop prefab into the map. If you want the props you've used in this map to be spawnable using the Spawn Gun, just place them in a new folder _ModMapFolder/Props_ and bundle them up separately. Otherwise they'll only be loaded into your map.

### Bundling Your Mod Up
1. Select the _ModMapFolder/Scene_ folder in the asset browser and in the bottom right under the inspector, there is a menu called AssetBundle.  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/2007ba4a-acc3-484b-b979-988986248e25)  
2. Click on that and select New...  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/005a68dc-18b6-479c-9634-762f25d166a9)  
3. Name your mod. Make sure the Asset Bundle containing the folder _ModMapFolder/Scene_ has a name that contains the string "scene". It is highly recommended to put a little personal touch on it, like your username, since Asset Bundles with the same name will fail to load. For example, if you have two separate mods that are both named examplemapscene, it'll only load the first one in and the second will give an error. This issue can be minimized by naming your mod something like examplemap_scene_bykubunautilus.
4. Repeat the same steps for the _ModMapFolder/Resources_ folder, this time making the sure the Asset Bundle's name contains the string "resources", such as examplemap_resources_bykubunautilus
5. Select _Assets/Build Mod AssetBundles_  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/818581de-09df-4806-a5a4-cc5feca5fe08)  
6. It'll now build your mod Asset Bundles and place them into a folder called CreatedModBundles. You can right click on that folder and click Show in Explorer. Now create a new folder with the name of your mod, this is the name that will show up on the Upload to Steam Workshop menu in-game. Place the created mod bundle files (for example custommapexampleresources and custommapexamplescene) inside the folder. Now find your BRUTALISTICK VR directory and navigate to BRUTALISTICK VR/BrutalistickVR_Data/StreamingAssets/Mods and place the created mod folder inside. The mod files must be placed there as a folder, loose Asset Bundles will not be loaded. Before uploading it to Steam Workshop, you should add a thumbnail to that folder, either "preview.png" or "preview.jpg" (case-sensitive). Thumbnails can't be added manually from the workshop page but other screenshots can be, and the description and the name can be changed at will.
7. Now the map should show up in the Sandbox mission menu once Modded Maps have been toggled on.

## Uploading to Steam Workshop

1. The first step is to add the launch argument "-modding" to your install.  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/3ea301fd-7abb-47fa-8d07-f9565576fb94)  
1.b. If your map mod doesn't include a separate props Asset Bundle, the required data to upload the mod will not be loaded in until you load the map at least once. Before proceeding to the next step, load the map from the Sandbox menu and then return to the Main Hub.  
2. In the Main Hub, there should be a new button on the Main Options menu called Enter Mod Workshop.
3. If you entered your Steam ID correctly, the mods should show up in the place where the mission menu does in the base game. It might take some time to load it in, especially if you've already uploaded a mod before.
4. If you've already uploaded a mod before, it'll show two options next to the mod, Upload as New or Upload as Update. Otherwise only the Upload as New button will be shown.
### Upload as New
Uploading as New will create a new workshop page for your item with the preview file thumbnail, with the folder name as a title and with visibility set to private. It may appear to not work at first but once it finishes uploading, it'll open the Steam Overlay to the freshly created workshop page. Once it does, you can start changing the name, description and adding screenshots. Once you're ready, you can make the workshop page public to allow others to download it. This is probably easier to do outside of your headset but the overlay exists as confirmation that the upload succeeded.
### Upload as Update
Clicking Upload as Update will then give you the next page where you can choose from your previously uploaded mods. This will update it with the new files in the mod folder and will replace the preview image if one is supplied. Once this is completed, it will open the Steam Overlay to the updated workshop page.

## Using Custom Models

**WARNING!!! Using huge models as the whole terrain or even the whole map as a lot of games do, is nearly impossible. Due to the way the blood painting works, every model generates its own secondary texture and the larger the model, the worse the blood painting performance gets and eventually, the blood will just be really low resolution and stretched out if it even displays in the first place.**  
  
When using custom models, make sure to enable Read/Write and Generate Lightmap UVs in the model import settings. This ensures that blood painting and decals work properly.

## Modding Tools Tab Cheat Sheet

### Change Selected Objects to Dirt
This option changes all selected objects to be considered as Dirt when the mod is loaded.

### Change Selected Objects to Concrete
This option changes all selected objects to be considered as Concrete when the mod is loaded.

### Change Selected Objects to Metal
This option changes all selected objects to be considered as Metal when the mod is loaded.

### Change Selected Objects to Wood
This option changes all selected objects to be considered as Wood when the mod is loaded.

### Change Selected Objects to Glass
This option changes all selected objects to be considered as Glass when the mod is loaded.

### The Parent to Look Up Child Materials For
When the button **Try to Set Parent According to Material Name** is pressed, look through all the child objects of this to try and automatically set the Material type for the mod loader.
### Extra Material Names For Object Types
The string that the **Try to Set Parent According to Material Name** should search for in addition to the preset strings. For example, if you want materials with the string "monitor" in them to be considered as Glass, just add the string "monitor" under **Glass Material Names**
### Try to Set Parent According to Material Name
Tries to automatically set object Material type according to preset strings and the strings defined under the **Extra Material Names For Object Types** tab
### Hide Object in Editor After Setting Material
Should objects be hidden from view once their material has been set using the Map Modding Tools. Usually this is not needed for handcrafted levels but in case of imported maps, which might have hundreds of materials, it can be simpler to just hide objects that already have a material assigned so you can keep setting material types until there are no more visible objects.
### Automatically Add Mesh Collider
Should a mesh collider be automatically added once the material type has been assigned. Can be simpler for imported maps but is unnecessary for levels made from the premade building blocks. Keep in mind that large amounts of non-convex mesh colliders can be detrimental to performance so this option is quick a way to divide your FPS for large levels.
### Set All Objects With Same Material
When one selected object has its material type assigned, search for all objects with the same material and assign those to the same material type.