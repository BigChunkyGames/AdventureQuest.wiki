Vocab: 

Mutable - can be changed
Immunatable - cant
Tuple - immutable list (pretty much), surrounded by () and any data type
Key - keyword in dictionary
Value - what a key points to

Lists: data type like arrays in java except they can change length

listName = ["pangolin", "cassowary", "sloth", ];
listName[0] //return first index
listName.index("input") //return index containing input (int, string, etc)
len(listName) //returns length
listName.append("add") //add to end of list
listName.remove("string") //remove that value
listName.insert(1, "content") //add "content" to index 1, push all higher indexes up one index
listName[0:2] //return split list of first and second item.
	from the first index (0) and end before 3rd index (2) creating a list of indexes 1 and 2
for i in listName: //enhanced for loop
listName.sort() //sorts the fucking list

Dictonary: holds keys to values, like a group of variables

dicName = {'Puffin' : 104, 'Sloth' : 105, 'Burmese Python' : 106}
dicName['add'] //add add to dictionary
dicName ['Sloth'] //return 105
dicName ['example'] = 4.7 //create key 'example' with value 4.7 in dicName
del dicName ['Unicorn'] //delete this key value pair
dicName.items() //return formatted list of tuples like [('e', True), ('d', 56), ('f', 'f')]
for i in dicName: //print dictionary nicely in no order
    print i, " ", dicName[i]
dicName.keys() //return array of keys
dicName.values() //return array of values

Strings: array of chars

stringName[:3] //return first 3 chars from string
stringName[2:4] //return 3rd char to 4th char




















