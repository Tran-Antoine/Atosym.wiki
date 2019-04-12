Mask-algebra is a free, cross-platform, open-source, flexible and user-friendly library that allows numeric/algebraic expressions treatment. Most of the features rely on the binary tree algorithm, a procedure that consists of splitting an expression into different branches, so that that the problem can be divided and treated more easily. 

This is quite an early project, however, some nice features are already available

***

**The core of the API is based on three main systems:** 

- The Operation system
- The Structure system
- The Affection system
<br/><br/>
***
As its title suggest, the operation system takes care of the different calculations you can perform involving a **single** mathematical expression (+ potential extra data). The operations handled by the library are the following:

- Expression reduction
    - _Extra data : None_
- Expression expansion
    - _Extra data : None_
- Derivative calculation
    - _Extra data: The unknown of the function_
- Image of function calculation
    - _Extra data: Mapped unknown and values_
***
On the other hand, the structure system handles the calculations implying **several expression** (+ potential extra data).
It handles:

- Equation solving (first degree only yet)
    - _Extra data: None_
- Compositions of functions (not available yet)
    - _Extra data: None_
- Other features unavailable for the moment
***
Eventually, the affection system takes care of **two principal actions** : 
1. Input / Output modification
2. Calculation canceling

These actions allow the user to define calculation options through the different steps of an operation. The IO modification system formats the different inputs (before a calculation) and outputs (after a calculation) provided. The following modifications can be applied:

- Significant digits amount (output)

After performing binary operations (+-*/^), the result may have too many significant digits. This affection will reduce the result if that is the case. The value of the maximum allowed digits can be changed at runtime. 

- Angles unit conversion: degrees-radians-gradients (input)

By default, the trigonometric operation are performes assuming the angles are given in radians. If chosen, the affect will convert (if possible) the angle value found to radians.
***
The canceling system, as its name suggests, checks whether an input (before a calculation) cannot (or does not need) to be calculated. It might be extremely helpful if ...