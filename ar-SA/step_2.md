## استنسخ الأشكال لعمل نمط

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
استنسخ الكائنات لعمل نمط.
</div>
<div>
![رسم متحرك لنمط يتكرر عند ضغط العلم الأخضر في سكراتش.](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

افتح [ مشروع المبتدئ لسكراتش](https://scratch.mit.edu/projects/540476254/){:target="_blank"}. سيتم فتح Scratch في علامة تبويب متصفح أخرى.

إذا كنت تعمل دون اتصال ، يمكنك تنزيل [مشروع المبتدئ](https://scratch.mit.edu/projects/540476254/){: target = "_ blank"}.

--- /task ---

--- task ---

اذهب إلى `مجموعتي`{:class='block3myblocks'} و سم مجموعاتك ( سميناها `نمط`{:class="block3myblocks"}). Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


![رسم متحرك ل مجموعة 'مجموعتي' و خيار إضافي أُضيف.](images/add-parameter.gif)

![الكائن الشكل.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

اسحب خيار `كرر`{:class='block3myblocks'} من`عرف نمط`{:class='block3myblocks'} إلى مجموعة `كرر`{:class='block3control'} الحلقية.

![رسم متحرك يعرض خيار "كرر" يُسحب من مجموعة "تعريف" ثم إلى مجموعة "كرر".](images/use-repeat.gif)

![الكائن الشكل.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

أضف بعض الأكواد لحلقة `كرر`{:class='block3myblocks'} تبع `نمط`{:class='block3myblocks'} خاصتك.

![الكائن الشكل.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

اجعل `النمط`{:class='block3myblocks'} `يتكرر`{:class='block3myblocks'} عددا من المرات `عند نقر العلم الأخضر`{:class='block3events'}.

![الكائن الشكل.](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**اختبار:** انظر لمظهر نمطك بالضغط على العلم الأخضر لجعل البرنامج يشتغل.

--- /task ---

يفترض رؤيتك بداية نمط ماندالة. إضافة **خيارات** أكثر، أو متطلبات، لنمطك سيخلق الجزء الأول لماندالتك.

--- save ---
