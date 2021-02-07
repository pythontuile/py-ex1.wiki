# Salut - c'est Python-tuile

**1. Bases python**

Python (prononcé en anglais /ˈpaɪ.θɑn/3) est un langage de programmation interprété, multiplateformes (mac,pc,linux ...). Il favorise la programmation impérative structurée, fonctionnelle et orientée objet. Il est doté d'un typage dynamique fort, d'une gestion automatique de la mémoire par ramasse-miettes et d'un système de gestion d'exceptions.

interprété = le programme python se charge de convertir le code python en instructions exécutables à la volée. comme php, javascript, perl, vbs ...

D'autres languages (c, java ...) nécessitent une étape de compilation qui fabrique un exécutable (.exe dans windows p/ex)

impérative = programmation avec une succession d'instructions (if, for, ...), il existe d'autre façon de programmer (fonctionnelle, logique), un majorité de languages (p/ex javascript, c, c++ ...) utilisent ce paradigme

voir p/ex https://www.w3schools.com/python/

L'environnement IDE de dev. de base s'appelle IDLE on le trouve ici : www.python.org

Remarque : pour python (comme d’autres languages) il faut connaître les notions de base mais surtout savoir chercher des doc et des exemples sur internet, qui se rapprochent du problème qu’on a .... ce n’est pas balisé comme à l’école ;-)
Les librairies p/ex sympy (calcul symbolique et numérique) où tkinter sont plus complexes à comprendre que le language de base mais elles font beaucoup de choses aussi...

_Structure de pgm python_

```python
#importation (si nécessaire) de librairies additionnelles
# (sympy, numpy, tk ...)
# >> si la librairie n’est pas dispo, il faut faire en console 
# python pip install ...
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
import tkinter as tk
from array import *

#taille du carré et nb de carré par côté
rect_size=10
nb = 50

root = tk.Tk()
root.title("grille")

#création du canevas
canvas = tk.Canvas(root, width=nb*rect_size, height=nb*rect_size, bg='white')

#création de tableau grid[] à deux dimensions
grid = []

#boucle de création des carrés pour remplir le canevas ->grille
#en plus on stocke chaque carré dans grid[]
#(grid[j,i] = carré à la coordonnée j,i)
for j in range(nb):
    column = []
    for i in range(nb):
        column.append(canvas.create_rectangle(j*rect_size, i*rect_size, (j+1)*rect_size, (i+1)*rect_size, fill='white'))
    grid.append(column)


#active le carré = couleur bleue
def cell_on(x,y):
    canvas.itemconfig(grid[x][y] , fill='blue')

#active si blanc - desactive si bleu
def cell_on_off(x,y):
    #test selon la propriété tk de couleur du rectangle
    couleur = canvas.itemcget(grid[x][y],'fill');
    if (couleur == 'blue'):
        cell_off(x,y)
    else:
        cell_on(x,y)   

#désactive le carré couleur blanche
def cell_off(x,y):
    canvas.itemconfig(grid[x][y] , fill='white')

#click dans la grille
def cell_click(event):
    widget = event.widget   
    # Conversion de coordonnées souris -> canevas
    xc = widget.canvasx(event.x) - rect_size
    yc = widget.canvasx(event.y) - rect_size
    # on calcule l'indice de la cellule à partir de la position de souris xc, yc
    # et on active le carré (cell)
    cell_on_off(int(xc/rect_size)+1, int(yc/rect_size)+1)

# liaison click soursi avec la fonction cell_click
canvas.bind("<Button-1>", cell_click)
canvas.pack()

# activation de certains carrés au départ  
cell_on(3,4)
cell_on(4,4)
cell_on(2,3)
cell_off(2,3)
cell_on(20,3)

root.mainloop()


```

