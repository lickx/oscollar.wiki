These are the improvements and differences with OpenCollar you will notice as a user

# General
* Ignore NPC avatars. We might release a collar tailored for NPC's some day..

# Relay
* We ship with the legacy relay which supports smartstrip; the newer, simplified relay can also be used.
* While solid, the relays might be less fast than the SL equivalents because we had to revert certain LSL optimizations that are not supported in OpenSim

# Remote
* Settings [[can be saved|Save-Settings]] in the Remote
* There is no uniform way of looking up avatar photos for the sub selection button, so we allow dropping in a photo of subs in the remote (named the same as their avatar name)

# Collar
* Settings [[can be saved|Save-Settings]] through the menu in the Collar
* The resize function works well (even in OpenSim 0.8), but different than the resizer in OpenCollar

# Outfits
* Allow use of smartstrip in outfits, at the expense of being able to categorize outfits
* Drag and drop outfits from the viewer folder 'My Outfits' will continue to work too
* In addition to RLVa, also allow RLV viewers to use outfits. Because of this feature, we had to rename "#RLV/.outfits" to "#RLV/outfits" and relocate "#RLV/.outfits/.core" to "#RLV/core". This means they are no longer invisible.

# All menus
* Abandon clickable links (introduced in viewer 2 and 3) in the menus to reduce visual clutter since we have a lot of v1-like viewer users

# About menu
* We show 'Hypergrid' for origin, if the origin is from a foreign grid

# Legacy apps
* The camera app only works in OpenSim 0.9 because OpenSim 0.8 has an incomplete JSON implementation

# OpenSim bugs (not OsCollar bugs)
* [[Issue #60|https://github.com/lickx/oscollar/issues/60]] Access to the shared #RLV folder is not possible on a foreign grid if your homegrid has 'My Suitcase' enabled. For example OsGrid users don't experience this, but Kitely users do.
* [[Mantis 6311|http://opensimulator.org/mantis/view.php?id=6311]] Giving a folder scriptwise to the target avi's #RLV folder works incorrectly if the target avi uses RLVa (Firestorm, Singularity and others). With Marine's RLV implementation it does work correctly (Cool VL Viewer, Kokua and others)
* [[Mantis 8250|http://opensimulator.org/mantis/view.php?id=8250]] llMoveToTarget() (used by the leash) makes the target avi jump/fly. This behaviour can only be corrected by patching OpenSim (see opensim-patches folder).
* [[Issue #6|https://github.com/lickx/opensim/issues/6]] llMoveToTarget should not execute in attachment when avi is seated. A patch for this is in the opensim-patches folder.