## Créer un mandala

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Crée plus de motifs pour créer un mandala !
</div>
<div>
![Animation showing a more complicated pattern beginning to form when the flag is clicked.](images/step_3.gif){:width="300px"}
</div>
</div>

--- task ---

Fais un clic droit sur ton bloc `définir motif`{:class="block3myblocks"} et choisis **Modifier** pour ajouter plus de paramètres.

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![Animation montrant la modification de "Mes Blocs" pour ajouter des paramètres supplémentaires.](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![Le sprite "Forme".](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat) size (size) move (move)
repeat (repeat)
change size by (size)
move (move) steps
create clone of (myself v)

when flag clicked
pattern: repeat (3) size (10) move (5)
```

--- /task ---

--- task ---

**Test :** Regarde à quoi ressemble ton motif en cliquant sur le drapeau vert pour exécuter ton programme. Ça ne ressemble pas encore à un mandala ! Peux-tu trouver un moyen pour rendre le motif circulaire ?

--- /task ---

--- task ---

Ajoute une autre entrée appelée `tourner`{:class="block3myblocks"}. Ensuite, en plus de déplacer ton clone, tu peux aussi le tourner.

--- /task ---

--- task ---

Add the new input to your code:

```blocks3
define pattern: repeat (repeat) size (size) move (move) turn (turn)
repeat (repeat)
change size by (size)
move (move) steps
create clone of (myself v)
+ change size by ([0] - (size))
+ move ([0] - (move)) steps
+ turn right (turn) degrees
+ move (move) steps
+ create clone of (myself v)
+ move ([0] - (move)) steps
+ turn right (turn) degrees
end
```

--- /task ---

--- task ---

Essaie différents chiffres dans ton `motif`{:class="block3myblocks"}. Tu peux réinitialiser la position et la taille de ton sprite quand tu le souhaites.

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

Sous ton bloc `quand le drapeau est cliqué`{:class="block3events"}, ajoute quelques **appels** supplémentaires à ton `motif`{:class="block3myblocks"}.

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
pattern repeat (6) size (10) move (45) turn (30) ::custom
pattern repeat (6) size (10) move (90) turn (30) ::custom
```

--- /task ---

## Now run your code

--- task ---

Click the green flag to see your mandala. Try different numbers in your `pattern`{:class="block3myblocks"} calls to change its shape.

--- /task ---

--- save ---
