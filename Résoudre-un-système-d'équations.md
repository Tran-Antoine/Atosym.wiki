Lorsqu'il s'agit de résoudre un système d'équations, l'opérateur ne suffit plus. En effet, la résolution d'équation est un calcul qui prend en entrée **au moins deux** `Mask`s, et le résultat ne peut pas être stocké dans un `Mask`, vu qu'il s'agit d'une liste de valeurs (chacune correspondant à la solution d'une variable).

L'objet à utiliser pour ce calcul est `EquationSolver`. Sa seule méthode est la méthode `static` `solve`, qui prend une liste de `BiMask` comme argument. Un `BiMask` n'est autre qu'une combinaison de deux `Mask`s. Dans le cas de la résolution d'équations, un `BiMask` est une égalité entre les deux `Mask`s qui le composent.

> En résumé, la ligne x + 3 = 2x se code comme ceci : 
```java
BiMask line = new BiMask(new MaskExpression("x+3"), new MaskExpression("2x"));
```