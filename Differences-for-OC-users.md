These are the improvements and differences with OpenCollar you will notice as a user

# General
* Ignore NPC avatars. We might release a collar tailored for NPC's some day..

# Relay
* We ship with the legacy relay which supports smartstrip; the newer, simplified relay can also be used.
* While solid, the relays might be less fast than the SL equivalents because we had to revert certain LSL optimizations that are not supported in OpenSim

# Remote
* There is no uniform way of looking up avatar photos for the sub selection button, so we allow dropping in a photo of subs in the remote (named the same as their avatar name)
* There will be an OsGrid version too that does have the ability to automatically show avatar profile photos

# Collar
* Settings [[can be saved|Save-Settings]] through the menu in the Collar
* The resize function works well (even in OpenSim 0.8), but different than the resizer in OpenCollar

# Outfits
* Allow use of smartstrip in outfits, at the expense of being able to categorize outfits
* Drag and drop outfits from the viewer folder 'My Outfits' will continue to work too
* In addition to RLVa, also allow RLV viewers to use outfits. Because of this feature, we had to rename "#RLV/.outfits" to "#RLV/outfits" and relocate "#RLV/.outfits/.core" to "#RLV/core". This means they are no longer invisible. (In the new version these are respectively "#RLV/outfits" and "#RLV/outfits/basics")

# All menus
* Abandon clickable links (introduced in viewer 2 and 3) in the menus to reduce visual clutter since we have a lot of v1-like viewer users that don't support links (or only for the secondlife.com subdomain)

# Legacy apps
* The camera app only works in OpenSim 0.9 because OpenSim 0.8 has an incomplete JSON implementation
