# Tanks
## Usual textures
**Name_AM/Name**   - albedo map with baked AO + glossiness/transparency in Alpha channel    
**NM**   - normal Open GL map   
**CM**   - camouflage placement map, stored in Alpha channel  
CM is also known as decal mask and can be turned off in some models  

## PBR textures
**BC**   - base color map + transparency 
### Data textures(**R**-White   **B**-Black):  
**NM/ANM**  - normal Open GL map   (**G**-NM  Green  **A**-NM Red)  
For Blue channel game uses this formula z = sqrt(1 - x ** 2 - y ** 2)  
**MISC** - ambient occlusion      (**G**-Emissive   **A**-AO)  
Emissive works only with flag on in model, by default it is black  
**MASK** - camo/dirt map      (**G**-Dirt   **A**-Camo)   
**RM** - roughness/metallic map (**G**-Metallic  **A**-Roughness) 

## Camouflages
Crash camo can be found in this folder  
The only difference is _BC and texture_name:  
1. They use same Linear encodings  
2. Opaque uses BC1  
3. PBR is darker  
Only common/images_pbr has NM and RM, while others have only color texture  

## Decals/Treads  
For some reason treads use same RGB and BC2 Linear, except one  


## Encodings
**BC3:**  
AM, PBR NM, MISC, MASK, RM    

**BC3 sRGB:**  
BC, tank PBR won't work without it(actually it will but colors will be off)      
[You actually can save it as linear by using photoshop level 2.02-2.09 or 2.2](https://github.com/DenBru456/Dava-Blitz-guides-public/blob/main/wiki_images/)   
![image](https://github.com/DenBru456/Dava-Blitz-guides-public/blob/main/wiki_images/BC_PBR_as_linear/Aeson_about_BC_1.webp)  

**(Lesta new)BC5u:**    
PBR NM and any Data texture, with Alpha moved to Red channel  

**(Lesta new)BC1 sRGB:**  
BaseColor without alpha    

**BC1 no alpha(size over quality):**  
Non PBR NM   
Opaque color textures outside Tank type  
Any Data texture, with Alpha moved to Red channel  


**L8/A8:**  
CM 
A8 is usually in legendary camos but works on any CM 




## Extensions
DDS - main one and with suffix .dx11 highest priority    
PNG, TGA - higher priority over dds without .dx11 suffix    
PVR - for pc any texture as dds would do stuff same   
 
# Tools
**Non PS way:**
1. Nvidia Texture Tools to open any .dds texture and save as .tga (works on any device)
2. Any software capable of channel RGBA editing for comfort
3. Paint.NET for saving textures as BC3 Linear/sRGB.  
Note: you can use NVTT for Linear encoding, especially BC1 for Data textures (move alpha to red channel)  

**PS way:**
1. NVTT plugin to open/save stuff(linear only) + Intel plugin for saving as BC3 sRGB  
Note: Don't try BC1 from Intel plugin, it's horrible
2. If you don't wanna use Intel plugin, then use Paint.Net for BC3 sRGB

**How to open .pvr:**
PVRTexTool

[Android textures](https://github.com/DenBru456/Blitz_Android_textures)

