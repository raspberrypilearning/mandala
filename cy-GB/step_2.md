## Clonio siapiau i wneud patrwm

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Clonio siapiau i wneud patrwm.
</div>
<div>
![Animeiddiad o batrwm yn cael ei ailadrodd pan fydd y faner yn cael ei chlicio yn Scratch.](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

Agora [brosiect cychwyn arni gyda Scratch](https://scratch.mit.edu/projects/540476254/){:target="_blank"}. Bydd Scratch yn agor mewn tab arall ar y porwr.

Os wyt ti'n gweithio heb gyswllt, gelli lawrlwytho'r prosiect [cychwyn arni](https://scratch.mit.edu/projects/540476254/){:target = "_blank"}.

--- /task ---

--- task ---

Cer i `My Blocks`{:class='block3myblocks'} ac enwa dy flociau (rydym wedi eu galw'n `patrwm:`{:class="block3myblocks"}). Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


![Animeiddiad o floc 'fy mlociau' a pharamedr ychwanegol yn cael ei ychwanegu.](images/add-parameter.gif)

![Corlun siâp.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

Llusga'r paramedr `ailadrodd`{:class='block3myblocks'} o `diffinio patrwm`{:class='block3myblocks'} i mewn i floc dolen `ailadrodd`{:class='block3control'}.

![Animeiddiad yn dangos y paramedr 'ailadrodd' yn cael ei lusgo o'r bloc 'diffinio' ac i mewn i'r bloc 'ailadrodd'.](images/use-repeat.gif)

![Corlun siâp.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

Ychwanega ychydig o god i ddolen `ailadrodd`{:class='block3myblocks'} o dy batrwm ``{:class='block3myblocks'}.

![Corlun siâp.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

Cael y patrwm ``{:class='block3myblocks'} i `ailadrodd`{:class='block3myblocks'} nifer o weithiau `pan glicir ar y faner`{:class='block3events'}.

![Corlun siâp.](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**Profi:** Gelli weld sut olwg sydd ar dy batrwm trwy glicio ar y faner werdd i redeg dy raglen.

--- /task ---

Dylet weld dechrau patrwm mandala. Bydd ychwanegu mwy o **baramedrau**, neu ofynion, at dy batrwm yn creu rhan gyntaf dy fandala.

--- save ---
