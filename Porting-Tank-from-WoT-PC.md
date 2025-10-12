[Blender plugin](https://bitbucket.org/SkepticalFox/bigworld-blender-tools-wot-wowp-wows/downloads/) To open models in blender and see paths to files/get position

[Tank Exporter](https://tnmshouse.com/tankexporter/) just a fancy cool thing, you can try [latest](https://github.com/mikeoverbay/TankExporter) but it has bunch of issues  




[XML editor](https://github.com/mikeoverbay/XML_Editor) some wot XML's are "encoded"

[WinRar](https://www.rarlab.com/)/[7zip](https://www.7-zip.org/)/[PkgExplorer(has search option)](https://github.com/mikeoverbay/PKGexplorer) to unpack/open .pkg manually


[old wot tank exporter](https://koreanrandom.com/forum/topic/1495-wot-tank-viewer-version-1017/)

[old wot versions](https://wot.djgappa.com/)

# Finding stuff

Usually tank assets are at **Wot\res\packages:**
 + vehicles_level_0X.pkg - most of the tank 3d stuff   
 + particles.pkg - 3d style part and details_map  
 + shared_content.pkg - tracks  

If you still fail to find stuff then: 
1. Open any tank with blender(set plugin in addon page and then press N)
2. Go to shading and find relative paths(inside pkg) like "vehicles\...", search end of it...  
**or** in TE press on model info **or** show log file  
3. Open PKG explorer and search what you need "item.extension"

# Taking assets
## TE:  
"**Extract to res_mods folder**" and it will pretty much unpack all of usual or crashed, **except:**  
+ particles.pkg content   
+ collision models  
+ _hangarShadowMap  
+ _guns_ID  
+ _proxy   

You can also use "**Export FBX**" without textures if you need only lod0 with everything positioned  

## Blender plugin:  
Keep model and use pkg tools to export textures  
it does have use if you plan to open wot pc model's in its format


# Start

## Rename materials  
tracks   
HUGE note: better name track something like Name_track_mtr or track_ - for some reason only this makes 4 tracked(usual + emergency) vehicles have working
Example: Name_track_ or track_Name or just track_  
tracks   
chassis  
hull  
turret  
gun  

other materials:  
equipment  
net  
etc

"Blender File" tab > remap users or Selection > Ctrl L > Link Materials or remap it in material properties   

Or put everything, except tracks into one texture(but skins are in other of course) and align UVs, for Android's "Plug and Play",  
there won't be performance difference, also max resolution that blitz supports is 8k  


## Preparing objects/meshes   
Select > Tab > Z Wireframe > select pieces > Ctrl L > P >  
Selection or Material(for equipment or net)  

1. Separate gun from mask  
This is optional if you plan to use mask slice  

2. Separate detailed parts from main one, faces should be "closed" mostly  
Usually it's a thing for hull, turret and gun mask  
You can merge equipment or net that have its own material with "detailed"  ones  

This is optional step but with it you have ability to:  
1. Make those detailed things transparent  
2. Or use one base for two skins  
3. Less chances for RE to crash
Note: It seems that RE cannot handle more than 35-40k vertices for single object  

3. Delete uv2 from tracks, this is bug   

4. Separate from wheels "suspension"  

5. Separate wheels one by one in row (top wheels are in same row as bottom ones),    
staring from front wheel  
You can select both wheel sets, press "/' and do it for both at the same time   

Note: for lod 1 and rest, just keep wheel sets with suspension parts as it is  

   
 


## Rename object to blitz ones  
You can try looking for them in XML, but usual set up is [this](https://github.com/DenBru456/Dava-Blitz-guides-public/wiki/Models)  
You can use Ctrl + F2 for this, especially useful on wheels  


## Custom lods
1. Copy collection  
2. Remap material users in "Blender File" tab     
OR just Duplicate it   
3. Merge wheels to L and R chassis_chassis  
 
4. Now add Decimate > 0.675 > Select rest > Ctrl L > Copy Modifiers > Ctrl A > Visual Geometry to Mesh  
For detailed stuff use 0.4 - 0.6 value or maybe set angle to 15-50   
For chassis_chassis use angle 10-15 for lod1 and 15-20 for lod2   
5. Repeat for lod2 but copy/duplicate stuff from lod1  
6. Ctrl F2  0.001 to 1 or 1.001 to 2  

Basically play with it - some stuff can look better with collapse angle, some with planar even at 50. on tank basic with nets, usual 0.675 and 0.6 is enough mostly  

I mostly use planar in decimate for lod1 and collapse for lod2  
For nets and even tracks I use planar and weld  













