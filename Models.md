hull_lod0  
hull_nc_lod0  
turret_01_lod0  
turret_01_nc_lod0
gun_01_lod0  
gun_01_mask_lod0    
chassis_chassis_L_lod0  
chassis_chassis_L_lod0    
chassis_track_L_lod0  
chassis_track_R_lod0  
chassis_track_crash_L_lod0  
chassis_track_crash_R_lod0  
chassis_wheel_L_01 (and other numbers)  
chassis_wheel_R_01 (and other numbers)  


**_nc or anything other** - usually detailed parts of parent,  
can be transparent in sniper with special DecorComponent   
**_crash** - for damaged and destroyed tracks, idk how to use it for other parts   
**hull** - obvious  
**turret_01** - turret with id I guess from XML  
**gun_01** - obvious but one thing, mask can be separated with MaskSlice enabled in yaml  
**gun_01_mask** - gun mask, with it MaskSlice can be turned off  

chassis:  
**chassis** - wheels id I guess?  
lod 0 is empty but you can add stuff as static suspensions parts   
while lod1 and 2 are wheels for low devices I think   
**track** - obvious  
**wheel** - dynamic wheels? anyway they have only lod0  
usually number id goes from front wheel to rear in X axis     



