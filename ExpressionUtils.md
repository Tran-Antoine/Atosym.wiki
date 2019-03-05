`ExpressionUtils` est une classe **énormément utilisée par la librairie elle-même**, mais qui peut également se révéler utile **lors de l'ajout de différentes features par l'utilisateur.**

Voici les différentes fonctions qu'elle possède : 

- `toMonomials` prend un `String` en paramètre, et renvoie une liste de monômes construite à partir du paramètre.
    - Exemple : 5x^2+4 -> [5x^2, +4]

- `toVariables` prend un monôme sous forme de `String` en paramètre, et renvoie la partie littérale du monôme.
    - Exemple : 3.5xy^3 -> xy^3