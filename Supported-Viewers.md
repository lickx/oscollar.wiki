# General
For all OsCollar stuff, any modern viewer with an up-to-date RLV or RLVa implementation will work. I test stuff on Firestorm (for RLVa) and Cool VL Viewer (for RLV).

# RLV Traps
Because of a bug in OpenSim concerning llGiveInventoryList and RLVa, any traps that expect to be able to give and then force-wear items from the shared #RLV folder will not work correctly in RLVa viewers such as Firestorm or Singularity. I can only advise 'standard' RLV viewers in this case. Cool VL Viewer is at this time the only actively maintained OpenSim viewer that uses RLV. There is an active fork of Kokua viewer for Apple computers as well that uses RLV.