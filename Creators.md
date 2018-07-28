# Customization
## Set a device name other than 'OsCollar'
&lt;prefix&gt; device name Cyber Ring  
In the .settings notecard:  
GLOBAL=DeviceName\~Cyber Ring  

## Custom particle texture for the leash
In the .settings notecard:  
PARTICLE=C_Texture\~GoldChain\~ParticleMode\~Classic  
Be sure to include the 'GoldChain' texture in the collar  

## Hide a LED completely
Set texture to 'Default Transparent Texture'  
Description field: LEDNAME\~notexture\~nocolor\~nohide\~noshiny\~noglow  

## Use the classical 'Looks' menu instead of 'Themes' for recoloring etc:
In the .settings notecard:  
INTERN=looks~1

# Optional feature prims are to be named in their object descriptions:
## Bell  
## FloatText  
## leashpoint  
## OpenLock and ClosedLock  
Whichever lock is inactive gets alpha'd out

## Adding custom bell sounds
Drop in sounds prefixed with bell_ in the rootprim inventory