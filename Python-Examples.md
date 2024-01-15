## Python language
- [Definitions of Python Language](https://github.com/cunhapaulo/ReferenceCard/wiki/Python)

# Lists:

```python
import os
from pprint import pprint

def main():
    
    os.system("cls")
    
    my_dict = {"Paulo" : {'a','b','c'}, "Mara" : {'d','e','f'}, "Familia" : {'Paulo','Mara','Gabriel', 'Felipe'}}
    
    print("my_dict")
    print(my_dict)
    print("\n")
    # RESULT:
    #
    # my_dict
    # {'Paulo': {'b', 'a', 'c'}, 'Mara': {'d', 'f', 'e'}, 'Familia': {'Felipe', 'Gabriel', 'Paulo', 'Mara'}}
    
    keys = my_dict.keys()
    print("my_dict.keys()")
    print(keys)
    print("\n")
    # RESULT:
    #
    # my_dict.keys()
    # dict_keys(['Paulo', 'Mara', 'Familia'])
    
    values = my_dict.values()
    print("my_dict.values()")
    print(values)
    print("\n")
    # RESULT:
    #
    # my_dict.values()
    # dict_values([{'b', 'a', 'c'}, {'d', 'f', 'e'}, {'Felipe', 'Gabriel', 'Paulo', 'Mara'}])
    
    items = my_dict.items()
    print("my_dict.items()")
    print(items)
    print("\n")
    # RESULT:
    #
    # my_dict.items()
    # dict_items([('Paulo', {'b', 'a', 'c'}), ('Mara', {'d', 'f', 'e'}), ('Familia', {'Felipe', 'Gabriel', 'Paulo', 'Mara'})])
    
    print("Individual items (tuples):")
    for v in items:
        print(v)
    print("\n")
    # RESULT:
    #
    # Individual items (tuples):
    # ('Paulo', {'b', 'c', 'a'})
    # ('Mara', {'d', 'e', 'f'})
    # ('Familia', {'Felipe', 'Gabriel', 'Paulo', 'Mara'})
    
    print("Individual elements in the items (tuples):")
    for v in items:
        name, letter = v
        print(name)
        print(letter)
    print("\n")
    # RESULT:
    #
    # Individual elements in the items (tuples):
    # Paulo
    # {'b', 'c', 'a'}
    # Mara
    # {'d', 'e', 'f'}
    # Familia
    # {'Felipe', 'Gabriel', 'Paulo', 'Mara'}

    print("Individual elements in the list of items:")
    for n in items:
        name, letter = n # tuple dissociation
        print(name)
        for l in letter:
            print(l)
        print("")
    # RESULT:
    #
    # Individual elements in the list of items:
    # Paulo
    # b
    # c
    # a
    #
    # Mara
    # d
    # e
    # f        
    #
    # Familia
    # Felipe
    # Gabriel
    # Paulo
    # Mara
        

if __name__ == "__main__":
    # calls the main function
    main()

```