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

## Encodings
**BC3 linear:**  
AM, NM, NM/ANM, MISC, MASK, RM, CM(optional)  

**BC3 sRGB:**  
BC  

**BC1 no alpha(size over quality):**  
Non PBR NM
Any BC3 linear Data texture, with Alpha moved to Red channel 

**L8/A8 .pvr:**  
CM 
A8 is usually in legendary camos but works on any CM  

# Other Tanks folder stuff 

# Camouflages
Crash camo can be found here
The only difference is _BC and texture_name:  
1. They use same Linear encodings  
2. Opaque uses BC1  
3. PBR is darker  
Also I noticed that only common/images_pbr has NM and RM, while others have only color texture  


## Tanks/Common(Decals/Treads)  
Just color textures, most treads using BC2 Linear with same RGB  

## Crash 
Nothing special, just turret ring for destroyed tank  


 
## Tools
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

