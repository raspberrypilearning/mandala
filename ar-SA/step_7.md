## اختر الماندالا الخاصة بك

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
لكل شخص ما يميّزه. أتِح لمن يستخدم برنامج الماندالا الاختيار وفقًا لما يمنحه أكبر شعور بالسكينة.
</div>
<div>
![يؤدي اختيار الرقم 3 إلى رسم ماندالا على شكل فراشات.](images/mandala_demo.gif){:width="300px"}
</div>
</div>

## الخطوة 1

--- task ---

اطلب من اللاعب اختيار شكل عند النقر على العلم الأخضر. رقّم الخيارات بحسب ترتيب المظاهر البيضاء. استخدم `الإجابة`{:class="block3sensing"} لاختيار مظهر النمط.

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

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

## الخطوة 2

--- task ---

اجعل كل كائن مستنسخ ينتقل عند النقر عليه إلى المظهر الملوّن للشكل الذي اختاره اللاعب. أضف عدد المظاهر البيضاء إلى `الإجابة`{:class="block3sensing"}. في هذا المثال أربعة مظاهر بيضاء، لذا يقابل مظهر الفراشة رقم 3 مظهرها الملوّن رقم 7.

```blocks3
when this sprite clicked
+ switch costume to ((answer) + (4))
change [color v] effect by (25)
```

--- /task ---

## شغّل برنامجك الآن

--- task ---

انقر على العلم الأخضر وأدخل رقمًا من الخيارات الواردة في سؤالك. انقر على أحد الأشكال لتلوينه. جرّب مرة أخرى باستخدام رقم مختلف لترى ماندالا أخرى.

![ماندالا على شكل قلوب بعد أن نقر اللاعب على عدة قلوب لتلوينها.](images/coloured_mandala.png)

--- /task ---

--- save ---
