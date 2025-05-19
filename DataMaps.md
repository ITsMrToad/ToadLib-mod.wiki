**Toadlib-1.3.2=<-1.21=<-NeoForge only!!!**

NeoForge allows you to create your own DataMaps, this adds functionality to datapacks.

Say you want to add new item for compostables, you just need to create a path neoforge/data_maps/item/compostables.json to do this and write there for example:
```json   
"minecraft:diamond": {
  "chance": 1.0
},
```
diamonds can now be recycled in the composter(💀). 

ToadLib adds one DataMap related to natural block burning. 
Example:

Path: toadlib/data_maps/block/flammables.json
```json
"minecraft:obsidian": {
   "encouragement": 5,
   "flammability": 20
},
```