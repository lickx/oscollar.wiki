OpenSim bugs that affect the Device:

* [Issue #60: Access to the shared #RLV folder is not possible while on a foreign grid if your homegrid has 'My Suitcase' enabled](https://github.com/lickx/oscollar/issues/60)
* [0008366: Attached scripts lose all state on first hypergrid jump](http://opensimulator.org/mantis/view.php?id=8366)
* [0008356: llMoveToTarget throws exception when avi is seated](http://opensimulator.org/mantis/view.php?id=8356). Patch available in oscollar repo and Mantis.
* [0008250: llMoveToTarget() in attachment plays 'landing' anim when on a prim floor](http://opensimulator.org/mantis/view.php?id=8250). Patch available in oscollar repo.

OpenSim bugs that affect the Updater:
* [0007391: Messages sent with llRegionSayTo are only received by one listening script per prim (object?)](http://opensimulator.org/mantis/view.php?id=7391). We work around this by using llRegionSay instead.

OpenSim bugs that affect the AO and Remote:
* [0008366: Attached scripts lose all state on first hypergrid jump](http://opensimulator.org/mantis/view.php?id=8366)

OpenSim bugs that affect RLVa usage:
* [0006311: llGiveInventoryList no longer functions as expected.](http://opensimulator.org/mantis/view.php?id=6311). Note that it does work with plain (Marine's) RLV, just not RLVa viewers.