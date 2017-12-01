# bin/config-include/osslEnable.ini
Make sure your threatlevel is set to VeryLow or higher:  
  
OSFunctionThreatLevel = Low  
  
Make sure the following settings are set to true:  
  
AllowOSFunctions = true  
Allow_osMakeNotecard = true  

# Fix jumping/flying of the sub when leashed (and other products using llMoveToTarget in their scripts)
This is a problem within OpenSim code that can be fixed by applying the patch in [opensim-patches](https://github.com/lickx/opencollar-os/tree/master/opensim-patches/MoveToTarget).