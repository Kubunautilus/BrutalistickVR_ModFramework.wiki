## Creating a Custom Prop
You can always check out the props used in **CustomMapExample** found in the folder CustomMapExample/Props if you need a reference for the steps. Or you can just copy the whole folder and start replacing things in there.
1. Create a new folder that will contain all the required files for your prop (textures, materials, models, etc.).
2. Create a new empty parent object in the scene, either the Scenes/ModdingScene or your own scene.
3. Add a Mod Prop Wrapper script to the parent object.
4. Make sure to enable **Read/Write** and **Generate Lightmap UVs** in the model import settings. This ensures that blood painting, decals, deformation, and breaking work properly. Then you can add your model as a child to the parent object.
5. Add the components you want to the child object. At the very least, it should have a Rigidbody and at least one Collider component. Keep in mind that using a Mesh Collider only works with the Convex checkbox checked for dynamic rigidbodies. Although all base Unity components ought to work, different joints, Audio Sources and such.
5. Create a new folder in your prop folder called ScriptableObjects and create a Scriptable Object that will contain the info about the prop in there and drag it into the corresponding slot on the Mod Prop Wrapper script.  
![image](https://github.com/user-attachments/assets/5b9641dd-fe16-4a71-aa67-7951a097b99f)  
If you don't need either Breakable Prop or Deformable Prop, you should use PhysicsPropScriptableObject. Otherwise using only Breakable Prop, Deformable Prop or both of them together will suffice.  
For Deformable Props, your model should be properly set up as well. Since deformation happens according to the mesh, a low vertex density will not let the model deform properly but too high of a density and it'll start to cause performance issues. Feel free to check out the wireframe of the barrel to get an idea of what to aim for.    
6. Breakable Prop and Deformable Prop require more info. Hover over each of the field texts to get more info about what each value does.
7. Each of these scriptable objects has a field _Your Steam ID_.  Change the scriptable object's **Your Steam ID** to your Steam ID. The easiest way to find this is to use [SteamIDFinder](https://www.steamidfinder.com/) and look under steamID3, the numbers after "U:1:" are what we're looking for. Please note that this is a different number from your steamID64 that's displayed in the URL of your profile. This is to help prevent other users from downloading your mods and reuploading them under their own names.  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/e48bdb96-7d69-4a5a-92d6-5b964dfd5766)  


### Bundling Your Mod Up
1. Select the prop mod's folder in the asset browser and in the bottom right under the inspector, there is a menu called AssetBundle.  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/2007ba4a-acc3-484b-b979-988986248e25)  
2. Click on that and select New...  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/005a68dc-18b6-479c-9634-762f25d166a9)  
3. Name your mod. It is highly recommended to put a little personal touch on it, like your username, since Asset Bundles with the same name will fail to load. For example, if you have two separate mods that are both named examplepropmod, it'll only load the first one in and the second will give an error. This issue can be minimized by naming your mod something like examplepropmodbykubunautilus.
5. Select _Assets/Build Mod AssetBundles_  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/818581de-09df-4806-a5a4-cc5feca5fe08)  
6. It'll now build your mod Asset Bundles and place them into a folder called CreatedModBundles. You can right click on that folder and click Show in Explorer. Now create a new folder with the name of your mod, this is the name that will show up on the Upload to Steam Workshop menu in-game. Place the created mod bundle files (for example examplepropmod) inside the folder. Now find your BRUTALISTICK VR directory and navigate to BRUTALISTICK VR/BrutalistickVR_Data/StreamingAssets/Mods and place the created mod folder inside. The mod files must be placed there as a folder, loose Asset Bundles will not be loaded. Before uploading it to Steam Workshop, you should add a thumbnail to that folder, either "preview.png" or "preview.jpg" (case-sensitive). Thumbnails can't be added manually from the workshop page but other screenshots can be, and the description and the name can be changed at will.
7. Now the props should show up on the Spawn Gun in sandbox mode.

## Uploading to Steam Workshop

1. The first step is to add the launch argument "-modding" to your install.  
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/3ea301fd-7abb-47fa-8d07-f9565576fb94)  
2. In the Main Hub, there should be a new button on the Main Options menu called Enter Mod Workshop.
3. If you entered your Steam ID correctly, the mods should show up in the place where the mission menu does in the base game. It might take some time to load it in, especially if you've already uploaded a mod before.
4. If you've already uploaded a mod before, it'll show two options next to the mod, Upload as New or Upload as Update. Otherwise only the Upload as New button will be shown.
### Upload as New
Uploading as New will create a new workshop page for your item with the preview file thumbnail, with the folder name as a title and with visibility set to private. It may appear to not work at first but once it finishes uploading, it'll open the Steam Overlay to the freshly created workshop page. Once it does, you can start changing the name, description and adding screenshots. Once you're ready, you can make the workshop page public to allow others to download it. This is probably easier to do outside of your headset but the overlay exists as confirmation that the upload succeeded.
### Upload as Update
Clicking Upload as Update will then give you the next page where you can choose from your previously uploaded mods. This will update it with the new files in the mod folder and will replace the preview image if one is supplied. Once this is completed, it will open the Steam Overlay to the updated workshop page.

