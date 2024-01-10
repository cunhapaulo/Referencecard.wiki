## The Programming Language

## Interesting Points

### String

```python 
    myName = input()
    nameLength = len(myName) # length of a string
    print("Seu nome é " + myName + " que tem " + str(nameLength) + " caracteres."

    # str(54), int('54'), float('54.0')
```

### Operators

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

#### `if` statement

```python
# If statement
if name == 'Alice':
    print('Hi, Alice.')


# If Else statement
if name == 'Alice':
    print('Hi, Alice.')
else:
    print('Hello, stranger.')


# Elif statement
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

#### `while` statement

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

#### `for` statement (`break` and `continue` allowed)

```python

print('My name is')
for i in range(5):
    print('Jimmy Five Times (' + str(i) + ')')

for i in range(0, 10, 2):  # 0 - start; 10 - end; 2 - step
    print(i)

for i in range(5, -1, -1):
    print(i)
```



### Importing Modules

```python
import random
for i in range(5):
    print(random.randint(1, 10))
```



## Working with PDF and Word Documents

## Working with CSV Files and JSON Data

## Pattern Matching with Regular Expressions

## Reading and Writing Files

## Organizing Files

## Web Scraping

## Working with Excel Spreadsheets

