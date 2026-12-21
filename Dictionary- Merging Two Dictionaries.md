## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```python
# Define two dictionaries
dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'d': 4, 'e': 5, 'b': 10}

# Define a function to merge dictionaries
def merge():
    merged_dict = {**dict1, **dict2}
    return merged_dict

# Call the function and print the result
result = merge()
print("Merged Dictionary:", result)
```
## Output
```text
Merged Dictionary: {'a': 1, 'b': 10, 'c': 3, 'd': 4, 'e': 5}
```
## Result
The two dictionaries are successfully merged into a single dictionary. The common key 'b' takes the value 10 from dict2, replacing the value 2 from dict1. All other key-value pairs are retained.



