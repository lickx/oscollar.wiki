General
* This brings OsCollar up to date with Peanut. Only OpenSim 0.9 and higher will be supported from now on, while 6.x will keep receiving maintenance updates for users of obsolete OpenSim versions.

Device/Collar
* Height scalar animations and notecard are obsolete now. They should not be included anymore in new devices
* Petting has replaced the dated couples animations
* Crawling has replaced the old antislide, making for more fun roleplay. This works in conjunction with the OsCollar AO
* RLV outfits now work the same as Peanut; Marine's standard RLV is also supported (they will use #RLV/Outfits/basics instead of #RLV/Outfits/.basics)
* Builders can now choose oc_looks over oc_themes for different ways of customization
* Builders can choose to not allow updating their creations scriptset by leaving out the oc_update script
* You can now park your partner leashed to a balloon using &lt;prefix&gt;park (thank you Aaack!)
* Tons of other small fixes and improvements
* Vanilla mode is enabled by default now; this makes the wearer always Owner until they assign another owner AND disable vanilla in the settings

Remote
* A seperate OsGrid version of the Remote will be included that can show the sub/pet profile picture directly without having to insert profile textures
* Auto saving the settings notecard has been disabled because it can throw OSSL errors in regions that don't allow saving notecards. You can still add people manually to the notecard.

AO / ZHao
* The Zhao AO is obsolete now, please switch to using the much more optimized AO
* Make AO buttons much more responsive
* Check if worn before requesting anim perms (and RLV lock)
* Comes with an updater now to update your existing Oscollar AO 6.x or higher
* Worked around an OpenSim bug about sitting (on furniture, poseball etc) while wearing the AO. The bug is complicated and has to be Mantis'ed.