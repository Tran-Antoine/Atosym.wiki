# Mask-algebra
<br>
** Mask-algebra ** is an open-source, flexible and user-friendly library that is designed for numeric/algebraic expressions parsing. Being written in Java, it also makes it cross-platform. <br><br>
Every string input is organized through the binary tree algorithm (which will be replaced by a more suitable AST in the future), a procedure that consists of splitting an expression into different branches so that one problem can be divided and treated more easily. 

***
To better understand how Mask-algebra works, you should know about what it is made of. <br> <br>
**There are three main systems composing the library:** 

- The Operation system
- The Structure system
- The Alteration system
<br><br>
***
As its title suggests, the operation system takes care of the different calculations you can perform involving a **single** mathematical expression (+ potential extra data). The operations handled by the library are the following:

* Expression reduction
    * _Extra data : None_
* Expression expansion
    * _Extra data : None_
* Derivative calculation
    * _Extra data: The unknown of the function_
* Image of function calculation
    * _Extra data: Mapped unknown and values_

***

On the other hand, the structure system handles the calculations implying several expression (+ potential extra data). <br>
Unfortunately, there is no feature from this system available yet. Equations and compositions of functions will be added in the future. 

***

Eventually, the alteration system takes care of two principal actions :

    1. Input / Output modification
    2. Calculation canceling

These actions allow the user to define calculation options through the different steps of an operation. <br>
See [Alterations](https://github.com/Tran-Antoine/Mask-algebra/wiki/Alterations) for further information. 

***

**Now that you theoretically know how Mask-algebra operates, it is time to jump into real code! <br>
The [Expression parsing](https://github.com/Tran-Antoine/Mask-algebra/wiki/Expression-parsing) page is a great place to start.**
