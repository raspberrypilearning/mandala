## استنسخ الأشكال لتكوين نمط

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
استنسخ الكائنات لتكوين نمط.
</div>
<div>
![رسم متحرك لنمط يتكرر عند النقر على العلم في سكراتش (Scratch).](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

افتح [مشروع سكراتش (Scratch) المبتدئ](https://scratch.mit.edu/projects/540476254/){:target="_blank"}. سيُفتح سكراتش (Scratch) في تبويب آخر في المتصفح.

إذا كنت تعمل وأنت غير متصل بالإنترنت، يمكنك تنزيل [المشروع المبتدئ](https://scratch.mit.edu/projects/540476254/){:target="_blank"}.

--- /task ---

--- task ---

انتقل إلى `لبناتي`{:class='block3myblocks'} وسمِّ مجموعتك البرمجية (أطلقنا عليها اسم `نمط:`{:class="block3myblocks"}). انقر على **إضافة نص** وسمّه `تكرار`{:class="block3myblocks"}. ثم انقر على **إضافة حقل - رقم أو نص** وأنشئ **معاملًا** باسم `تكرار`{:class="block3myblocks"}.


![رسم متحرك يوضح إضافة مجموعة برمجية من «لبناتي» ومعامل إضافي.](images/add-parameter.gif)

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

اسحب المعامل `تكرار`{:class='block3myblocks'} من `عرِّف نمط`{:class='block3myblocks'} إلى مجموعة الحلقة التكرارية `كرِّر`{:class='block3control'}.

![رسم متحرك يوضح سحب المعامل «تكرار» من مجموعة «عرِّف» إلى مجموعة «كرِّر».](images/use-repeat.gif)

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

أضف بعض الشيفرة إلى الحلقة التكرارية `كرِّر`{:class='block3myblocks'} في مجموعة `نمط`{:class='block3myblocks'}.

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

اضبط في مجموعة `نمط`{:class='block3myblocks'} قيمة `تكرار`{:class='block3myblocks'} ليُنفَّذ النمط عددًا من المرات `عند نقر العلم الأخضر`{:class='block3events'}.

![الكائن الذي يمثل الشكل.](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**اختبار:** انقر على العلم الأخضر لتشغيل برنامجك ورؤية النمط الناتج.

--- /task ---

سترى بداية نمط الماندالا. عندما تضيف إلى النمط مزيدًا من **المعاملات**، أي ما يحتاج إليه من مدخلات، ستنشئ الجزء الأول من الماندالا.

--- save ---
