## Επίλεξε το μάνταλά σου

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Κάθε άνθρωπος είναι διαφορετικός. Δώσε στο άτομο που χρησιμοποιεί το πρόγραμμα μάνταλά σου μια επιλογή με βάση αυτό που βρίσκει πιο χαλαρωτικό.
</div>
<div>
![Choosing 3 draws a butterfly mandala.](images/mandala_demo.gif){:width="300px"}
</div>
</div>

## Step 1

--- task ---

Ask the player to choose a shape when the green flag is clicked. Number the choices in the same order as your white costumes. Use the `answer`{:class="block3sensing"} to choose the costume for the pattern.

![Το αντικείμενο σχήματος.](images/shape_sprite.png)

```blocks3
when flag clicked
+ hide
+ ask [What feels most peaceful to you today? (1) abstract shapes (2) the earth (3) butterflies (4) love] and wait
+ switch costume to (answer)
show
setup: size (60) ghost (50) y (10) move (10) ::custom
pattern: repeat (3) size (10) move (5) turn (60) ::custom
pattern: repeat (5) size (10) move (45) turn (30) ::custom
pattern: repeat (6) size (10) move (90) turn (30) ::custom
hide
```

--- /task ---

## Step 2

--- task ---

Make each clicked clone switch to the coloured version of the player's shape. Add the number of white costumes to the `answer`{:class="block3sensing"}. The example has four white costumes, so butterfly number 3 has its coloured partner at number 7.

```blocks3
when this sprite clicked
+ switch costume to ((answer) + (4))
change [color v] effect by (25)
```

--- /task ---

## Now run your code

--- task ---

Click the green flag and enter a number from your question. Click a shape to colour it. Try again with a different number to see another mandala.

![A heart mandala after the player has clicked several hearts to colour them.](images/coloured_mandala.png)

--- /task ---

--- save ---
