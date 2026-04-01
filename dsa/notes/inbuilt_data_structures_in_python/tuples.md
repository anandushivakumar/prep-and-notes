# Tuples

## Introduction to Tuples

- Ordered collection of items that are immutable
- Similar to lists but are immutable

## Creating a Tuple

```python
empty_tuple = ()
```

```python
lst = list()

tpl = tuple()

numbers = tuple([1, 2, 3, 4, 5, 6])

mixed_tuple = (1, "Hello World", 3.14, True)
```

## Accessing Tuple Elements

```python
numbers = (1, 2, 3, 4, 5, 6)

print(numbers[2]) # 3
print(numbers[-1]) # 6
print(numbers[0:4]) # (1, 2, 3, 4)
print(numbers[::-1]) # (6, 5, 4, 3, 2, 1)

```

## Tuple Operations

```python
concat_tuple = numbers + mixed_tuple
print(concat_tuple) # all elements

mixed_tuple * 3 # prints entire tuple 3 times

```

## Immutable Nature

- Tuples are immutable, meaning their elements cannot be changed once assigned

```python
lst = [1, 2, 3, 4, 5]
print(lst)

lst[1] = "Anandu" # lists are mutable so this works

numbers[1] = "Anandu" # causes TypeError
```

## Tuple Methods

```python
print(numbers.count(1)) # count the number of times the element is present in the tuple

print(number.index(3)) # prints the index of the parameter, 3 is in index 2
```

## Packing and Unpacking Tuples

```python
# packing
packed_tuple = 1, "Hello", 3.14
print(packed_tuple)

# output: (1, "Hello", 3.14)

# unpacking
a, b, c = packed_tuple
print(a)
print(b)
print(c)

# output:
# 1
# Hello
# 3.14

# unpacking with *
numbers = (1, 2, 3, 4, 5, 6)

first, *middle, last = numbers
print(first)
print(middle)
print(last)

# output
# 1
# [2, 3, 4, 5]
# 6
```

## Nested Tuples

```python
# nested list
lst = [[1, 2, 3, 4], [6, 7, 8, 9], [1, "Hello", 3.14, "c"]]
lst[0] # [1, 2, 3, 4]
lst[0][2] # 3

# last element changed to tuple
lst = [[1, 2, 3, 4], [6, 7, 8, 9], (1, "Hello", 3.14, "c")]
lst[2][0:3] # (1, 'Hello', 3.14)

# nested tuple
nested_tuple = ((1, 2, 3, 4), (6, 7, 8, 9), (1, "Hello", 3.14, "c"))

# access the elements inside a tuple
print(nested_tuple[0]) # (1, 2, 3)
print(nested_tuple[1][2]) # c

# iterating over nested tuples
for sub_tuple in nested_tuple:
    for items in sub_tuple:
        print(item, end = " ")
    print()

# output:
# 1 2 3
# a b c
# True False
```
