# Overview

# New Concepts
### public static void main(String[] args)
Let's break down every part of that statement

This statement basically means that you have a **method** called `main` that:
1. is accessible anywhere and by anyone (`public`)
2. you can call `main` without having an object present (`static`)
3. has no return value (`void`)
4. can contain String based arguments (`String[] args`)

These are the basic parts of a method.
### public vs private
Methods can either be public, private, or in some cases protected.  We'll go over protected when we begin talking about classes/objects later on.

* **public** - can be accessed directly inside or outside a class
* **private** - can only be accessed within the class

**NEED TO ADD EXAMPLES**
### static
Static is an optional keyword that can be applied so that you could use a method without having to declare an object of the class containing the method.

**NEED TO ADD EXAMPLES - Like a class that contains a static method to convert temperature from C to F that can be useful without needing to declare the class**
### void, int, double, String
A method must also have a return type listed.  All the methods you've seen so far have been of the type `void` meaning that they don't return anything.  If your method returns something though you must specify the type returned and also use the `return` keyword at the end of the method.

It should also be noted that a method can only have one return type.

```java
> public class Example {
>    public static int add(int a, int b) {
>       int c = a + b;
>       return c;
>    }
>    
>    public static void main(String[] args) {
>       System.out.println(Example.add(5, 6);
>    }

11
```

In the example above, we have a method takes two **integer** numbers and returns their integer sum.  
### return Statement
So we declare a method's return type in its method declaration. Within the body of the method, you use the **return** statement to return the value.

```java
>    public static int add(int a, int b) {
>       int c = a + b;
>       return c; // this function add will return the value stored in c
>    }
>  
>    public static int add(int a, int b) {
>       int c = a + b;
>       return a + b; // this function will return the same value 
>    }
> 
```

The data type of the return value must match the method's declared return type.


If you try to return a value from a method that is declared void, you will get a compiler error.
i.e. - you can't return an integer value from a method declared to return a boolean.

```java
>    public static int add(int a, int b) {
>       return false; // this function is invalid ; add needs to return an integer
>    }
> 
```
### Arguments and Parameters
We can pass values to our methods so that actions can be done with this value. When we defined our functions, we use **parameters** to reference those values.
```java
>
>    //this function requires two parameters as inputs; a and b
>    public static int add(int a, int b) {
>       return false; 
>    }
> 
```

Lets say we now want to use this 'add' method to use in our program. Lets say we want to add the price of two fruits,'apple' and 'orange', and store the value in a variable called 'total'.

Do do so, we would call the method 'add' in our code, and pass the values of the variables as **arguments**.Arguments are the actual values of variables that gets passed to function.

```java
>    ....
>    int apple = 1; //an apple cost $1
>    int orange = 3; //an apple cost $1
>    ...
>    int total = add(apple, orange);
>    ...
>    public static int add(int a, int b) {
>       return false; 
>    }
> 
```

In lamest terms, we are passing the values of the variables into the 'add' function. The method returns the sum of both inputs, and the main program stores that value in a new variable, 'total'.


### Local vs Global Scope

# Activity
### Guess the Number Game

# Summary
# Practice Problems