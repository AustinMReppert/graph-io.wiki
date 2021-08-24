# Overview
Graphs are nodes/vertices and edges/connections between nodes. Graphs are created using routers.

# Tiers
Routers come in basic, advanced, elite, and ultimate tiers. Higher tier routers can store more identifiers, hold more mappings, and transfer more in less time.

## Invalid Mappings
If any of a router’s mappings are invalid, the entire router will be unable to function.

# Transfer costs
Each item, forge energy, and milliliter transferred requires some amount of energy. Items and fluids used the energy stored in the router. Energy transfers take some percentage of the energy transferred and do not use the router’s energy.  Transferring small amounts of energy may be inefficient. These values may be changed from within the Graph IO sever config.  

# Router Updates
Routers will input energy every 1 to 20 ticks depending on its tier.  
A router's mappings update asynchronouse of the router

## Router Settings

## Redstone Mode
Controls whether the router’s mappings will be updated.
### Ignored
The router will update its mappings regardless.

### Active
The router will only update its mappings if there is a redstone signal.

### Ignored
The router will only update its mappings if there is not a redstone signal.

# Router Updates
Routers will input energy every 1 to 20 ticks depending on their tier.  
A router tells its mappings to update. However, mappings update based off their own update settings.
