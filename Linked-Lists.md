## File
[Link](https://github.com/cardvark/udacity-data-structures-and-algorithms/blob/master/linked_list.py)

## Overview
A (singly) linked list is a data structure in which each element in the list contains at least two pieces of information:
* The value / data of the element that is being stored, and
* The info (variable name, memory pointer) of the next item in the list.

The benefit of a linked list as compared to an array is how much less costly (from a processing standpoint) it is to update the list from a given point in the list.

By comparison, an array contains location information on each element with an index. Every element is indexed in order, so if you insert an element partway through the array, every element after that one requires its index to be updated.

A linked list simply requires updating two elements - the element being inserted to the next element in the linked list, and the previous element to now point at the new element.


In a singly linked list, each element is tied only to the next element in the list.  
* A -> B -> C

To insert a new element, you need to have the new element point to the next element, and the previous element point to the new element.

Insert X between B & C:
* X -> C
* B -> X
* A -> B -> X -> C

## Code
Python does not inherently include code for linked lists - so Udacity had us create Classes for linked list and element objects.


```python
class Element(object):
    def __init__(self, value):
        self.value = value
        self.next = None


class LinkedList(object):
    def __init__(self, head=None):
        self.head = head

    def append(self, new_element):
        """
        This method increments through the entire linked list,
        Making it less efficient than other structures when simply
        adding to the end.
        """
        current = self.head
        if self.head:
            while current.next:
                current = current.next
            current.next = new_element
        else:
            self.head = new_element

    def get_element(self, position):
        """
        Provide position (int) and find element at that position.
        Increments through the list until it finds element at that position.
        """
        i = 0
        current = self.head

        while position > i:
            if current.next:
                current = current.next
            else:
                return None
            i += 1

        return current

    def get_position(self, value):
        """
        Provide value to return position of value if found.
        Returns None if not found.
        """
        current = self.head
        i = 0

        while current.value != value and current.next:
            current = current.next
            i += 1

        if current.value == value:
            return i
        else:
            return None

    def insert(self, new_element, position):
        """
        Insert new element at position (int).
        """
        if position == 0:
            new_element.next = self.head
            self.head = new_element
        else:
            prev = self.get_element(position - 1)
            new_element.next = prev.next
            prev.next = new_element

    def delete(self, value):
        """
        Delete the first node with a given value.
        """
        current = self.head
        prev = None

        while current.value != value and current.next:
            prev = current
            current = current.next

        if current.value == value:
            if prev:
                prev.next = current.next
            else:
                self.head = current.next
```