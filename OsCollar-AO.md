# About
This is a modern server-side AO that has full support for OsCollar devices. Whenever an animation is played through the collar, the AO will auto-suspend; and will resume again once a collar pose is stopped. This also works well with the new Crawl option in OsCollar 7 (that replaced the old antislide).

There is also an old version based on Zhao available called the OsCollar Zhao AO. Contrary to the modern AO, the older AO also works on OpenSim 0.8 but antislide/crawl will not be perfect as is with the modern AO.

# Using classical Zhao AO's instead
This is possible too, look for the 'oc_accesory_alink' (sometimes also known as .aolink) script in the OsCollar Resources Pack available at Kinky Hub. This script is to be dropped into an existing Zhao AO and will then make the AO work together with OsCollar.

# A word about builtin viewer AO's
Many people use the viewer builtin AO's because of an [OpenSim bug that no one cares to see fixed](http://opensimulator.org/mantis/view.php?id=8366). The builtin viewer AO (at least in the case of Firestorm) will NOT work properly with OsCollar or OpenCollar devices because for those functions Firestorm relies on an attached object known as the 'bridge'; which is NOT available or supported in OpenSim. I actually have tried hacking a working bridge (that doesn't auto-detach) but the script requires to know the bridge folder UUID which can not be looked up scriptwise (but can when you look at Firestorm.log).