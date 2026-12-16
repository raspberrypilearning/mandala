## Cloner des formes pour créer un motif

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Clone des sprites pour créer un motif.
</div>
<div>
![Animation of a pattern being repeated when the flag is clicked in Scratch.](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

Ouvre le [projet de démarrage Scratch](https://scratch.mit.edu/projects/540476254/){:target="_blank"}. Scratch s'ouvrira dans un autre onglet du navigateur.

Si tu travailles hors ligne, tu peux télécharger le [projet de démarrage](https://scratch.mit.edu/projects/540476254/){:target="_blank"}.

--- /task ---

--- task ---

Va dans `Mes Blocs`{:class='block3myblocks'} et nomme tes blocs (nous l'avons appelé `motif :`{:class="block3myblocks"}). Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


![Animation d'un bloc "Mes Blocs" et ajout d'un paramètre supplémentaire.](images/add-parameter.gif)

![Le sprite "Forme".](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

Fais glisser le paramètre `répéter`{:class='block3myblocks'} de `définir motif`{:class='block3myblocks'} dans un bloc de boucle `répéter`.

![Animation montrant le paramètre "répéter" déplacé du bloc "définir" vers le bloc "répéter".](images/use-repeat.gif)

![Le sprite "Forme".](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

Ajoute du code dans la boucle `répéter`{:class='block3myblocks'} de ton `motif`{:class='block3myblocks'}.

![Le sprite "Forme".](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

Fais en sorte que le `motif`{:class='block3myblocks'} se `répète`{:class='block3myblocks'} un certain nombre de fois `quand le drapeau est cliqué`{:class='block3events'}.

![Le sprite "Forme".](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**Test :** Regarde à quoi ressemble ton motif en cliquant sur le drapeau vert pour exécuter ton programme.

--- /task ---

Tu devrais voir le début d'un motif de mandala. En ajoutant d'autres **paramètres**, ou exigences, à ton motif, tu créeras la première partie de ton mandala.

--- save ---
