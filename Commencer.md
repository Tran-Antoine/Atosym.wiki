**Si vous n'avez pas encore ajouté la librairie à vos dépendances, référez vous au [README](https://github.com/Askigh/Mask/blob/master/README.md)**

L'objet courant de la librairie est `MaskExpression`. Il s'agit d'une classe muable qui stocke :
- une expression mathématique sous forme de chaîne de caractères (String)
- les variables de l'expression sous forme de tableau de caractères (char[])

Pour effectuer des opérations avec un object de type `MaskExpression`, la classe `MaskOperator` sera nécessaire. L'opérateur se récupère avec la méthode statique `begin()` ou `begin(MaskExpression)`. Pour chaque calcul, l'opérateur aura besoin de : 
* Un objet `MaskExpression`, objet sur lequel l'opérateur va se baser (= _in_)
* Un objet `MaskExpression`, objet dans lequel le résultat sera écrit (= _out_)
* Un boolean, qui définit si `out` sera utilisé comme prochain `in` par défaut, lors du prochain calcul.

Note : Si la méthode begin(MaskExpression) est utilisée, les paramètres `in` et `out` pourront être ignorés, le mask spécifié dans l'appel de la méthode sera utilisé comme `in` et `out`. Le boolean n'a donc aucune importance.

Voici un exemple (pseudo code) : 
```java
MaskExpression exp = new MaskExpression("4x+5");
MaskExpression vide = new MaskExpression();

/* écrit le résultat de l'opération faite à partir de `4x+5` dans `empty`. Comme le boolean est sur `false`, le prochain
   calcul sera fait à partir de `exp` (si la valeur `in` est laissée pour vide). S'il était sur `true`, le prochain calcul
   aurait été fait à partir du résultat du premier calcul */
MaskOperator.faireUneOperation(exp, vide, false); 
 
```

> Pour des exemples concrets, référez vous aux autres pages du wiki qui traitent des calculs spécifiques.

