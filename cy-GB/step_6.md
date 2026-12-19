## Creu mandala arall

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Crea mandala arall yn hawdd gan ddefnyddio dy flociau cod wedi'u hoptimeiddio.
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![Gwisg Earth o lyfrgell Scratch.](images/earth_costume.png)

Nid oes ots pa wisg y byddi di'n ei dewis, ond dylet sicrhau mai gwisg **Vector** ydyw ac nid gwisg **Bitmap**. Gelli ddweud dy fod wedi dewis gwisg **Fector**, oherwydd fe weli fotwm wedi'i labelu **Trosi i Bitmap**. **Paid â chlicio ar y botwm hwn**. Os wyt ti wedi dewis gwisg sy'n un **Bitmap**, yna dilëa hi a dewisa un arall.

![Y botwm 'Trosi i Bitmap'.](images/convert_to_bitmap.png)

--- /task ---

--- task ---

Tynna'r holl liw o'r wisg fel dy fod yn cael yr amlinelliad yn unig. Dewisa'r wisg gyfan a newidia **Dirlawnder** y **Llanw** i `0` a **Disgleirdeb** yr **Amlinelliad** i `0`.

![Animeiddiad yn dangos gwisg 'Earth' yn cael ei dewis, yna'r lliwiau 'Llanw' ac 'Amlinelliad' yn cael eu newid.](images/edit_costume.gif)

--- /task ---

--- task ---

Dyblyga'r wisg hon, ac yna ailadrodda'r broses, y tro hwn gan newid y lliw **Llanw** i liw tywyll o dy ddewis.

![Y ddwy wisg Earth, un wedi'i llenwi mewn gwyn a'r llall mewn porffor.](images/earth_costumes.png)

--- /task ---

--- task ---

Ailadrodda'r broses hon ychydig rhagor o weithiau gyda gwisgoedd vector gwahanol, i roi gwahanol arddulliau o wisgoedd i ti dy hun.

![Gwisgoedd earth, pili-pala, a chalon wedi'u dangos gyda llenwadau gwyn a phorffor.](images/multiple_costumes.png)

--- /task ---

--- task ---

Ail-drefna dy wisgoedd, fel bod pob un wedi'i lenwi â gwyn ar y brig, a'r rhai sydd wedi'u llenwi â lliwiau yn is i lawr, ond yn dal yn yr un drefn.

![Animeiddiad o'r gwisgoedd yn cael eu gosod mewn trefn, gyda'r gwisgoedd gwyn ar y brig a'r rhai lliw ymhellach i lawr, ond yn yr un drefn.](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![Corlun siâp.](images/shape_sprite.png)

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
