A container called "dict" in python and "hash" in other languages.

For a list, you can do the following:  
`>>> things = ['a', 'b', 'c', 'd']`  
`>>> print(things[1])`  
`b`  
`>>> things[1] = 'z'`  
`>>> print(things[1])`  
`z`  
`>>> things`  
`['a', 'z', 'c', 'd']`  

You can use numbers as the index of the list, allowing you to find the element within the list through numbers. However you can only find elements using numbers.

For a "dict", you can find an element through anything, regardless of the type:  
`>>> stuff = {'name': 'Zed', 'age': 30, 'weight': 50 + 35}`  
`>>> print(stuff['weight'])`  
`85`  
`>>> stuff['height'] = '165'`  
`>>> print(stuff['height'])`  
`165`  
`>>> stuff[3] = 'haha'`  
`>>> stuff`  
`{'name': 'Zed', 'age': 30, 'weight': 85, 'height': '165', 3: 'haha'}`  

strings and numbers can both be used as "keys" for "dict" to find an element.

In order to remove an element, you need to use "del".  
`>>> del(stuff[3])`

When to choose dict, when to use list?
1. When the search has an index such as name, address or others that can be used as a key.
2. When the stuff is not sequenced. A dict doesn't have a sequence so you need to use a list instead.
3. When you want to use a key to add or delete elements.
In otherwords, if you are using a non number key use dict, otherwise use list.

see hashmap.py for an example of making a dict method.
