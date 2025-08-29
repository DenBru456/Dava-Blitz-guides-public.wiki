[Blender plugin](https://bitbucket.org/SkepticalFox/bigworld-blender-tools-wot-wowp-wows/downloads/) To open models in blender and see paths to files/get position

[Tank Exporter](https://www.mediafire.com/file/x3atajlst6oluar/Tank_Exporter_146.msi/file) just a fancy cool thing, you can try [latest](https://github.com/mikeoverbay/TankExporter) but it has bunch of issues  




[XML editor](https://github.com/mikeoverbay/XML_Editor) some wot XML's are "encoded"

[WinRar](https://www.rarlab.com/)/[7zip](https://www.7-zip.org/)/[PkgExplorer(has search option)](https://github.com/mikeoverbay/PKGexplorer) to unpack/open .pkg manually


[old wot tank exporter](https://koreanrandom.com/forum/topic/1495-wot-tank-viewer-version-1017/)

[old wot versions](https://wot.djgappa.com/)

# Finding stuff

Usually tank assets are at Wot\res\packages\vehicles_level_0X.pkg
You may also search particles.pkg for skin's and detail_map

If you still fail to find stuff then: 
1. Open any tank with blender(set plugin in addon page and then press N)
2. Go to shading and find relative paths(inside pkg) like "vehicles\...", search end of it...  
or in TE press on model info
3. Open PKG explorer and search what you need "item.extension"

# Taking assets
In TE you can just press "Extract to res_mods folder" and it will pretty much unpack all stuff, except collision local models/hangarShadowMap/Proxy(low  lods texture), usual or crashed depending how you loaded it  
You can also use export fbx without textures if you need only lod0 and everything positioned to xml  

in Blender plugin....you can just keep model and use pkg tools to export textures  
it does have use if you plan to open wot pc model's in its format

# WoT Textures explained

https://www.youtube.com/watch?v=RjzhcPWdSwc useful guide from chems

**Details_map:**  
Red - scratchiness  
Green - inverted Blue  
Blue - corrosion  
Alpha - surface area to apply  

usually Blue and Alpha is used  

**GMM:**  
Red - glossiness  
Green - metallness  
Blue - surface area for paint  

G tells intensity of detail_map and type of it I guess?  
Gray seems to be Red  
Black is Green/Blue  
Grayish black is Alpha  

**AO:**  
Red - some people say it's shader mask for weather  
Green - ambient occlusion  
Blue -  no idea, but Lesta uses it on shiny parts  
Alpha - usual camo mask  




AO is not present in maps and hangars  

**ANM:**  
Red - transparency  
Green - Y normal  
Blue - ?  
Alpha - X normal  

**AM:**  
RGB - color  
A in tracks - ambient occlusion    


![image](https://github.com/DenBru456/Dava-Blitz-guides-public/blob/main/wiki_images/WoT_PC/GMM_explained.png)


## Old WoT:

**Texture_Name:**
Color texture

**CM:** 
usual camo mask

**SM:**
Gloss?







