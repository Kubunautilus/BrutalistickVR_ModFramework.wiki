# Creating a Firearm
Open the **ModdingScene** from the folder **Scenes**. There are multiple example weapons, one for each of the weapon types. There is no separate example for regular magazine-fed rifles since they work about the same as pistols, it's just the grab point that differs.
## Setup
1. Create a new folder (this will be referenced as _ModWeaponFolder_ further in the tutorial) where you'll be placing all the assets that are needed for your mod to work. Everything that the weapon prefab uses should be contained in this folder. It is more memory friendly to create multiple weapons in one mod if they have at least one overlapping asset (Texture, Material, Model, Audio), otherwise it'll load both instances of the asset into memory and in some cases, even fails to load the asset bundles due to Unity detecting overlapping bundles.
2. Make a copy of the closest weapon type and/or shape to make it easier to set up your own weapon. To do this, find the example that's the closest to your intended weapon, drag its prefab into the **ModdingScene**, right click it inside the scene, select Prefab -> Unpack and you should be ready to start replacing parts. Starting from models and materials to colliders and such.  
![image](https://github.com/user-attachments/assets/cca2e745-e805-43d0-b0b6-4fc7e8881a5a)
3. Your weapon's model should have a separate slide/bolt model, a magazine model and a round casing and bullet model.

For materials, make sure you use the **Universal Render Pipeline/Lit** shader. This will be automatically converted to a shader that's supported by the game when the mod is loaded in. For now, transparent materials are not supported, Occlusion and Height maps are not taken into account and neither are Detail Inputs or Advanced Options.

## Creating the base for the weapon
1. First off, you'll want to change the model for the weapon. Replace the model and materials and make sure the scale is fine. It can be really time consuming if you add all the required objects, components and colliders, and you then find out that the weapon is 10x smaller or bigger than intended so you have to redo everything.
2. Add colliders to your weapon. Mesh colliders won't work this time around since different colliders will have to be used for different grip points. The grab points should have trigger colliders as well to make it easier to pick up. All of this also goes for the slide or bolt model. Reference the example firearms to see how the colliders should be set up.
3. Make sure that Mesh Renderer components have a direct route to their colliders in order for the blood painting to work. Meaning the colliders should ideally be the children of the Mesh Renderer or on the same game object as the Mesh Renderer itself.
4. Make sure the top-level parent has a Rigidbody component (mass should be set according to the weapon's real life weight, in kilograms), and a Mod Firearm Wrapper component. If you copied an example mod, this should already be taken care of. Also make sure your slide/bolt has a Cocking Handle Wrapper component.

## Creating the rounds
1. Drag the casing, bullet and possibly round models into the scene. Give them materials and make sure they point towards the Z-axis (blue) at zero rotation. If needed, create an empty object, parent the models to that and then rotate the models so they'd point towards the Z-axis. Just leave the parent object to zero rotation. You should have 3 different objects, one for the round, one for the casing, and one for the bullet.
2. Add (capsule) colliders and a Rigidbody components (with your preferred mass) to the round and casing. This is not needed for the bullet.
3. Make a new folder inside your _ModWeaponFolder_ for Prefabs (again, not needed but will help you organize) and drag the 3 required ammo objects inside there.
4. Create a new Bullet Scriptable Object. Name it something descriptive and set up all the values. The default values are for 9mm bullets but you can look around inside the examples to get a feel for what the values might be. Although most of the values are pretty self-explanatory.  
![image](https://github.com/user-attachments/assets/45bcaaf0-c0e5-4e7a-806a-77d811d7c65a)

5. Create a new empty object in the scene, name it BulletPrefab (can be named something else but will be referred to as this later on), and add a Bullet Wrapper component to it. Drag your created round, casing and bullet prefabs to the corresponding slots and the Bullet Scriptable Object to its slot.
6. Drag the BulletPrefab object inside the same folder.

## Manually placed components and objects for Mod Firearm Wrapper
1. **Firearm Scriptable Object**. Create a new Firearm Scriptable Object, change all the values to something that suits your weapon and then add it to the Firearm Scriptable Object slot. Most of the values should be self-explanatory but if you have any questions, feel free to pop on over to the Discord server and I'll gladly answer.
2. **Main Grab Point**. This will be the main grip position, the one that will be grabbed when you pull it out of a holster and also the one that will allow trigger operation and releasing the magazine, cylinder or barrels, depending on the weapon. The **Grab Point** is the center of mass for the grab point, place it in the middle of the handle. The **Grab Detection Colliders** are the colliders that will be considered for the grab point when you pick it up off the ground. The **Hand Pose** is what your hand will look like when holding it. The **Trigger Pose** is what the hand pose will look like when the trigger is fully pressed. You may leave these empty for now, we'll get to hand posing later on.
3. **Stabilizer Grabpoints**. These will be the stabilizing grab points, or the supporting hand for pistol grips and the front grips for anything similar to a rifle. Basically any grab point that isn't the main one. Set this one up similarly to the **Main Grab Point**, but this one doesn't have a **Trigger Pose**.
4. **Trigger Object**. For now, you can just drag the correct trigger object to the slot Trigger Object/**Trigger Object**. The rest of the setup will be done later, using a helper script.
5. **Chambered Round** and **Chambered Casing**. Drag and drop the Round and Casing prefabs as children of the slide/bolt. Move them into place so they're properly chambered in their default state. Then add them to the corresponding Chambered Round and Chambered Casing slots on the Mod Firearm Wrapper.
6. Place the **Ejection Port** object to where the casings or rounds will be ejected from. They are ejected towards the X-axis (red).
7. Place the **Vertical Recoil** point to the end of the barrel (this is where the vertical recoil will be applied, towards the Y-axis) and the **Backward Recoil** to around the back of the weapon (applied towards the Z-axis).
8. Place the **Bullet Origin** slightly inside of the barrel's collider. This is so you could press the weapon up against someone and it'd still be able to hit them. It won't hit the collider if it starts from the inside of it.
### Magazine Properties
1. **Magazine Trigger Collider**. This is the trigger collider that the weapon will use to detect collision with magazines that should be loaded.
2. **Mag Grab Trigger Collider**. This is the trigger collider that will be used to detect when you manually try to grab the magazine from the socket.
3. **Auto Release Mag Trigger Collider**. This is the trigger collider that is used to detect when you move a new magazine next to the socket in order to automatically release the magazine.
4. **Magazine Socket**. This will be the actual position the mag will stay in once it's been socketed. Just assign it for now, you'll be able to move it into the correct spot using a helper tool later on.
5. **Mag Must Be Held**. This toggle allows your weapon to grab magazines from your belt if this is disabled. Otherwise it's only able to grab mags from your hand.

### Audio clips
These are fairly self-explanatory but if you do have any questions about this, hop on over to the Discord server.

### Specific options
More info on these will be given further on. If you're not making a different type of weapon from normal, these can be disregarded.
1. **Revolver Specific** - If you're making a revolver, these settings are for those.
2. **Break-Action Specific** - If you're making a Break-Action weapon, these settings are for those.
3. **Multi-Barrel Options** - If you're making a multi-barreled weapon that isn't a break-action, these settings are for those. A gatling barrel will also require the style to be set to Gatling.
4. **Gatling Barrel Options** - Specific options for a minigun style gatling barrel


## Manually placed components and objects for Cocking Handle Wrapper
1. **Handle Type**
* **Reciprocating** - The handle moves along with each shot, think pistol slides and such, automatically chambering each new round.
* **Non-Reciprocating** - The handle is only for cocking and doesn't move along with each shot
* **Pump** - The handle also doubles as the stabilizing grab point.
* **Bolt** - The handle has rotation in addition to linear movement. Use this one for bolt-actions.
2. **Animated Gun Parts** - These will move along with the handle. Think pump-actions where the pump object is separate from bolt object, or weapons such as the G3, where the bolt moves independently from charging handle.
3. **Forward** and **Backward Positions**, as well as **Eject** and **Chamber Positions**, will be set using a helper tool later on.
4. **Grab Points** - Similarly to Stabilizer Grabpoints, these will be the hand poses that your hands will take when grabbing this. You can add multiple of these to one grab point to allow different grip types. For example, on the Deagle, one pose is with the thumb facing the barrel and the other is with the thumb facing towards you.
5. **Slide Forward** and **Slide Backward** are the audio clips that will be played once you release the slide or pull the slide back, respectively.
6. **Bolt Action Settings** - These govern the rotation settings of the Bolt Handle Type

## Manually placed components and objects for the magazine
1. The first thing you need is the mag model.
2. Add a **Magazine Wrapper** component and colliders for the magazine.
3. Drag the **BulletPrefab** you created earlier into the **Bullet Wrapper Prefab **slot.
4. **Grab Point** - This is the hand pose for grabbing the mag. If you choose to **Use Automatic Posing**, this can be left empty and your hand will automatically try to grab it according to the relative position between the two.
5. The rest of the values will be set using a helper tool later on.

# Helper Tools
These tools can be found on the top context bar under the tab Modding Tools.  
![image](https://github.com/user-attachments/assets/0963101c-9f0d-421c-9b89-2374bd8dad6f)
## Magazine Helper
1. Drag your Magazine Object to the Magazine Object slot, and your BulletPrefab to the Bullet Wrapper Prefab slot.
2. Set the Magazine Capacity to the amount of rounds the magazine can hold and Max Rounds To Render to the same amount (can be set lower for large magazines where the extra rounds wouldn't be visible anyway)
3. Click on Set First Round Position. This will create or find the FirstRoundPosition object that will be used as the center point.
4. Move the First Round Position to the top of the magazine. If the rotation is off, change the First Round Rotation until it looks fine.
5. Set the Offset Per Round. It should be about half the diameter of the round but feel free to play around with this value.
6. Set the Round Direction. Each of the X, Y, and Z values should be in the range of -1 to 1, lower or higher values may have unintended consequences.
7. Progressive Direction Change and Progressive Rotation are for curved magazines, such as the AK-47's mag.
8. Alternating Offset is used for dual-stack magazines. Alternating Applies To First is whether the first round should have an offset applied to it or should it be centered.
9. Play around with the values until everything seems to be in place. Then click Save Magazine Prefab As... and save it to your _ModWeaponFolder_.


Once you've done this, 

## Firearm Helper
1. Drag your weapon to the Firearm Wrapper slot.
2. **Edit Magazine Position** will help you place the magazine into the slot properly. Click **Save Magazine Position** once you're done.
3. **Edit Trigger Position** will help you set the trigger position and rotation for the idle position and the pulled position.
4. **Start Editing Slide** helps set the Forward, Backward, Chamber and Eject position. From front to back, the order of these should be Forward -> Chamber -> Eject -> Backward. If it's a bolt type, Max Bolt Rotation is for unlocking the bolt's linear movement and Snap To Start is the rotation below which it'll automatically snap itself closed. Once you're done, click Stop Editing Cocking Handle.
5. **Start Editing Gun Parts**. If you have assigned any moving parts independently from the Cocking Handle, you can modify these here, similarly to the Slide Editing.

## Hand Poser
**NB!** For hand pose mirroring to work properly, the grabpoint should have a rotation of (X:0, Y:0, Z:90)
1. Drag the Grab Point you're about to make a handpose for into the Grab Point slot on the Hand Poser tab.
2. For the **Hand Pose To Load** try to select the closest hand pose out of the example weapons, this'll make your life much easier than trying to pose something from zero. For pistol grips, the closest would be DeagleGrip but for rifle handles the closest one might be HuntingRifleGrip. Also, it isn't possible to load an empty hand pose anyways.
3. Click **Load From Hand Pose**. This will allow you to start posing individual fingers or move and rotate the whole hand.
You can disable the visibility for individual hands by opening up the GrabPoint hierarchy, then HandModels and clicking the Eye icon to temporarily hide it from view.  
![image](https://github.com/user-attachments/assets/45231c8d-a0c8-4a3a-994e-015e1ef59e25)
4. It's easiest to pose one hand only and then mirror it to the other hand. Make sure you don't accidentally reverse the mirror buttons. The **Mirror L Hand Pose to R Hand** will take the pose of the **left hand** and mirror it to the **right hand**. And vice versa.
5. Once you're happy with your pose, click on **Save Hand Pose As...** and save it into your _ModWeaponFolder_. Once that's done, drag the newly created hand pose to its corresponding slot. For example the main grip should be dragged into **Mod Firearm Wrapper**'s slot **Main Grab Point**/**Hand Pose**.
6. If you're finished with all your hand posing, close the tab and this will remove the hand objects from the scene to prevent them from being saved in the prefab.

## Break-Action Helper
1. First off, add a Barrel Wrapper, a Rigidbody and a Configurable Joint to your Barrel object or just replace the Barrel on the example Break Action weapon. Set the Bullet Wrapper Prefab to the BulletPrefab created earlier. All of the settings below Should Be Set Manually will, obviously, need to be set manually. The audio clips can be left empty and the default sounds will be used in that case. The barrel positions should be set at the center of each barrel's loading position.
2. On the Mod Firearm Wrapper, under the header **Break-Action Specific**, drag the Barrel Wrapper object to the Barrel Wrapper slot and and if you have a latch, add that to the Barrel Latch Object sub-menu.
3. **Edit Barrel Options** will help you set the position of the shells/rounds in the barrel.
4. **Edit Latch Position** will help you set up the latch animation.

## Revolver Helper
Before using this, you should add a Cylinder Wrapper component to your Cylinder object and set all the values that are under the header **Required Before Using Revolver Helper**. Everything under **Should Be Set Manually** and **Free Spinning Cylinder Options** headers can be set later but it does have to be set, except the audio which will use default values if left empty. The default values should usually suffice, however with a few exceptions.
1. **Edit Cylinder Options** will help you set up everything related to the cylinder. This includes the rounds, their amount, offset and rotation in the chambers, but also the movement of the unlocked cylinder. Once you're done with editing these, click Save Cylinder Options.
2. **Edit Hammer Position** will help you set up the rotation of the hammer. Once you're done, click on **Stop Editing Hammer Position**.

## Multi-Barrel Options
1. **Multiple Barrels** toggle is required for anything that has multiple barrels.
2. **Multi Barrel Style** 
* **Sequential **- Each trigger pull fires off the next barrel in line
* **Dual-Stage Trigger** - This is only supported for two barrels, the first shot is fired off at the halfway point and the second when the trigger reaches the end
* **Gatling Style** - Used for minigun-like weapons that should have rotating barrels.
* **Simultaneous **- Each barrel is fired off at once.

## Gatling Barrel Options
1. **Rotating Barrel** - the object that should rotate upon firing
2. **Rotation Speed** - the speed at which the barrel should rotate at max speed (RPM)
3. **Rotation Axis** - the axis on which the barrel should spin
4. Audio:
* **Spin Up** - the audio clip for when the barrel is spinning up (this also governs the acceleration of the barrel's rotation)
* **Spin Loop** - the loop of the spinning barrel
* **Spin Down** - the audio clip for spinning down the barrel (also governs the deceleration of the rotation)
* **Firing Loop Audio With End** - the final shot of the firing loop with the echoes of previous shots still echoing through
* **Firing Perfect Loop** - Repeating shots to not clog up the audio engine with individual shot sounds


# Finalizing
1. For the Firearm Scriptable Object, the first thing you'll want to do is find and enter your Steam User ID. The easiest way to do this is to use [SteamIDFinder](https://www.steamidfinder.com/) and look under steamID3, the numbers after "U:1:" are what we're looking for. Please note that this is a different number from your steamID64 that's displayed in the URL of your profile. This is to help prevent other users from downloading your mods and reuploading them under their own names.

![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/e48bdb96-7d69-4a5a-92d6-5b964dfd5766)

2. Now that you've finished setting up the weapon and everything seems to be in order, drag it into the _ModWeaponFolder_ to create a prefab. Now you're ready to start bundling your mod up.
3. Select the whole folder in the asset browser and in the bottom right under the inspector, there is a menu called AssetBundle.![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/2007ba4a-acc3-484b-b979-988986248e25)
4. Click on that and select New...![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/005a68dc-18b6-479c-9634-762f25d166a9)
5. Name your mod. It is highly recommended to put a little personal touch on it, like your username. For example, name your mod something like deagleexamplemodbykubunautilus.
6. Select Assets/Build Mod AssetBundles
    
![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/818581de-09df-4806-a5a4-cc5feca5fe08)

7. It'll now build your mod Asset Bundles and place them into a folder called CreatedModBundles. You can right click on that folder and click Show in Explorer. Now create a new folder with the name of your mod, this is the name that will show up on the Upload to Steam Workshop menu in-game. Place the created mod bundle files (for example deagleexamplemod, the manifest file is not required but it won't hurt either) inside the folder. Now find your BRUTALISTICK VR directory and navigate to BRUTALISTICK VR/BrutalistickVR_Data/StreamingAssets/Mods and place the created mod folder inside. The mod files must be placed there as a folder, loose Asset Bundles will not be loaded. Before uploading it to Steam Workshop, you should add a thumbnail to that folder, either "preview.png" or "preview.jpg" (case-sensitive). Thumbnails can't be added manually from the workshop page but other screenshots can be, and the description and the name can be changed at will.
**NB!** The thumbnail cannot be over 1MB in size, otherwise it'll fail to upload the mod altogether.
8. Now the weapon should show up on your weapon wall in-game.

## Uploading to Steam Workshop
The tags will be automatically applied according to the type(s) of weapon you've created.

1. The first step is to add the launch argument "-modding" to your install.

![image](https://github.com/Kubunautilus/BrutalistickVR_ModFramework/assets/167565930/3ea301fd-7abb-47fa-8d07-f9565576fb94)

2. Now you can launch the game and in the Main Hub, there should be a new button on the Main Options menu called Enter Mod Workshop.
3. If you entered your Steam ID correctly, the mods should show up in the place where the mission menu does in the base game. It might take some time to load it in, especially if you've already uploaded a mod before.
4. If you've already uploaded a mod before, it'll show two options next to the mod, Upload as New or Upload as Update. Otherwise only the Upload as New button will be shown.
### Upload as New
Uploading as New will create a new workshop page for your item with the preview file thumbnail, with the folder name as a title and with visibility set to private. It may appear to not work at first but once it finishes uploading, it'll open the Steam Overlay to the freshly created workshop page. Once it does, you can start changing the name, description and adding screenshots. Once you're ready, you can make the workshop page public to allow others to download it. This is probably easier to do outside of your headset but the overlay exists as confirmation that the upload succeeded.
### Upload as Update
Clicking Upload as Update will then give you the next page where you can choose from your previously uploaded mods. This will update it with the new files in the mod folder and will replace the preview image if one is supplied. Once this is completed, it will open the Steam Overlay to the updated workshop page.
