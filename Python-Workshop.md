Way to declare a variable and initialize it: `name = value`:
* foo = 42 (int)
* foo = 42.5 (float)
* foo = "forthy two" (str)
* foo = True (bool)
* foo = None (null value)

f-string: outside of the quotes. Place expressions - variables inside curly braces. 
* my_string = f"{greeting} 1 +1 = {1 +1}"

Collection types:
* List (ordered, commas separate, square brakets)
* Tuple (ordered, commas separate, parentheses)
* Dictionary (key, value pairs, separated by colons, pairs separated by commas, curly braces)

Slicing: 
my_list = ["one", "two", "three", "four"]
* lower:upper (lower bound is inclusive, upper bound is exclusive)
* `my_list [-2:]` way to get in the last two elements.  ["three", "four"]
* `len()` will return the length of the elements. 
* `append()` method to add values at the end of the list
* `extend()` method add multiple values at the end of the list
* `remove()` remove value from the list.

* BUT you CANNOT modify TUPLES!
* You can assign multiple values to tuples: a,b,c = ("one", "two", "three")
* - : throwaway variable - the last assed varibale

DICT:
* Assign a value by key: etc..

LOOPS:
* Indexing through a collection, iterate over all the elements. The body must be indented. Indentation must be consistent! indent = 4 spaces. 

`for elements in my_list:`
      `syntax`

iterate over a dict keys:
`for key in my_dict:`
   `print(my_dict[key])`

iterate over dict key, value pairs:
`for key, value in my_dict.item():`
   `print (my_dict[key])`

return a tuple with index:
`for idx, el in enumerate(my_list):`
   `print (f"{idx +1 } - {el}")`

Conditionals: 
`If`

`If` 
`else`

`If`
`elif`
`else`

Functions:

`def my_func(param1, param2)`









