## أنشئ ماندالا

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
أنشئ المزيد من الأنماط لتكوين ماندالا!
</div>
<div>
![رسم متحرك يوضح بدء تشكّل نمط أكثر تعقيدًا عند النقر على العلم.](images/step_3.gif){:width="300px"}
</div>
</div>

--- task ---

انقر بزر الفأرة الأيمن على المجموعة البرمجية `عرِّف نمط`{:class="block3myblocks"} واختر **تعديل** لإضافة المزيد من المعاملات.

--- /task ---

--- task ---

ابدأ بإضافة نص `الحجم`{:class="block3myblocks"} وحقل باسم `الحجم`{:class="block3myblocks"}. ثم أضف نص `الحركة`{:class="block3myblocks"} وحقلًا بالاسم نفسه.

![رسم متحرك يوضح تحرير «لبناتي» لإضافة معاملات أخرى.](images/edit-parameter.gif)

--- /task ---

--- task ---

أضف المجموعات البرمجية التالية إلى النص البرمجي:

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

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

**اختبار:** انقر على العلم الأخضر لتشغيل برنامجك ورؤية النمط الناتج. لا يشبه النمط الماندالا بعد! هل يمكنك التفكير في طريقة لجعل النمط دائريًا؟

--- /task ---

--- task ---

أضف حقلًا آخر باسم `الدوران`{:class="block3myblocks"}. يمكنك بعد ذلك تدوير الكائن المستنسخ إلى جانب تحريكه.

--- /task ---

--- task ---

أضف الحقل الجديد إلى برنامجك:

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

جرّب قيمًا مختلفة في مجموعة `نمط`{:class="block3myblocks"}. يمكنك إعادة ضبط موضع الكائن وحجمه في أي وقت.

![تُظهر خصائص الكائن أن حجمه 100% وأن قيمتَي x وy تساويان 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

أضف أسفل مجموعة `عند نقر العلم الأخضر`{:class="block3events"} بعض **الاستدعاءات** الأخرى للمجموعة `نمط`{:class="block3myblocks"}.

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
pattern repeat (6) size (10) move (45) turn (30) ::custom
pattern repeat (6) size (10) move (90) turn (30) ::custom
```

--- /task ---

## شغّل برنامجك الآن

--- task ---

انقر على العلم الأخضر لترى الماندالا الخاصة بك. جرّب أعدادًا مختلفة عند استدعاء مجموعة `نمط`{:class="block3myblocks"} لتغيير شكل الماندالا.

--- /task ---

--- save ---
