## Créer un autre mandala

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Crée un autre mandala facilement en utilisant tes blocs de code optimisés.
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![Le costume "Terre" de la bibliothèque Scratch.](images/earth_costume.png)

Le costume que tu choisis n'a pas d'importance, mais tu dois t'assurer que c'est un costume **Vectoriel** et non un costume **Bitmap**. Tu pourras savoir si tu as choisi un costume **Vectoriel**, car tu verras un bouton intitulé **Convertir en bitmap**. **Ne clique pas sur ce bouton**. Si tu as sélectionné un costume qui est un **Bitmap**, alors supprime-le et choisis-en un autre.

![Le bouton "Convertir en bitmap".](images/convert_to_bitmap.png)

--- /task ---

--- task ---

Enlève toute la couleur du costume pour n'obtenir que le contour. Sélectionne l'ensemble du costume et modifie le **Remplissage** **Saturation** à `0` et le **Contour** **Luminosité** à `0`.

![Animation montrant le costume "Terre" en cours de sélection, puis les couleurs "Remplissage" et "Contour" en cours de changement.](images/edit_costume.gif)

--- /task ---

--- task ---

Duplique ce costume, puis répète le processus, en changeant cette fois la couleur **Remplissage** par une couleur sombre de ton choix.

![Les deux costumes "Terre", l'un rempli de blanc et l'autre de violet.](images/earth_costumes.png)

--- /task ---

--- task ---

Répète ce processus plusieurs fois avec différents costumes vectoriels, pour avoir différents styles de costumes.

![Les costumes Terre, papillon et cœur sont présentés avec des remplissages blancs et violets.](images/multiple_costumes.png)

--- /task ---

--- task ---

Réorganise tes costumes, de sorte que tous ceux qui sont remplis de blanc soient en haut, et que ceux qui sont remplis de couleurs soient plus bas, mais toujours dans le même ordre.

![Animation des costumes placés dans l'ordre, avec les costumes blancs en haut et les costumes de couleur plus bas, mais dans le même ordre.](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![Le sprite "Forme".](images/shape_sprite.png)

```blocks3
when this sprite clicked
+ switch costume to (Earth2 v)
change [color v] effect by (25)
```

--- /task ---

## Now run your code

--- task ---

Click the green flag to draw your new shape. Click a clone to colour it, then click it again to change its colour.

--- /task ---

--- save ---
