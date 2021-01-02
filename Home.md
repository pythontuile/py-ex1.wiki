# Salut - c'est Python-tuile

**1. Bases python**

Python (prononcé en anglais /ˈpaɪ.θɑn/3) est un langage de programmation interprété, multiplateformes (mac,pc,linux ...). Il favorise la programmation impérative structurée, fonctionnelle et orientée objet. Il est doté d'un typage dynamique fort, d'une gestion automatique de la mémoire par ramasse-miettes et d'un système de gestion d'exceptions.

interprété = le programme python se charge de convertir le code python en instructions exécutables à la volée. comme php, javascript, perl, vbs ...

D'autres languages (c, java ...) nécessitent une étape de compilation qui fabrique un exécutable (.exe dans windows p/ex)

impérative = programmation avec une succession d'instructions (if, for, ...), il existe d'autre façon de programmer (fonctionnelle, logique), un majorité de languages (p/ex javascript, c, c++ ...) utilisent ce paradigme

voir p/ex https://www.w3schools.com/python/

L'environnement IDE de dev. de base s'appelle IDLE on le trouve ici 

_Structure de pgm python_

```python
#importation (si nécessaire) de librairies additionnelles
# (sympy, numpy, tk ...)
#si la librairie n’est pas dispo, il faut faire en console 
#python pip install ...
import nom_librairie as *

#Déclaration de variables (le fameux typage), qui est dynamique 
#c'est le = qqchose qui détermine le type et 
#on doit caster (int(var), float(var), str(var)
#pour changer le type... 
var_texte = "texte"
var_entier = 9
var_reel =  0.009
var_sequence = range(7)
var_liste = ["apple", "banana", "cherry"]
var_binaire = true

#bloc de traitement (calcul, test if, boucle for ...)
for i in range(9)
   #sous-bloc (avec tab)
   for j>0 and j<8
      #sous-bloc ...
      if j==6:
         #sous-bloc
         var_liste[j] = ...

```

Donc il faut noter que en python, c'est une particularité, les sous-blocs d'exécution sous indiqués avec des tabulateurs.

```
bloc A
<tab>bloc B est sous-bloc de A
<tab><tab>bloc C est sous-bloc de B

```

_Boucles et test_


```python
a = 200
b = 33
if b > a:
  print("b is greater than a")
elif a == b:
  print("a and b are equal")
else:
  print("a is greater than b")


i = 1
while i < 6:
  print(i)
  if i == 3:
    break
  i += 1


fruits = ["apple", "banana", "cherry"]
for x in fruits:
  if x == "banana":
    break
  print(x)
```
 
_Fonction d'interaction en mode texte_

Pour l'interaction minimale avec l'utilisateur via la console texte, on a

input et print

```python
username = input("Enter username:")
print("Username is: " + username)

price = 49
txt = "The price is {} dollars"
print(txt.format(price))
```

_Fonctions_


```python
#Sans valeur de retour

def my_function(food):
  for x in food:
    print(x)

fruits = ["apple", "banana", "cherry"]

my_function(fruits)

#Avec valeur de retour

def my_function(x):
  return 5 * x

print(my_function(3))
print(my_function(5))
print(my_function(9)) 
```




**2. Affichage de graphique**

Tout simple 

```python
#librairie pour tracer des diagrammes - on la nomme ici plt
import matplotlib.pyplot as plt
#Là on met un tableau de valeur [..]
plt.plot([1, 2, 3, 4])
#Là on nomme l'axe y
plt.ylabel('some numbers')
#et on affiche ...
plt.show()
```

Plus compliqué, avec une fonction (ici une parabole)

```python
import numpy as np
import matplotlib.pyplot as plt

g = 9.81
vx = 10
vy = 100

t = np.arange(0, 20, 1)
x, y = vx*t,  vy*t - 0.5*g*t*t

plt.plot(x, y, label='Courbe balistique')
plt.legend()
           
plt.show()
```

Plus compliqué, avec une fonction et une animation


