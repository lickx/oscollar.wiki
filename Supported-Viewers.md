# General
For all OsCollar stuff, any modern viewer with an up-to-date RLV or RLVa implementation will work. I test stuff on Firestorm (for RLVa) and Cool VL Viewer (for RLV).

# RLV Traps
Because of a [bug in OpenSim concerning llGiveInventoryList and RLVa](http://opensimulator.org/mantis/view.php?id=6311), any traps that expect to be able to give and then force-wear items from the shared #RLV folder will not work correctly in RLVa viewers such as Firestorm or Singularity. So for the most hardcore RLV users I can only advise 'standard' RLV viewers such as [Cool VL Viewer](http://sldev.free.fr/) or [Kokua-OS](https://sourceforge.net/projects/kokua.team-purple.p/files/Kokua-OS/).

# Grids using 'My Suitcase'
Residents from such grids will not be able to use the #RLV folder while abroad on another grid, because the suitcase implementation in OpenSim didn't take into account that #RLV should always remain accessible since it IS a shared folder to begin with. Creating a #RLV folder within 'My Suitcase' will not help, your only recourse is to sign up for a grid that doesn't use the suitcase.