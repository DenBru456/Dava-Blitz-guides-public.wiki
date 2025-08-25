## Usual textures
**Name_AM/Name**   - albedo map with baked AO + glossiness/transparency in alpha channel    
**NM**   - normal Open GL map   
**CM**   - camouflage placement map  

## PBR textures
**BC**   - base color map + transparency  
### Data textures(**R**-White   **B**-Black):  
**NM/ANM**  - normal Open GL map   (**G**-NM  Green  **A**-NM Red)  
For Blue channel game uses this formula z = sqrt(1 - x ** 2 - y ** 2)  
**MISC** - ambient occlusion      (**G**-Black   **A**-AO)  
**MASK** - camo and dirt map      (**G**-Dirt   **A**-Camo)   
**RM** - roughness and metallic map (**G**-Metallic  **A**-Roughness)  