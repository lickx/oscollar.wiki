These are the improvements and differences with OpenCollar you will notice as a user

# General
* Ignore NPC avatars. We might release a collar tailored for NPC's some day..

# Relay
* We ship with the legacy relay which supports smartstrip; the newer, simplified relay can also be used.
* While solid, the relays might be less fast than the SL equivalents because we had to revert certain LSL optimizations that are not supported in OpenSim

# Settings
* Settings [[can be saved|Save-Settings]] through the menu in the Collar as well as in the Remote. This does require region owners to modify osslEnable.ini: allow_osMakeNotecard = true
* The resize function works well (even in OpenSim 0.8), but different than the resizer in OpenCollar

# Outfits
* Allow use of smartstrip in outfits, at the expense of being able to categorize outfits
* Drag and drop outfits from the viewer 'My Outfits' will continue to work also
* In addition to RLVa, also allow RLV viewers to use outfits. Because of this feature, "#RLV/.outfits" had to be renamed to "#RLV/outfits" and "#RLV/.outfits/.core" moved to "#RLV/core". This means they are not invisible.

# All menus
* Abandon clickable links (introduced in viewer 2 and 3) in the menus to reduce visual clutter since we have a lot of v1-like viewer users

# About menu
* We show 'Hypergrid' for origin, if the origin is from a foreign grid

# Legacy apps
* The camera app only works in OpenSim 0.9 because OpenSim 0.8 has an incomplete JSON implementation

[Click here](https://github.com/VirtualDisgrace/opencollar/compare/master...lickx:master) for a full diff between upstream VirtualDisgrace and OsCollar