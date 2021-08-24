# Overview
Edges or mappings are directional links between nodes. They can be created in a router’s right click GUI. Pressing enter/delete will create or delete a mapping. A simple mapping has the form input->output.

# Format
Mappings have a max length of 40 characters. Inputs and outputs are separated by a ->, where inputs are on the left and outputs are on the right. Inputs and Outputs are simply a comma separated list of identifiers. Identifiers must begin with at least one character. Using an * can be used to match all identifiers beginning with one or more characters. Appending .north, .east, .south, or .west can be used to specify which face of the node/block you want to input from or output to.

## Examples
chestA,chestB->chestC,chestD  
fuelChest*->furnace*.south  
furnaceOres->oreChest  

## Mapping Settings
Each mapping can be configured via the router's right click GUI. Select a mapping to show its settings.

### Transfer Quantities 
Transfer amounts change the quantity of items, energy, and fluids being transferred per an update.

### Update Delay
A mapping can be updated every 1 to 20 ticks depending on its tier.

### Filtering
A mapping can filter items or fluids using the filter slots. Fluids will check to see what fluid is stored in slot’s item. The blacklist option only transfers items/fluids that do not match any filter slots. The whitelist option only transfers items/fluids when they match a filter slot. 
