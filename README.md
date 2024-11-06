[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/MsYIe92w)
# Polymorphism  and Overloading Operators

**Before to start the exercises please take some time to do some self-study**

- [Polymorphism in python](https://www.geeksforgeeks.org/polymorphism-in-python/)
- [Polymorphism in python2](https://www.programiz.com/python-programming/polymorphism)
- [Python Operator Overloading](https://www.programiz.com/python-programming/operator-overloading#google_vignette)

# Class Polymorphism

## Task 1
Create 3 classes, each representing a specific HTTP error code along with its corresponding message:
* **OK**: Represents OK code error 200.
* **NotFound**: Represents Not Found code error 404.
* **ServerError**: Represents Server Error code 500.

You find the files in the **src** folder.

- [ ] In each of the class, add attributes for the error code and the error message.


- [ ] Create a function **status(error_object)** That displays the error code and the error message of an object of any of the three classes above.
> accepts an object of any of these classes and displays its error code and message.

- [ ] Write in the **main.py** the tests for your code: Create an object of each class, and run the function **status(error_object)** on them.


> The idea of this exercise is to see polymorphism in action:
> 
> The function **status(error_object)** changes its behaviour depending on the type (class) of the object it runs on.


# Operators overloading Exercises

## TASK 1: CustomString class with Operator Overloading

Implement a class `CustomString` that represents strings. Overload the `+` operator to concatenate two custom strings.

**Example of usage:**

```
s1 = CustomString("Hello, ")
s2 = CustomString("world!")
result = s1 + s2
print(result)  # Output: Hello, world!
```

> Hints:
> We define a class CustomString with a constructor that takes a string as input and initializes an instance attribute string.
>
> We overload the + operator by implementing the __add__ method. Inside this method, we check if the operand is another CustomString object or a regular string. We concatenate the strings accordingly and return a new CustomString object.
> 
> We also define a __str__ method to return the string representation of the CustomString object. This allows us to print the concatenated result using print(result).

**Next step**: Modify your program in order to handle concatenation of strings with integers as well.

**Example of usage:**

```
s1 = CustomString("Hello, ")
result1 = s1 + 123
print(result1)  # Output: Hello, 123
```


## TASK 2: Compare Books

Create a class `Book` representing books with title and author attributes. Implement the `__eq__` method, to compare two books based on their titles and authors.

**Example of usage:**

```
book1 = Book("Harry Potter", "J.K. Rowling")
book2 = Book("Harry Potter", "J.K. Rowling")
book3 = Book("The Hobbit", "J.R.R. Tolkien")
print(book1 == book2)  # Output: True (book1 and book2 have the same title and author)
print(book1 == book3)  # Output: False (book1 and book3 have different titles)
```

> __eq__ method overloads the equality operator == for instances of the Book class.
