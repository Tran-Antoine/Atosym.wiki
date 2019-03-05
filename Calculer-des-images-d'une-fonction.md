**Pour calculer l'image d'une fonction (exprimée comme un `MaskExpression`), il faut passer par l'opérateur.**

La méthode `imageFor()` prend en paramètre (en plus des paramèters habituels) : 
- Un tableau de String, correspondant aux valeurs à remplacer dans l'ordre

Pour remplacer le `z` par `3`dans une expression comportant `x, y, z` comme variable, le tableau de String devrait être : 
`["x", "y", "3"]`
