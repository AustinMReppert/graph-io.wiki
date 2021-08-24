# Overview
Edges or mappings are directional links between nodes. They can be created in a router’s right click GUI. Pressing enter/delete will create or delete a mapping. A simple mapping has the form input->output.
# Format
Mappings have a max length of 40 characters. Inputs and outputs are separated by a ->, where inputs are on the left and outputs are on the right. Inputs and Outputs are simply a comma separated list of identifiers. Identifiers must begin with at least one character. Using an * can be used to match all identifiers beginning with one or more characters. Appending .north, .east, .south, or .west can be used to specify which face of the node/block you want to input from or output to.
## Examples
chestA,chestB->chestC,chestD  
fuelChest*->furnace*.south  
furnaceOres->oreChest  
