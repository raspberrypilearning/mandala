## Maak nog een mandala

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Je kan nu heel gemakkelijk nog een mandala maken met je geoptimaliseerde codeblokken.
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![Het Earth-uiterlijk uit de Scratch-bibliotheek.](images/earth_costume.png)

Het maakt niet uit welk uiterlijk je kiest, maar je moet ervoor zorgen dat het een **Vector** uiterlijk is en geen **Bitmap** uiterlijk. Je kunt zien dat je een **Vector** uiterlijk hebt gekozen, omdat je een knop ziet met de naam **zet om naar bitmap**. **Klik niet op deze knop**. Als je een uiterlijk hebt geselecteerd dat een **Bitmap** is, verwijder het dan en kies een ander.

![De knop 'converteren naar bitmap'.](images/convert_to_bitmap.png)

--- /task ---

--- task ---

Verwijder alle kleur uit het uiterlijk zodat je alleen de omtrek krijgt. Selecteer het hele uiterlijk en wijzig de **vulling** **Verzadiging** in `0` en de **Omtrek** **helderheid** in `0`.

![Animatie die het 'Earth'-uiterlijk laat zien dat wordt geselecteerd, en vervolgens de 'Vulling'- en 'omtrek'-kleuren die worden veranderd.](images/edit_costume.gif)

--- /task ---

--- task ---

Kopieer dit uiterlijk en herhaal het proces, deze keer om de **vulling** kleur te veranderen in een donkere kleur naar keuze.

![De twee Earth uiterlijken, de ene in het wit gevuld en de andere in paars.](images/earth_costumes.png)

--- /task ---

--- task ---

Herhaal dit proces nog een paar keer met verschillende vector kostuums, zodat je straks uit verschillende stijlen van uiterlijken kan kiezen.

![Earth-, vlinder- en hartkostuums met witte en paarse vullingen.](images/multiple_costumes.png)

--- /task ---

--- task ---

Verander de volgorde van je kostuums, zodat alle met wit gevulde kostuums aan de bovenkant staan, en de met kleuren gevulde kostuums lager zijn, maar nog steeds in dezelfde volgorde.

![Animatie van de uiterlijken die op volgorde worden geplaatst, met de witte uiterlijken aan de bovenkant en de gekleurde uiterlijken verder aan de onderkant, maar in dezelfde volgorde.](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![De vorm sprite.](images/shape_sprite.png)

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
