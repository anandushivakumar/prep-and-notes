# Lists

## Definition

- Ordered and mutable collections of items
- Can contain different data types

## Creating Lists

```python
empty_list = []
names = ["A", "B", "C", 1, 2, 3]
```

---

## Accessing List Items

```python
fruits = ["apple", "banana", "cherry", "kiwi", "guava"]
```

### Indexing

- First element:

```python
fruits[0]  # "apple"
```

- Third element:

```python
fruits[2]  # "cherry"
```

### Negative Indexing

```python
fruits[-1]  # "guava"
```

### Slicing

- From index 1 to end:

```python
fruits[1:]  # ["banana", "cherry", "kiwi", "guava"]
```

- From index 1 to 3 (excluding 3):

```python
fruits[1:3]  # ["banana", "cherry"]
```

---

## List Methods

### Adding Elements

```python
fruits.append("orange")
```

- Adds an element to the end of the list

```python
fruits.insert(1, "watermelon")
```

- Inserts an element at a specific index

---

### Removing Elements

#### Remove by value

```python
fruits.remove("banana")
```

- Removes the first occurrence of the value

#### Remove last element

```python
popped_fruit = fruits.pop()
```

- Removes and returns the last element

---

### Getting the index

```python
index = fruit.index("cherry")
print(index)
```

- Returns the index of cherry

---

### Counting the number of elements

```python
fruits.insert(2, "banana") # adds a banana element
print(fruits.count("banana")) # returns 2
```

- Returns the count of elements in a list

---

### Sorting Elements

#### Sorting in Ascending Order

```python
fruits.sort() # sorts in ascending order
```

- In this case, it will be done alphabetically

### Reversing Elements

```python
fruits.reverse() # reverses the list
```

- Reverses the list

### Erasing/Removing items in a list

```python
fruits.clear() # removes all items
```

- List will be empty after this operation

### Slicing List

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(numbers[2:5])
print(numbers[:5])
print(numbers[5:])
print(numbers[::2])
print(numbers[::-1])
```

- The outputs are:

```python
[3, 4, 5]
[1, 2, 3, 4, 5]
[6, 7, 8, 9, 10]
[1, 3, 5, 7, 9]
[10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
```

## Iterating over Lists

### Without Index

```python
for number in numbers:
    print(number) # displays all numbers one by one
```

### Iteration with Index

```python
for index, number in enumerate(numbers):
    print(index, number)
```

- will print in the form index, number

## List Comprehension

### Syntax

#### Without condition

- [Expression FOR item IN iterable]

#### With condition

- [Expression FOR item IN iterable IF condition]

#### Nested List Comprehension

- [Expression for item1 in iterable1 for item2 in iterable2]

### Without list comprehension

```python
lst = []
for x in range(10):
    lst.append(x**2)

print(lst)

```

- returns a list [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
- this is without list comprehension

### With list comprehension

```python
[x**2 for x in range(10)]
```

- Will return the same as before

### Basic List Comprehension

```python
square = [num**2 for num in range(10)] # without condition
# returns same as before
```

### With condition WITHOUT list comprehension

```python
lst = []
for i in range(10):
    if i%2 == 0:
        lst.append(i)
```

### With condition WITH list comprehension

```python
lst = [num for num in range(10) if num%2 == 0]
```

### Nested list comprehension

```python
lst1 = [1, 2, 3, 4]
lst2 = ['a', 'b', 'c', 'd']

# pair of list 1 and list 2 elements
pair = [[i, j]for i in lst1 for j in lst2]

```

- print(pair) will return [1, 'a'], [1, 'b']... and so on.

### List comprehension with function calls

```python
words = ["hello", "world", "python", "list", "comprehension"]
lengths = [len(word) for word in words]

# Output: [5, 5, 6, 4, 13]
```
