## File
[Link](https://github.com/cardvark/udacity-data-structures-and-algorithms/blob/master/binary_search.py)

## Overview
For a given `input_array` and a given `value`, find the index of the location of the `value` in the `input_array`, or return `-1` if not found.

A binary search function works by looking at the middle (`mid_point`) of the `input_array` and comparing the `value` against the `mid_point`.

If `value > mid_point`, then check the upper half of the `input_array`.  If less than, check the lower.

Continue dividing and comparing,  until `value == mid_point`, or there is only a single element left in the `input_array` to check and it doesn't match - therefore, `return -1`.

A standard for loop search is O(n) time complexity. A binary search is more efficient, resulting in O(log n) time complexity.

This time complexity pattern can be witnessed when running through examples of various length arrays.  The total number of function calls is 2^n == len(input_array).  So an 8 element length array would require only 4 iterations.

## Code

```python
def binary_search(input_array, value, min_idx=None, last_idx=None):
    if not min_idx:
        min_idx = 0
    if not last_idx:
        last_idx = len(input_array) - 1

    mid_idx = int(min_idx + (last_idx - min_idx) / 2)
    check_val = input_array[mid_idx]

    if len(input_array[min_idx:last_idx + 1]) == 1 and value != check_val:
        return -1

    if value == check_val:
        return mid_idx
    elif value > check_val:
        return binary_search(input_array, value, mid_idx + 1, last_idx)
    else:
        return binary_search(input_array, value, min_idx, mid_idx - 1)
```


With detailed comments:

```python
# min_idx and last_idx default to 0 and len(arr) - 1, 
# so initial call doesn't require manual calculation
def binary_search(input_array, value, min_idx=None, last_idx=None):
    if not min_idx:
        min_idx = 0
    if not last_idx:
        last_idx = len(input_array) - 1

    # mid_idx is calculated by average of the two.
    # using the min + (last - min) / 2 method
    # in acknowledgment that int value can become too great
    # not an issue with python, but a concern in other languages.
    # Uses 'int', choosing to always round down in case of uneven avg.
    mid_idx = int(min_idx + (last_idx - min_idx) / 2)
    check_val = input_array[mid_idx]

    # Handles base case.  
    # Upon reaching len(arr) == 1, no need for further recursion calls.
    if len(input_array[min_idx:last_idx + 1]) == 1 and value != check_val:
        return -1

    if value == check_val:
        return mid_idx
    elif value > check_val:
        # if the value is greater than the mid point value,
        # call binary_search with new min index, but same max index.
        # Searches the top half of the reaminder of the array.
        return binary_search(input_array, value, mid_idx + 1, last_idx)
    else:
        # Opposite case - searches bottom half.
        return binary_search(input_array, value, min_idx, mid_idx - 1)
```