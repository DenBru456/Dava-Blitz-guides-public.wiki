[Blender plugin](https://bitbucket.org/SkepticalFox/bigworld-blender-tools-wot-wowp-wows/downloads/) To open models in blender and see paths to files/get position

[Tank Exporter](https://www.mediafire.com/file/x3atajlst6oluar/Tank_Exporter_146.msi/file) just a fancy cool thing, you can try [latest](https://github.com/mikeoverbay/TankExporter) but it has bunch of issues  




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








