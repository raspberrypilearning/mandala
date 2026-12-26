## Maak een patroon door vormen te klonen

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Kloon sprites om een patroon te maken.
</div>
<div>
![Animatie van een patroon dat wordt herhaald wanneer op de vlag wordt geklikt in Scratch.](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

Open [het Scratch-starter project](https://scratch.mit.edu/projects/540476254/){:target="_blank"}. Scratch wordt in een nieuw browsertabblad geopend.

Als je offline werkt, kun je het [starter project](https://scratch.mit.edu/projects/540476254/){:target="_blank"} downloaden.

--- /task ---

--- task ---

Ga naar `Mijn blokken`{:class='block3myblocks'} en geef je blokken een naam (we hebben het `patroon:`{:class="block3myblocks"} genoemd). Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


![Animatie van een 'mijn blokken' blok en een extra parameter die wordt toegevoegd.](images/add-parameter.gif)

![De vorm sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

Sleep de `herhaal`{:class='block3myblocks'} parameter van `definieer patroon`{:class='block3myblocks'} naar een `herhaal`{:class='block3control'} lusblok.

![Animatie die de 'herhaal' parameter laat zien die van het 'definieer' blok naar het 'herhaal' blok wordt gesleept.](images/use-repeat.gif)

![De vorm sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

Voeg wat code toe aan de `herhaal`{:class='block3myblocks'} lus van je `patroon`{:class='block3myblocks'}.

![De vorm sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

Laat het `patroon`{:class='block3myblocks'} een aantal keer `herhalen`{:class='block3myblocks'} wanneer op de vlag wordt geklikt</code>{:class='block3events'}.

![De vorm sprite.](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**Test:** Bekijk hoe je patroon eruit ziet door op de groene vlag te klikken om je programma uit te voeren.

--- /task ---

Je zou het begin van een mandala patroon moeten zien. Door meer **parameters** of vereisten aan je patroon toe te voegen, wordt het eerste deel van je mandala gemaakt.

--- save ---
