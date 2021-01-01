# Salut - c'est Python-tuile

**1. Bases python**

Python (prononcé en anglais /ˈpaɪ.θɑn/3) est un langage de programmation interprété, multiplateformes (mac,pc,linux ...). Il favorise la programmation impérative structurée, fonctionnelle et orientée objet. Il est doté d'un typage dynamique fort, d'une gestion automatique de la mémoire par ramasse-miettes et d'un système de gestion d'exceptions.

interprété = le programme python se charge de convertir le code python en instructions exécutables à la volée. comme php, javascript, perl, vbs ...

D'autres languages (c, java ...) nécessitent un étape de compilation qui fabrique un exécutable (.exe dans windows p/ex)

impérative = programmation avec une succession d'instructions (if, for, ...), il existe d'autre façon de programmer (fonctionnelle, logique), un majorité de languages (p/ex javascript, c, c++ ...) utilisent ce paradigme

_Structure de pgm python_

```python
#importation (si nécessaire) de librairies additionnelles (sympy, numpy, tk ...)
import nom_librairie as *
#Déclaration de variables (le fameux typage) si on veut manipuler des variables - on doit les déclarer avec leur type
String var_texte
int var_entier

```


**2. Affichage de graphique**
```python
#librairie pour tracer des diagrammes - on la nomme ici plt
import matplotlib.pyplot as plt
#Là on met un tableau de valeur [..]
plt.plot([1, 2, 3, 4])
#Là on nome l'axe y
plt.ylabel('some numbers')
#et on affiche ...
plt.show()
```

**2. Librairie TK**


**3. Serveur http**


**4. Simulation en python**


**5. Calcul symbolique**







