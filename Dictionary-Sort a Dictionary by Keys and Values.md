# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
Add Code here
```python
# Define a dictionary
my_dict = {'c': 'Orange', 'a': 'Apple', 'b': 'Banana', 'd': 'Mango'}

# Sort dictionary by keys
sorted_by_keys = dict(sorted(my_dict.items()))

# Sort dictionary by values
sorted_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

# Display the results
print("Original Dictionary:", my_dict)
print("Dictionary sorted by Keys:", sorted_by_keys)
print("Dictionary sorted by Values:", sorted_by_values)
```

## Sample Output
```text
Original Dictionary: {'c': 'Orange', 'a': 'Apple', 'b': 'Banana', 'd': 'Mango'}
Dictionary sorted by Keys: {'a': 'Apple', 'b': 'Banana', 'c': 'Orange', 'd': 'Mango'}
Dictionary sorted by Values: {'a': 'Apple', 'b': 'Banana', 'c': 'Orange', 'd': 'Mango'}
```


## Result

Thus, the Python program to sort a dictionary by keys and values in alphabetical order was successfully executed.


