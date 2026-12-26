## اختبار سريع

أجب عن السؤالين. توجد تلميحات ترشدك إلى الإجابة الصحيحة.

بعد الإجابة عن كل سؤال، انقر على **تحقق من الإجابة**.

استمتع!

--- question ---

---
legend: السؤال 1 من 2
---

استخدمت في مشروعك الكائنات المستنسخة لإنشاء الأنماط. انظر إلى التعريف التالي لمجموعة من `لبناتي`{:class='block3myblocks'}:

```blocks3
define pattern (repeat) (size) (move) (turn)
repeat (repeat)
change size by (size)
move (move) steps
turn cw (turn) degrees
create clone of (myself v)
```

إليك نمطًا جرى إنشاؤه. ![أربع بتلات متباعدة بالتساوي، تبدأ كلها من المركز نفسه. يزداد حجم كل بتلة.](images/quiz_1.png)

أيّ الاستدعاءات التالية سينشئ النمط الموضّح أعلاه؟

--- choices ---

- ( )
```blocks3
when flag clicked
pattern (3) (10) (0) (90)::custom
```
  --- feedback ---

سينشئ هذا ثلاثة كائنات مستنسخة فقط، بينما تظهر أربعة في الصورة.

  --- /feedback ---

- ( )

```blocks3
when flag clicked
pattern (4) (10) (100) (90)::custom
```

  --- feedback ---

سيؤدي هذا إلى تحريك الكائن المستنسخ `100` خطوة، لكن جميع الكائنات المستنسخة في الصورة تقع عند الإحداثيين `س` و`ص` نفسيهما.

  --- /feedback ---

- (x)

```blocks3
when flag clicked
pattern (4) (10) (0) (90)::custom
```

  --- feedback ---

نعم، ينشئ هذا المقطع البرمجي 4 بتلات، ويزداد حجم كل منها بمقدار 10. دارت كل بتلة 90 درجة.

  --- /feedback ---

- ( )

```blocks3
when flag clicked
pattern (4) (10) (0) (360)::custom
```

  --- feedback ---

سيؤدي هذا إلى تدوير الكائنات المستنسخة دورة كاملة، لذا لن ترى سوى كائن مستنسخ كبير واحد.

  --- /feedback ---

--- /choices ---

--- /question ---
