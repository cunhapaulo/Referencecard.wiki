## The Programming Language

### Strings:

```python 
    myName = input()
    nameLength = len(myName) # length of a string
    print("Seu nome é " + myName + " que tem " + str(nameLength) + " caracteres."

    # str(54), int('54'), float('54.0')
```

### Operators:

| Op | Description |
|:--:|:----------- |
|==| equal to |
|!=| not equal to |
| < | lower than |
| > | greater than |
| <=| lower or equal to |
| >=| greater or equal to |
| True | true |
| False | false |
| not | not |
| and | and |
| or | or |

### Flow control statements

#### `if` statement:

```python
# If statement
if name == 'Alice':
    print('Hi, Alice.')


# If Else statement:
if name == 'Alice':
    print('Hi, Alice.')
else:
    print('Hello, stranger.')


# Elif statement:
if name == 'Alice':
    print('Hi, Alice.')
elif age < 12:
    print('You are not Alice, kiddo.')
elif age > 100:
    print('You are not Alice, grannie.')
elif age > 2000:
    print('Unlike you, Alice is not an undead, immortal vampire.')
else:
    print('You are neither Alice nor a little kid.')
``` 

#### `while` statement:

```python
# While loop statement
while True:
    print("Please, type you name.")
    name = input()
    if name != "Billy":
        continue
    print(Welcome back, Billy. Type your password")
    password = input()
    if password == "swordfish":
        break
print("Access granted.")

```

```python
name = ''
while not name:
    print('Enter your name:')
    name = input()
print('How many guests will you have?')
numOfGuests = int(input())
if numOfGuests:
    print('Be sure to have enough room for all your guests.')
print('Done')
```

#### `for` statement: 
**Observation**: `break` and `continue` allowed.

```python

print('My name is')
for i in range(5):
    print('Jimmy Five Times (' + str(i) + ')')

for i in range(0, 10, 2):  # 0 - start; 10 - end; 2 - step
    print(i)

for i in range(5, -1, -1):
    print(i)
```


### Importing Modules:

```python
import random, sys, os, math

for i in range(5):
    print(random.randint(1, 10))
```

### Ending a Program Early with the `sys.exit()` Function:

```python
import sys

while True:
    print('Type exit to exit.')
    response = input()
    if response == 'exit':
        sys.exit()
    print('You typed ' + response + '.')
```

### A small program

```python

# This is a guess the number game.

import random

secretNumber = random.randint(1, 20)
print('I am thinking of a number between 1 and 20.')

# Ask the player to guess 6 times.
for guessesTaken in range(1, 7):
    print('Take a guess.')
    guess = int(input())

    if guess < secretNumber:
        print('Your guess is too low.')
    elif guess > secretNumber:
        print('Your guess is too high.')
    else:
        break # This condition is the correct guess!

if guess == secretNumber:
    print('Good job! You guessed my number in ' + str(guessesTaken) + 'guesses!')
else:
    print('Nope. The number I was thinking of was ' + str(secretNumber))
```

### Exception handling:

```python
import time, sys

indent = 0 # How many spaces to indent.
indentIncreasing = True # Whether the indentation is increasing or not.

try:
    while True: # The main program loop.
        print(' ' * indent, end='')
        print('********')
        time.sleep(0.1) # Pause for 1/10 of a second.
        
        if indentIncreasing:
            # Increase the number of spaces:
            indent = indent + 1
            if indent == 10:
                # Change direction:
                indentIncreasing = False
        else:
            # Decrease the number of spaces:
            indent = indent - 1
            if indent == 0:
                # Change direction:
                indentIncreasing = True

except KeyboardInterrupt:
    sys.exit()
```

## List Data Type

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/15fbe08c-7a1a-4dec-9724-890590b5b898)

- Python will give you an `IndexError` error message if you use an index that exceeds the number of values in your list value.

### Getting a List from Another List with Slices:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/68ae06e8-76a5-4f98-9b51-3243341315bb)

- Getting a List’s Length with the `len()` Function
- List Concatenation and List Replication with `+`
- Removing Values from Lists with `del` Statements
```python
    >>> spam = ['cat', 'bat', 'rat', 'elephant']
    >>> del spam[2]
    >>> spam
    ['cat', 'bat', 'elephant']
    >>> del spam[2]
    >>> spam
    ['cat', 'bat']
``` 
- Program
```python
catNames = []

while True:
    print('Enter the name of cat ' + str(len(catNames) + 1) +
          ' (Or enter nothing to stop.):')
    name = input()
    if name == '':
        break
    catNames = catNames + [name] # list concatenation
    
print('The cat names are:')
for name in catNames:
    print(' ' + name)
```

- The `in` and `not in` Operators
```python
    myPets = ['Zophie', 'Pooka', 'Fat-tail']
    print('Enter a pet name:')
    name = input()
    if name not in myPets:
        print('I do not have a pet named ' + name)
    else:
        print(name + ' is my pet.')
```

- The Multiple Assignment Trick
```python
    >>> cat = ['fat', 'gray', 'loud']
    >>> size, color, disposition = cat
```

- Using the `enumerate()` Function with Lists

```
>>> supplies = ['pens', 'staplers', 'flamethrowers', 'binders']
>>> for index, item in enumerate(supplies):
... print('Index ' + str(index) + ' in supplies is: ' + item)
Index 0 in supplies is: pens
Index 1 in supplies is: staplers
Index 2 in supplies is: flamethrowers
Index 3 in supplies is: binders
```
Instead of using the range(len(someList)) technique with a for loop to obtain
the integer index of the items in the list, you can call the enumerate() function
instead. On each iteration of the loop, enumerate() will return two
values: the index of the item in the list, and the item in the list itself.

- Using the `random.choice()` and `random.shuffle()` Functions with Lists

```python
>>> import random
>>> pets = ['Dog', 'Cat', 'Moose']
>>> random.choice(pets)
'Dog'
>>> random.choice(pets)
'Cat'
>>> random.choice(pets)
'Cat'

------------------------------------------------------

>>> import random
>>> people = ['Alice', 'Bob', 'Carol', 'David']
>>> random.shuffle(people)
>>> people
['Carol', 'David', 'Alice', 'Bob']
>>> random.shuffle(people)
>>> people
['Alice', 'David', 'Bob', 'Carol']
```

## Working with PDF and Word Documents

## Working with CSV Files and JSON Data

## Pattern Matching with Regular Expressions

## Reading and Writing Files

## Organizing Files

## Web Scraping

## Working with Excel Spreadsheets

