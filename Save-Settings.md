OpenSim is plagued by loss of script state. This can happen in various situations:

* Local sim crossing
* Local teleport
* Hypergrid teleport at the 2nd jump
* Relogging into a different sim

We made it so settings can not only be printed, but also saved to the .settings card, so we have some way of restoring the settings when script state loss happens.

On a default OpenSim configuration, this will only work if you are the region owner or a region manager. To enable this functionality for any user visiting the region, look into "config-include/osslEnable.ini" for:

  Allow_osMakeNotecard =            ${XEngine|osslParcelO}ESTATE_MANAGER,ESTATE_OWNER

Change this to read:

  Allow_osMakeNotecard =            true

Should this not be possible (ie. grid policy), then your only recourse is the old method:

* Press "Print" in the Settings dialog to get a printout of your settings in local chat
* Type *\<prefix\>show storage* to make the storage prim appear
* Open the .settings notecard within the storage prim, or create a new one if needed
* Copy & paste the printed settings from local chat into the .settings notecard and save
* Hide the storage prim again with *\<prefix\>hide storage*
