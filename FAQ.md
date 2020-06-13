# Frequently Asked Questions

:warning: Concoct is a work in progress. As a result, parts of this FAQ are subject to change while the language is formalized.

1. **What is Concoct?**<br>
   Concoct is an imperative, dynamically-typed, interpreted, general-purpose programming language written in C.

2. **What does _imperative_ mean?**<br>
   _Imperative programming_ is a paradigm involving a sequence of instructions or steps (an algorithm) that modify a program's state. Popular imperative programming languages include C, C#, C++, Go, Java, JavaScript, Lua, Perl, PHP, Python, Ruby, and many others. The aforementioned languages differ from _declarative_ programming languages such as Haskell or SQL. In an imperative language, a computer is instructed _how_ to solve a problem whereas in a declarative language, a computer is informed _what_ results are to be obtained.

3. **What exactly is a "_state change_"?**<br>
   Programs written in imperative languages have their state changed during runtime. For example, a counter used in a loop is often incremented as in the case of variable **i** below. Each time the value of **i** is incremented, this constitutes a change in state.

   ```c
   for(int i = 0; i <= 100; i++)
     printf("%d\n", i);
   ```

4. **Speaking of paradigms, is Concoct object oriented?**<br>
   Concoct will initially be procedural. However, support for objects is a planned goal for the language. Concoct will be similar to C++ and Ruby in this regard in that you can use procedural or object-oriented programming in your programs.

5. **What do you mean by _procedural_?**<br>
   A procedural language such as C uses functions (also called procedures or subroutines) to perform tasks. These functions typically contain sequences of instructions to execute. In object-oriented languages such as Java, variables (data members) are often contained in a class along with functions (_methods_ in this context). Lastly, functional languages such as Haskell apply the concept of mathematical functions (**f(x)**) and recursion while avoiding state changes to solve problems. Examples of each are below.

   ### Procedural
   ```c
   /* sum() is a function that takes 2 integers and returns the sum as an integer */
   int sum(int x, int y)
   {
     return x + y;
   }

   sum(3, 5); /* calling the sum() function yields 8 */
   ```

   ### Object Oriented
   ```java
   // Person is a class containing 2 variables and a method (function within a class)
   class Person
   {
     int age;
     String name;
     void printDetails()
     {
       System.out.println("Age: " + age);
       System.out.println("Name: " + name);
     }
   }

   Person person = new Person(); // person is an object of type Person
   ```

   ### Functional
   ```haskell
   -- define a function called factorial and recursively call itself to produce result
   factorial n = if n == 0 then 1 else n * factorial (n - 1)
   -- call factorial function
   factorial 10 -- yields 3628800
   ```

6. **Why make another programming language?**<br>
   [Breaking for lunch! Saving and will answer later...]

7. **Is Concoct licensed?**<br>
   Concoct is licensed under the terms of the 2-clause BSD License. This allows users to essentially do what they want with Concoct (in binary and source forms) so long as the copyright information is retained.