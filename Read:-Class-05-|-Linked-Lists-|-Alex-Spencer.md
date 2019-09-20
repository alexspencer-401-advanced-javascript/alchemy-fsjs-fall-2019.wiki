# Read: Class 05 | Alex Spencer 

## Article 1: Linked Lists

### Material(s): https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html

#### What is a linked list? 
- Linked lists are a sequence of nodes in which each node is linked to the node in the list. 
- There are two types of linked lists: singly and doubly. 
    * Singly Linked Lists: The singly vs doubly verbiage relates to the number of node references in the linked list. A singly linked list only has one reference - the next node in the list. 
    * Double Linked Lists: As aforementioned, the doubly verbiage relates to the number of node references. In this case, doubly linked lists have two references - the next node in the list, but also the previous node. 
- In navigating linked lists, we're unable to use typical looping mechanisms (forEach or for loops). Instead, we'll need to leverage the Next property that each node contains, which houses the reference to the next node. 
- Traversal across linked lists is best done using a while() loop, to ensure the next node in the list doesn't have a null value. 

## Article 2: What’s a Linked List, Anyway? [Part 1]

### Material(s): https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d

#### More about linked lists: 
- Linked lists are linear data structures, simply meaning they are navigated sequentially and in order. 
- In many ways, linked lists and arrays are similar. But there are some key differences to consider as well. 
    * The difference? _Memory_
    * Arrays use memory in that each item of the array takes up one unit of memory, all stored. On the contrary, linked lists are stored node by node, individually, which means they can be stored anywhere! They are memory that can be _scattered_. 
    * Arrays are also considered static data structures, whereby linked lists are dynamic data structures. 