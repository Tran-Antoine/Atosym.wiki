**Afin de réduire une expression, deux options sont possibles :**

- Simplement donner une expression sous forme de chaîne de caractères au [Réducteur](https://github.com/Askigh/Mask/blob/master/src/main/java/net/akami/mask/utils/ReducerFactory.java), qui renverra le résultat sous forme de chaîne de caractères
- Utiliser `MaskOperator`. Ce cas est utile si le résultat de la réduction doit être utilisé à nouveau pour un calcul, ou pour être stocké dans un `MaskExpression`

### Première option : utiliser `ReducerFactory`
```java
package test;
import net.akami.mask.utils.ReducerFactory;

public class MainTester {

    public static void main(String... args) {
        System.out.println(ReducerFactory.reduce("(8x+y-3)*(1+2-2)+12^(0+4-3)"));
    }
}
```
```
Output : 8x+y+9
```
### Deuxième option : Utiliser `MaskOperator`