Now that you know how the library is organized, you might find useful to be able to use it. <br>
As you already know, Mask-algebra has several features regarding expression parsing. Each of them (simplifcation, differentiation, etc) corresponds to a different `MaskOperator`. 
***
A MaskOperator handles several things : 
<br>
* An `input`, being the initial expression the operator must base itself on
* A `container`, being where the operator will store the result after computing it
* `Extra data`, not related neither to the input nor to the container, but necessary to compute the result
* A `boolean`, defining whether after computing a result, it should be used as the default `input` for the next calculation. Note that regardless of the value of the boolean, the user will still be able to choose an `input `and a `container`. This parameter serves only when no `input` is given.
***
Inputs and containers are defined by a class called [Mask](https://tran-antoine.github.io/Mask-algebra/javadoc/index.html?net/akami/mask/core/Mask.html)s. A Mask is a simple mutable object wrapping a String, belonging to a context. For further information about contexts, see [Defining a calculation environment](https://github.com/Tran-Antoine/Mask-algebra/wiki/Defining-calculation-environment).