## هيّئ كائنك

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
هيّئ الكائن لإعادة ضبط الماندالا.
</div>
<div>
![](images/step_4.gif){:width="300px"}
</div>
</div>

--- task ---

استخدم قائمة `لبناتي`{:class="block3myblocks"} لإنشاء مجموعة برمجية جديدة باسم `تهيئة`{:class="block3myblocks"}.

ينبغي أن تحتوي المجموعة البرمجية على أربعة معاملات: `الحجم`{:class="block3myblocks"}، و`الشبح`{:class="block3myblocks"}، و`ص`{:class="block3myblocks"}، و`الحركة`{:class="block3myblocks"}.

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

```blocks3
define setup: size (size) ghost (ghost) y (y) move (move)
```

--- /task ---

--- task ---

أضف الآن بعض المجموعات البرمجية لضبط مظهر الكائن وموضعه.

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

```blocks3
define setup: size (size) ghost (ghost) y (y) move (move)
+ set size to (size) %
+ set [ghost v] effect to (ghost)
+ go to x: (0) y: (0)
+ point in direction (90)
+ change y by (y)
+ move (move) steps
```

--- /task ---

--- task ---

لم تستخدم بعد المجموعة البرمجية التي أنشأتها في `لبناتي`{:class="block3myblocks"}، لذا لن تؤثر في النمط. أضف المقطع البرمجي إلى مجموعة `تهيئة`{:class="block3myblocks"} بحيث يُنفَّذ بمجرد النقر على العلم.

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

```blocks3
when flag clicked
+ setup: size (60) ghost (50) y (10) move (10) ::custom
pattern: repeat (3) size (10) move (5) turn (60) ::custom
pattern: repeat (5) size (10) move (45) turn (30) ::custom
pattern: repeat (6) size (10) move (90) turn (30) ::custom
```

--- /task ---

--- task ---

**اختبر** برنامجك بالنقر على العلم وملاحظة النمط الناتج. ثم غيّر قيم المعاملات حتى تحصل على نمط يعجبك.

--- /task ---

--- task ---

لا يزال الكائن الأصلي (وليس الكائنات المستنسخة منه) ظاهرًا؛ يمكنك إخفاؤه في النهاية، لكن عليك إظهاره في البداية.

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

```blocks3
when flag clicked
+ show
setup: size (60) ghost (50) y (10) move (10) ::custom
pattern: repeat (3) size (10) move (5) turn (60) ::custom
pattern: repeat (5) size (10) move (45) turn (30) ::custom
pattern: repeat (6) size (10) move (90) turn (30) ::custom
+ hide
```

--- /task ---

--- save ---
