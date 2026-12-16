## اختبار سريع

أجب عن السؤالين. سيتم توجيهك نحو الإجابة الصحيحة.

عندما تجيب على كل سؤال ، انقر فوق **تحقق من إجابتي**.

إستمتع!

--- question ---

---
legend: السؤال 1 من 2
---

في مشروعك، استخدمت النسخ لإنشاء أنماط. انظر الى تعريف `لبناتي`{: class = 'block3myblocks'}:

```blocks3
define pattern (repeat) (size) (move) (turn)
repeat (repeat)
change size by (size)
move (move) steps
turn cw (turn) degrees
create clone of (myself v)
```

هنا هو النمط الذي تم إنشاؤه. ![أربع بتلات متباعدة بشكل متساوٍ، تبدأ جميعها من نفس المركز. يزداد حجم كل بتلة.](images/quiz_1.png)

أي من الاستدعاءات التالية من شأنها إنشاء النمط أعلاه؟

--- choices ---

- ( )
```blocks3
when flag clicked
pattern (3) (10) (0) (90)::custom
```
  --- feedback ---

سيؤدي هذا إلى إنشاء ثلاث نسخ فقط، وهناك أربعة منها موضحة في الصورة.

  --- /feedback ---

- ( )

```blocks3
when flag clicked
pattern (4) (10) (100) (90)::custom
```

  --- feedback ---

وهذا من شأنه أن يجعل عملية الاستنساخ تتحرك بمقدار `100` خطوة، ولكن جميع النسخ الموجودة في الصورة لها نفس الإحداثيات `×` و `ص`.

  --- /feedback ---

- (x)

```blocks3
when flag clicked
pattern (4) (10) (0) (90)::custom
```

  --- feedback ---

نعم، هذا الكود ينشئ 4 بتلات، يزيد حجم كل منها بمقدار 10. تم تدوير كل بتلة بمقدار 90 درجة.

  --- /feedback ---

- ( )

```blocks3
when flag clicked
pattern (4) (10) (0) (360)::custom
```

  --- feedback ---

وهذا من شأنه أن يجعل المستنسخات تدور حول دائرة كاملة، لذا لن تتمكن إلا من رؤية نسخة كبيرة واحدة فقط.

  --- /feedback ---

--- /choices ---

--- /question ---
