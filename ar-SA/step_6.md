## أنشئ ماندالا أخرى

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
قم بإنشاء ماندالا أخرى بسهولة باستخدام كتل التعليمات البرمجية المحسنة.
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![زي الأرض من مكتبة سكراتش.](images/earth_costume.png)

لا يهم الزي الذي تختاره، ولكن يجب عليك التأكد من أنه زي **Vector** وليس زي **Bitmap**. يمكنك معرفة أنك اخترت زي **Vector** ، حيث سترى زرًا يحمل الاسم **Convert to Bitmap**. **لا تنقر هذا الزر**. إذا قمت بتحديد زي يمثل **Bitmap**، فاحذفه واختر زيًا آخر.

![زر "التحويل إلى رسم متجه".](images/convert_to_bitmap.png)

--- /task ---

--- task ---

قم بإزالة كل الألوان من الزي حتى تحصل على المخطط التفصيلي فقط. حدد الزي بالكامل وقم بتغيير **ملء** **التشبع** إلى `0` والمخطط التفصيلي **** **السطوع** إلى `0`.

![رسم متحرك يوضح اختيار زي "الأرض"، ثم تغيير ألوان "الملء" و"المخطط التفصيلي".](images/edit_costume.gif)

--- /task ---

--- task ---

قم بتكرار هذا الزي، ثم كرر العملية، هذه المرة قم بتغيير اللون **املأ** إلى لون داكن من اختيارك.

![زيا الأرض، أحدهما مملوء باللون الأبيض والآخر باللون الأرجواني.](images/earth_costumes.png)

--- /task ---

--- task ---

كرر هذه العملية عدة مرات مع أزياء متجهة مختلفة، لتمنح نفسك أنماطًا مختلفة من الأزياء.

![تظهر أزياء الأرض والفراشة والقلب بتعبئة بيضاء وأرجوانية.](images/multiple_costumes.png)

--- /task ---

--- task ---

إعادة ترتيب الأزياء الخاصة بك، بحيث تكون جميع المملوءة بالبيض في الأعلى، وتلك المملوءة بالألوان في ألأدنى ، ولكنها لا تزال بنفس الترتيب.

![يتم ترتيب الرسوم المتحركة للأزياء، بحيث تكون الأزياء البيضاء في الأعلى والأزياء الملونة في الأسفل، ولكن بنفس الترتيب.](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![الكائن الشكل.](images/shape_sprite.png)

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
