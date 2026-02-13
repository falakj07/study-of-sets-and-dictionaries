# Title : Study of Sets and Dictionaries .

 ##  Aim : To learn and understand the concept of sets and dictionaries in python.

 ##  Objectives:

* To understand how sets and dictionaries work and how to create them in Python.

* To practice basic set operations like union, intersection, difference, and checking membership.

* To learn the main features of sets, such as storing unique elements and not following any specific order.

* To explore how to add, access, change, and remove data in dictionaries.

* To become familiar with commonly used methods of sets and dictionaries.

* To clearly understand the differences between sets, lists, tuples, and dictionaries.

* To apply sets and dictionaries in real-life programming examples.

## Theory :
### Sets in Python :

A set is a ***collection of unique elements*** in Python. This means a  ***set does not allow duplicate values.*** The elements in a set are not stored in any fixed order.
Sets are created using ***curly braces {} or the set() function.*** Since ***sets are unordered,*** we cannot access elements using index numbers. Python provides built-in operations like union, intersection, difference, and symmetric difference to work with sets.

Sets are ***mutable***, so we can ***add or remove elements.*** However, sets cannot store mutable items such as lists or dictionaries.

**Sets are commonly used to remove duplicate values, check whether an element is present, and compare different groups of data.**

### Commonly Used Set Methods :
* add() 

  Adds a single element to the set.

* update()Adds multiple elements from another set or iterable.

* remove()

  Removes a specified element from the set. Raises an error if the element is not present.

* discard()

  Removes a specified element without showing an error if it does not exist.

* pop()

  Removes and returns a random element from the set.

* clear()

   Removes all elements from the set.

* union()

  Returns a new set containing elements from all sets.

* intersection()
  
  Returns a new set containing only common elements.

* difference()

  Returns a set containing elements present in the first set but not in the second.

* symmetric_difference()

  Returns a set containing elements that are not common to both sets.

* copy() 

  Creates a shallow copy of the set.

### Advantages :
  
* Set methods help in managing data efficiently.
* They are useful for eliminating duplicates.
* They support fast membership testing.
*  Set operations are commonly used in real-world data comparison.

---

### Dictionaries in Python 

 ***Dictionaries*** are used to store data values in ***key:value pairs.*** Its a collection of ordered , changeble data  and  ***allow duplicates.***
 Are created using ***curly braces {}.*** ***Mutable*** in nature , meaning their contents can be changed after creation.
 Elements in a dictionary are accessed using their keys, not by index numbers.

 ### Commonly Used Dictionary Methods
 
* keys()

  Returns all the keys present in the dictionary.

* values()

  Returns all the values present in the dictionary.

* items()

  Returns all key–value pairs as tuples.

* get(key)

  Returns the value of the given key. Does not give an error if the key is not found.

* update()

  Updates the dictionary with new key–value pairs.

* pop(key)

  Removes the element with the specified key and returns its value.

* popitem()

  Removes and returns the last inserted key–value pair.

* clear()

  Removes all elements from the dictionary.
  * copy()

  Returns a copy of the dictionary.

* setdefault(key, value)

  Returns the value of a key. If the key does not exist, it adds the key with the given value.

### Advantages
  
  * Stores data in key–value pairs, making information easy to understand.
  
  * Provides fast data access using keys.
 
  * Can store different data types in a single dictionary.
 
  * Keys are unique, which avoids data duplication.
 
  * Useful for handling large amounts of data efficiently.

 ### Real-Life Uses of Dictionaries in Python
 
 * Student records
   (roll number → name, marks, course)
   
 * Phone directory
   (contact name → phone number)

 * Employee database
   (employee ID → employee details)

 * Counting frequency
   (word count in a sentence, character count)

 * User login systems
   (username → password)

 * Configuration settings
   (setting name → value)

*  Shopping cart systems
   (product name → price/quantity)

  ## Conclusion 
  In this experiment, we learned about sets and dictionaries in Python and understood their importance in data handling. We studied how to create, access, and modify sets and     dictionaries using various built-in methods. Sets helped us understand how to store unique elements and perform operations such as union, intersection, and difference. Dictionaries helped us store and manage data in the form of key–value pairs for fast and efficient access.



  