```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 3, 100)
k = 2*np.pi
w = 2*np.pi
dt = 0.01  

#pour l'animation on fait i x le dessin du la fonction 
#en variant le paramètre t
t = 0
for i in range(50):
    y = np.cos(k*x - w*t)
    if i == 0:
        line, = plt.plot(x, y)
    else:
        line.set_ydata(y)
    plt.pause(0.01) # pause avec duree en secondes
    t = t + dt
    
plt.show()
```

**3. Librairie TK**

```python
# import de la librairie, création de la fenêtre
import tkinter as tk

window = tk.Tk()

frame = tk.Frame(master=window, width=150, height=150)
frame.pack()

#élément de type texte
label1 = tk.Label(master=frame, text="I'm at (0, 0)", bg="red")
label1.place(x=0, y=0)

#élément bouton avec la fonction appelée reliée 
#au bouton par .bind
def handle_click(event):
    print("The button was clicked!")

button = tk.Button(text="Click me!")
button.bind("<Button-1>", handle_click)

# à la fin - boucle d’attente d'événements (mainloop)
window.mainloop()

```

Utilisation du canevas graphique = zone avec de objets graphique (rect. cercle. ligne)

```python
# dessin d'une grille sur un canevas
import tkinter as tk

root = tk.Tk()
root.title("drawing lines")

canvas = tk.Canvas(root, width=450, height=450, bg='white')
canvas.pack()

# lignes horizontales
x1 = 0
x2 = 450
for k in range(0, 500, 10):
    y1 = k
    y2 = k
    canvas.create_line(x1, y1, x2, y2)

# lignes verticales
y1 = 0
y2 = 450
for k in range(0, 500, 10):
    x1 = k
    x2 = k
    canvas.create_line(x1, y1, x2, y2)

# affiche un rectangle rouge (red) sur la grille
def cell_on(x,y):
    canvas.create_rectangle(x*rect_size, y*rect_size, (x+1)*rect_size, (y+1)*rect_size, fill='red')

cell_on(3,4)
cell_on(4,4)
cell_on(2,3)

root.mainloop()

```


**4. Serveur http**

Alors, il est possible d'utiliser un programme python comme serveur http.

Que cela veut-il dire ...

Quand on va sur une adresse http://instagram.com p/ex. en fait le navigateur envoie une requête dans le protocole http, au serveur instagram.com. 

Le protocole est une séquence de mot-clé /GET /POST HEADER ... et d'informations spécifiques, du navigateur vers le serveur (requête) et du serveur au navigateur (réponse).


```python
#librairies http
from http.server import BaseHTTPRequestHandler, HTTPServer
import time

#adresse et port du serveur (ici - url pour le navigateur : 
#http://localhost:8080)
hostName = "localhost"
serverPort = 8080

#classe (regroupement de fonctions) du serveur web 
#basée sur BaseHTTPRequestHandler
class MyServer(BaseHTTPRequestHandler):
    #quand on fait  http://localhost:8080?p=test, 
    #répond par une page html affichable dans le navigateur 
    #self = serveur web (moi-même de la classe instanciée) , utf-8 = encodage html, 
    #write = print dans la réponse web
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-type", "text/html")
        self.end_headers()
        self.wfile.write(bytes("<html><head><title>Test webserver python</title></head>", "utf-8"))
        self.wfile.write(bytes("<p>Requete : %s</p>" % self.path, "utf-8"))
        self.wfile.write(bytes("<body> Salut mon gars ...", "utf-8"))
        self.wfile.write(bytes("</body></html>", "utf-8"))

if __name__ == "__main__":        
    webServer = HTTPServer((hostName, serverPort), MyServer)
    print("Server started http://%s:%s" % (hostName, serverPort))

    try:
        webServer.serve_forever()
    except KeyboardInterrupt:
        pass

    webServer.server_close()
    print("Server stopped.")
 
    webServer.server_close()
    print("Server stopped.")
``` 

**5. Simulation en python**


**6. Calcul symbolique**







