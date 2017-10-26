These are the improvements and differences with OpenCollar you will notice as a user

# General
* Ignore NPC avatars. We might release a collar tailored for NPC's some day..

# Relay
* The relay has smartstrip re-introduced as an option
* While solid, it might be less fast than the SL equivalent because we had to work around OpenSim's LSL limitations

# Settings
* Settings can be saved through the menu in the Collar as well as in the Remote. This does require region owners to modify osslEnable.ini: osMakeNotecard = true

# Outfits
* Allow use of smartstrip in outfits, at the expense of being able to categorize outfits
* Drag and drop outfits from the viewer 'My Outfits' will continue to work also
* In addition to RLVa, also allow RLV viewers. For this to work, "#RLV/.outfits" had to be renamed to "#RLV/outfits" and instead of "#RLV/.outfits/.core" we use "#RLV/core"; this means these folders are no longer invisible.

# Settings
* The resize function works well (even in OpenSim 0.8), but different than the resizer in OpenCollar

# Main menu
* No 'personal quote' is implemented yet that was introduced in OC 6.6.0

# All menus
* Abandon clickable links in the menus to reduce visual clutter since we have a lot of v1 viewer users

# About menu
* We show 'Hypergrid' for origin, if the origin is from a foreign grid

# Legacy apps
* The camera app only works in OpenSim 0.9 because OpenSim 0.8 has an incomplete JSON implementation