Animation avec canevas (chute d'un objet..)

```python
import tkinter as tk
from array import *
   
root = tk.Tk()
root.title("Chute avec vitesse initiale")

#vitesse horizontale
vx=30
#intervale temps pour la simulation
dt = 1
#constante g
g=9.81

# canevas
canvas = tk.Canvas(root, width=450, height=450, bg='white')
canvas.pack()

#rectangle qui va bouger
rect = canvas.create_rectangle(0,0,10,10,fill="red");

#boucle sur t
for t in range(0,120):
    # rectangle deplacé selon vitesse horaire 
   canvas.move(rect, dt*vx, dt*(g*t))
    # delai d'affichage et réaffichage
   canvas.after(300)
   canvas.update()

root.mainloop()
```

Tkinter avec  le même graphe matplot inséré

```python
# plotting the graph in  
# tkinter window 
def plot(): 

    g = 9.81
    vy = int(entry1.get())
    vx = 10
    t = np.arange(0, 20, 1)
    x, y = vx*t,  vy*t - 0.5*g*t*t


    # the figure that will contain the plot 
    fig = Figure(figsize = (5, 5),  dpi = 100) 
    plt = fig.add_subplot()
    plt.plot(x, y, label='Courbe balistique')
    plt.legend()
    
    # creating the Tkinter canvas 
    # containing the Matplotlib figure 
    canvas = FigureCanvasTkAgg(fig, master = window)   
    canvas.draw() 
  
    # placing the canvas on the Tkinter window 
    canvas.get_tk_widget().pack() 
  
    # creating the Matplotlib toolbar 
    toolbar = NavigationToolbar2Tk(canvas, window) 
    toolbar.update() 
  
    # placing the toolbar on the Tkinter window 
    canvas.get_tk_widget().pack(side=BOTTOM) 
  
# the main Tkinter window 
window = Tk() 
  
# setting the title  
window.title('Plotting in Tkinter') 
  
# dimensions of the main window 
window.geometry("500x500") 

# entry
entry1 = Entry(window)
entry1.insert(0, "10")
entry1.pack(side = TOP)
# button that displays the plot 
plot_button = Button(master = window,command = plot, height = 2,width = 10, text = "Plot") 
  
# place the button  
# in main window 
plot_button.pack(side = TOP) 
  
# run the gui 
window.mainloop() 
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
#cette classe hérite des noms de fonction
#de BaseHTTPRequestHandler, noms qu’on doit garder...

class MyServer(BaseHTTPRequestHandler):

    #quand on fait  http://local host:8080?p=test, 
    #répond par une page html affichable dans le navigateur 
    #self = serveur web (moi-même de la classe instanciée) , utf-8 = encodage html
    #write = print dans la réponse web

    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-type", "text/html")
        self.end_headers()
        self.wfile.write(bytes("<html><head><title>Test webserver python</title></head>", "utf-8"))
        self.wfile.write(bytes("<p>Requete : %s</p>" % self.path, "utf-8"))
        self.wfile.write(bytes("<body> Salut mon gars ...", "utf-8"))
        self.wfile.write(bytes("</body></html>", "utf-8"))

#Démarrage et arrêt du serveur

if __name__ == "__main__":        
    webServer = HTTPServer((hostName, serverPort), MyServer)
    print("Server started http://%s:%s" % (hostName, serverPort))

    try:
        webServer.serve_forever()
    except KeyboardInterrupt:
        pass

    webServer.server_close()
    print("Server stopped.")
 
``` 

**5. Simulation mécanique en python**

Liens utiles :

https://docs.sympy.org/latest/modules/physics/mechanics/index.html

https://perso.univ-lyon1.fr/marc.buffat/COURS/MECA_HTML/toupie.html

**6. Calcul symbolique**

sympy permet de faire du calcul symbolique : 
simplification, factorisation, dérivée, intégrales, séries ...

lien utiles : 

https://perso.univ-lyon1.fr/marc.buffat/2018/CS_CalculSymbolique/index.html

https://docs.sympy.org/latest/index.html

```python
import sympy as sy

expr=(1+x)**3;
a=expr.expand()
sy.pprint(a)

a=(x + x**2)/(x*sy.sin(y)**2 + x*sy.cos(y)**2)
sy.pprint(a)
a.simplify()

sy.integrate(sy.sin(x**2),x)

sy.limit(sy.sin(x)/x,x,0)

# taylor
exp.series(x,val,n) 

# pendule double
m,g,l=sy.symbols('m,g,l')
theta1,theta2=sy.symbols('theta1,theta2')
dtheta1=theta1(t).diff(t)
dtheta2=theta2(t).diff(t)
Ec=m*l**2/6*(4*dtheta1**2+dtheta2**2+3*dtheta1*dtheta2*sy.cos(theta1(t)-theta2(t)))
print("énergie cinétique E:")
Ec

```

## Javascript

Javascript est utilisé dans les page web.

Une bonne introduction ici :

https://www.w3schools.com/js/default.asp


Exemple avec canvas pour une courbe balistique...

```javascript
<html>
<body>

<h2>Balistique</h2>


<input id="angle" value="1">

<button onclick="restart()">Recommencer</button>

<p>

<canvas style="border:1px solid blue;" id="canvas"></canvas>

<div style="width:60px;width:100px;" id="out"></div>

<script>
var c = document.getElementById("canvas");
var ctx = c.getContext("2d");

c.width = 450;
c.height = 300;

var x = 0;
var y = 0;
var v= 70;

var a = 1;
var g = 9.81;
var dt =0.5;
var t  =0;


function restart(a) {
 a=document.getElementById("angle").value;
 var myInterval = setInterval(draw,50);
}


// fonctions paramétriques du mouvement

function xt(t) {
  return  Math.floor(v*Math.cos(a)*t);
}

function yt(t) {
  return c.height - Math.floor(v*Math.sin(a)*t - g*t*t/2);
}

// dessin de la courbe

function draw() {
 var tdt = 1*t + 1*dt;
 x=xt(tdt) ;
 y=yt(tdt) ;
 document.getElementById("out").innerHTML+="<pre>t = "+t+"s : "+x+","+y+"</pre>";
 ctx.beginPath();
 ctx.moveTo(xt(t),yt(t));
 ctx.lineTo(xt(tdt),yt(tdt));
 ctx.stroke();
// stoppe si limite
 if (yt(tdt)<0) {clearInterval(myInterval);}
 t+=dt;
}

var myInterval = setInterval(draw(),50);
</script>

</body>
</html>
```

