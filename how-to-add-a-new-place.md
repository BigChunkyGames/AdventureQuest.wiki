* make newplace.py in places folder
* make sure there is a t in the right coordinates of INITIAL_MAP in map.py. t is for town but can be any interesting place
* in initializeTileAttributes() in map.py
    * add a description for those coordinates
    * add a place function lambda for those coordinates ie. lambda player: newplace(player)
* import places.newplace.py in map.py