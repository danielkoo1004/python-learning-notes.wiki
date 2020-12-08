Using classes we can unify our program and call them easier, at least in theory.

Modules are like dictionaries, you can get "Y" from "X".  
Other than that:  
1. They are python files that contain functions and variables.  
2. You can import these files.
3. you can use `.` to access the functions and variables of the module.  

For example:  
`# love.py`  
`def lovefruit():`  
    `print("I love fruit!")`  
`banana = "big banana"`  

We can import love module and access lovefruit function:  
`import love`  
`love.lovefruit()`  
`print(love.banana)`  

Compared with dictionary, you can see they are similar:  
`love['lovefruit'] # get lovefruit from dict`  
`love.lovefruit() # get lovefruit from module`  
`love.banana # variable`  

You can imagine that a module is a special dictionary that can store python coding, which is accessed via `.`. Another structure with similar functions are classes. Classes are organized series of functions and data stored in one container, which you can access via `.`.  

To create a class:  
`class MyLove(object):`  
`    def __init__(self):`  
`        self.love = "I love lots of stuff!"`  
`    def yeah(self):`  
`        print("I am Happy!")`  

Using classes, we can create more classes without contracting each other. However when importing a module, you can only have this single module.

If a class is a miny module, then there is also a concept as import, called instantiated. When a class is instantiated, you get a object of said class.

`thing = MyLove()`  
`thing.yeah()`  
`print(thing.love)`  

So what happened?  
1. python checks if the class `MyLove()` has been defined
2. python creates an empty object, which uses the functions you defined in the class
3. python checks `__init__` function, if it exists, it initates the empty object with the function
4. variable `self` represents the object created, we can set variables on it
5. It sets up variables within the object
6. python allocates the object on to the variable defined `thing`

Think about how you can get "Y" from "X" for dict, method and class.  
Check **Object oriented programing** in the web and learn more about it.


