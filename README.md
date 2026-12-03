# Les opérations en Java

Solutions de l’exercice 6 : calcul entier, parcours de tableaux et de matrices, affichage en console et récursivité.

## Exercices

| Classe | Démonstration |
| --- | --- |
| `Operators` | Addition, soustraction, multiplication et division entière. En cas de division par zéro, l’implémentation renvoie le dividende : c’est un choix de cet exercice. |
| `Pattern` | Affichage de triangles dans la console. |
| `SumMaxArray` | Recherche des deux plus grandes valeurs puis calcul de leur somme. L’exemple fourni affiche `90`. |
| `SumAndSubMatrix` | Addition et soustraction de matrices de mêmes dimensions. |
| `MultiplyMatrixByScalar` | Multiplication des éléments d’une matrice par un scalaire. |
| `Recursive` | Calcul d’une factorielle par récursion. |

## Compilation et exécution

Avec un JDK installé, depuis la racine du dépôt :

```bash
javac -encoding UTF-8 -d out src/fr/ex/operation/*.java
java -cp out fr.ex.operation.Operators
java -cp out fr.ex.operation.SumMaxArray
```

Remplacez le dernier nom de classe par celui de l’exercice à lancer. Chaque classe contient son propre `main`.

Les [sources](src/fr/ex/operation/) n’utilisent ni Maven ni dépendance externe. Les exemples sont des démonstrations en console, pas une suite de tests automatisés.
