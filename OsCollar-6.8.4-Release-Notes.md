6.8.4   Release

# Updater
* Renamed to Updater from Patch for clarity
* Use correct morse sounds UUIDs

# Global
* Revert to the last working version of the AO link
* Uniform copyright header, OC -> OsCollar terminology
* Removed FailSafe permission checks
(I won't update all boxes/bump versions just for the last two points)

# Collar
* Fix broken tempowner list entry
* g_kGroup was improperly tested against boolean TRUE instead of a group key
* Optimizations

# Remote
* Added an Updater for the Remote. This way you don't have to start
   with a new one anytime I release a new version, but can just update
   the one you have
