# Tank
https://www.youtube.com/watch?v=RjzhcPWdSwc useful guide from chems



**Details_map:**  
R - scratchiness  
G - inverted Blue  
B - corrosion  
A - surface area to apply  

usually Blue and Alpha is used  

**GMM:**  
R - gloss  
G - metalness  
B - surface area for paint  

G tells intensity of detail_map and type of it I guess?  
Gray seems to be R  
Black is G/B  
Grayish black is A  

**AO:**  
R - some people say it's shader mask for weather  
G - ambient occlusion  
B -  no idea, but can be seen on E50M 3d style    
A - usual camo mask  

dirt mask:
AO green - density/where to apply
AO red....? I assume it means where to apply faster
Metallic - material maters, dark - nothing, white covers with snow(AO is default) on colored areas but not dark. Does not care about AO in full black or white. Same behavior with AO
Gloss - black still shows up but white not
Conclusion AO + material + snow = dirt




AO is not present in maps and hangars  

**ANM:**  
R - transparency  
G - Y normal  
B - ?  
A - X normal  

**AM:**  
RGB - color  
A in tracks - ambient occlusion    


![image](https://github.com/DenBru456/Dava-Blitz-guides-public/blob/main/wiki_images/WoT_PC/GMM_explained.png)


