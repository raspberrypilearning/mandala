## Maak een mandala

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Maak meer patronen om een mandala te maken!
</div>
<div>
![Animatie met een ingewikkelder patroon dat begint te ontstaan wanneer op de vlag wordt geklikt.](images/step_3.gif){:width="300px"}
</div>
</div>

--- task ---

Klik met de rechtermuisknop op het `definieer patroon`{:class="block3myblocks"} blok en kies **Bewerk** om meer parameters toe te voegen.

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![Animatie die de bewerking van 'mijn blokken' laat zien om extra parameters toe te voegen.](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![De vorm sprite.](images/shape_sprite.png)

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

**Test:** Bekijk hoe je patroon eruit ziet door op de groene vlag te klikken om je programma uit te voeren. Het ziet er nog niet uit als een mandala! Kun je bedenken hoe je het patroon rond zou kunnen maken?

--- /task ---

--- task ---

Voeg nog een invoer toe met de naam `draai`{:class="block3myblocks"}. Dan kun je niet alleen je kloon bewegen, maar ook draaien.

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

Probeer met verschillende nummers in je `patroon`{:class="block3myblocks"} te spelen. Je kunt de positie en grootte van je sprite op elk gewenst moment resetten.

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

Voeg onder je `wanneer op de vlag wordt geklikt`{:class="block3events"} blok een paar **aanroepen** toe aan je `patroon`{:class="block3myblocks"}.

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
