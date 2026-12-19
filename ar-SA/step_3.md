## اصنع ماندالة

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
إنشاء المزيد من الأنماط لعمل ماندالة!
</div>
<div>
! [رسم متحرك يظهر نمطًا أكثر تعقيدًا يبدأ بالتشكل عند النقر على العلم.] (images / step_3.gif) {: width = "300px"}
</div>
</div>

--- task ---

انقر باليمين على مجموعتك `تعريف نمط`{:class="block3myblocks"} ثم اختر **عدل** لإضافة أنماط أكثر.

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![رسم متحرك يظهر تعديل "مجموعتي" لإضافة أنماط زائدة.](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![الكائن الشكل.](images/shape_sprite.png)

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

**اختبار:** انظر لمظهر نمطك بالضغط على العلم الأخضر لتشغيل برنامجك. لا تبدو مثل ماندالا حتى الآن! هل يمكنك التفكير في كيفية جعل النمط دائريًا؟

--- /task ---

--- task ---

أضف إدخالًا آخرا يسمى `دور`{: class = "block3myblocks"}. ثم، مثلما تحرك مستنسخك، يمكنك تدويره كذلك.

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

حاول التلاعب بالرقم في `النمط`{:class="block3myblocks"}. يمكنك إعادة تعيين موضع وحجم كائنك، أي وقت أردت.

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

أسفل المجموعة `وضعية العلم منقور`{: class = "block3events"}، أضف بضع **تكرارات** أخرى إلى `نمطك`: class = "block3myblocks"}.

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
