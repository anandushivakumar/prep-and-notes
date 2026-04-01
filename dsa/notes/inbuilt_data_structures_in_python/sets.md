# Sets

## Definition

- Data type to store collections of unique items
- Unordered: Do not follow any specific order, no duplicates.
- Useful for membership tests, eliminating duplicate entries, performing mathematical set operations like union intersection, difference, etc.

## Creating a set

- Using curly braces without key: value pairs

```python
my_set = {1, 2, 3, 4, 5}

my_empty_set = set() # empty set

# can add lists, tuples in sets
my_set = set([1, 2, 3, 4, 5, 6]) # output: {1, 2, 3, 4, 5, 6}
```

## No duplicate elements

```python
my_set = set([1, 2, 3, 4, 5, 6, 4, 4, 5, 6]) # cannot create set with duplicate elements

# output: {1, 2, 3, 4, 5, 6}
```

## Basic Set Operations

### Adding Elements

```python
my_set.add(7)

# will add {1, 2, 3, 4, 5, 6, 7}
# cannot add 7 again
```

### Removing Elements

```python
my_set.remove(7)

# will add {1, 2, 3, 4, 5, 6}
# cannot add 7 again

my_set.remove(10) # produces a KeyError as 10 is not present in the set

# instead use discard() which removes if present, doesn't produce error if not present
my_set.discard(10)
```

#### pop method

```python
removed_element = my_set.pop()
print(removed_element) # 1
print(my_set) # {2, 3, 4, 5, 6, 7}
```

### Clearing all elements

```python
my_set.clear()
# returns an empty set
```

## Set Membership Test

```python
my_set = {1, 2, 3, 4, 5}
print(3 in my_set) # True
print(10 in my_set) # False
```

## Mathematical Operations

```python
set1 = {1, 2, 3, 4, 5, 6}
set2 = {4, 5, 6, 7, 8, 9}

# Union
union_set = set1.union(set2) # combines all elements, {1, 2, 3, 4, 5, 6, 7, 8, 9}

# Intersection
intersection_set = set.intersection(set2) # only common elements, {4, 5, 6}

# Intersection Update
set1.intersection_update(set2) # common elements from both sets and updates set1, output: {4, 5, 6}

# Difference
set1.difference(set2) # commmon elements are removed from set1, output: {1, 2, 3}
set2.difference(set1) # {7, 8, 9}

# Symmetric Difference
set1.symmetric_difference(set2) # unique elements kept, duplicate removed, {1, 2, 3, 7, 8, 9}
```

## Sets Methods

```python
# sets methods
set1 = {1, 2, 3}
set2 = {3, 4, 5}

# is subset
# are all elements in one set present in the other
print(set1.issubset(set2)) # False

# is superset
print(set1.issuperset(set2)) # False, would be true if set1 = {1, 2, 3, 4, 5}
```

### Removing Duplicates

```python
lst = [1, 2, 3, 4, 3, 4, 5, 2]
set(list)

# output: {1, 2, 3, 4, 5}
# all duplicates will be removed
```

### Counting unique words in text

```python
text = "In this tutorial we are discussing about sets"
words = text.split()

# convert list of words to sets to get unique words
unique_words = set(words)
```
