Comme le calcul de la dérivée d'un polynôme nécessite **un polynôme de départ** et **un endroit où stocker le résultat**, `MaskOperator` est **l'outil parfait**.

La méthode qui permet ce calcul s'appelle `differentiate`. En plus des trois paramètres habituels (`in`, `out` et le `boolean`), la méthode a besoin de savoir en quelle inconnue elle doit dériver la fonction. En effet, cela a son importance :

Si le polynôme est ax,
```
f(a)' est ultra proche de x 

alors que

f(x)' est ultra proche de a
```

Exemples d'application : 

1) Calcul de la dérivée d'un polynôme

```java
package test;
import net.akami.mask.math.*;

public class MainTester {

    public static void main(String... args) {
        MaskExpression exp = new MaskExpression("x^2 + 3x - 6");
        MaskOperator op = MaskOperator.begin(exp);
        // inutile de spécifier in et out, car begin() a été appelé avec "exp" comme mask par défaut
        String result = op.differentiate('x').asExpression();
        System.out.println(result);
    }
}
```

2) Calcul de la dérivée seconde d'un polynôme
```java
package test;
import net.akami.mask.math.*;

public class MainTester {

    public static void main(String... args) {
        MaskExpression exp = new MaskExpression("x^2 + 3x - 6");
        MaskOperator op = MaskOperator.begin();
        String result = op.differentiate('x')
                          .differentiate('x')
                          .asExpression();
        System.out.println(result);
    }
}
```