# Dictionaries

## Introduction

- Unordered collection of items
- Store data in key-value pairs
- Keys are unique and immutable
- Can be strings, numbers, tuples

## Creating Dictionaries

```python
empty_dict = {}
```

### Using the dict() class

```python
empty_dict = dict()
```

### Key-Value Pairs

```python
student = {"name": "Anandu", "age": "24"}
```

## Accessing Dictionary Elements

```python
# simplest method
print(student[grade])
print(student[age])

# using get() method
print(student.get('grade'))
print(student.get('last_name')) # None
print(student.get('last_name', "Not available")) # default value added

```

## Modifying Dictionary Elements

- Dictionaties are mutable so adding, updating and deleting works as long as key is unique

### Updating value for a key

```python
student["age"] = 33 # changes age to 33
```

### Adding a new key and value

```python
student["address"] = "Dubai" # adds address key and makes value Dubai
```

### Deleting key and value pair

```python
del student['grade'] # delete key-value pair

```

## Dictionary Methods

### Getting all Keys and Values of a dict

```python
keys = student.keys() # get all keys
print(keys)

values = student.values() # get all values
print(values)
```

### Getting key-value pairs in the form of items

```python
items = student.items() # all key value pairs
print(items)
```

### Shallow Copy

```python
student_copy = student
print(student)
print(student_copy) # both prints will have same value

student["name"] = "Anandu2"
print(student) # name will be Anandu2
print(student_copy) # name will ALSO be Anandu2

# we want to make a different copy so that same update doesn't happen in the new variable

student_copy1 = student.copy() # shallow copy
student["name"] = "Anandu3"
print(student_copy1) # name will be Anandu2
print(student) # name will be Anandu3
```

## Iterating over Dictionaries

- Can use loops to iterate over dicts, keys, values or items

### Over keys

```python
for keys in student.keys():
    print(keys)
```

### Over values

```python
for values in student.values():
    print(values)
```

### Over key-value pairs

```python
for key, value in student.items():
    print(f"{key} : {value}")
```

## Nested Dictionaries

```python
students = {
    "student1" : {"name": "Anandu", "age": 24},
    "student2" : {"name": "John", "age": 30}
}

```

### Accessing nested dictionary elements

```python
print(students["student2"]["name"])
print(students["student2"]["age"])
```

### Iterating over nested dictionaries

```python
for student_id, student_info in students.items():
    print(f"{student_id} : {student_info}")
    for key, value in student_info.items():
        print(f"{key}: {value}")

# output
# "student1" : {"name": "Anandu", "age": 24}
# name: Anandu
# age: 24
# "student2" : {"name": "John", "age": 30}
# name: John
# age: 30

```

## Dictionary Comprehension

- Printing the square of a specific number between 1-10

```python
squares = {x:x**2 for x in range(5)}
print(squares)

# output
# {0: 0, 1: 1, 2: 4, 3:, 9, 4: 16}

```

### Conditional Dictionary Comprehension

```python
evens = {x:x**2 for x in range(10) if x%2 == 0}
```

## Practical Examples

### Use a dictionary to count the frequency of elements in a list

```python
numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4]
frequency = {}

for number in numbers:
    if number in frequency:
        frequency[number] += 1
    else:
        frequency[number] = 1

print(frequency)

# output
# {1: 1, 2: 2, 3: 3, 4: 4}

```

### Merging two dictionaries into one

```python
dict1 = {"a": 1, "b": 2}
dict2 = {"b": 3, "c": 4}
merged_dict = {**dict1, **dict2} # keyword arguments: key-value pair

# output
# {'a': 1, 'b': 3, 'c': 4}

```
