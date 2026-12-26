## दुसरे मंडल तयार करा

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
तुमचे ऑप्टिमाइझ केलेले कोड ब्लॉक्स वापरून सहजपणे दुसरे मंडल तयार करा.
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![Scratch लायब्ररी मधून Earth कॉश्चुम.](images/earth_costume.png)

तुम्ही कोणता कॉश्चुम निवडला हे महत्वाचे नाही, परंतु तुम्ही तो **Vector** कॉश्चुम असल्याची आणि **Bitmap** कॉश्चुम नसल्याची खात्री करायला हवी. तुम्ही **Vector** कॉश्चुम निवडल्याचे सांगू शकता, तुम्हाला **Convert to Bitmap** नावाचे बटन दिसेल. **या बटनवर क्लिक करू नका**. तुम्ही कॉश्चुम निवडल्यास म्हणजेच **Bitmap**, तर तो डिलीट करा आणि दुसरा निवडा.

!['Convert to Bitmap' बटन.](images/convert_to_bitmap.png)

--- /task ---

--- task ---

कॉश्चुम मधून सर्व रंग काढा ज्यामुळे तुम्हाला केवळ आऊटलाईन मिळेल. पूर्ण कॉश्चुम निवडा आणि **Fill** **Saturation** हे `0` ला आणि **Outline** **Brightness** हे `0` ला बदला.

!['Earth' कॉश्चुम निवडला जात आहे, त्यानंतर 'Fill' आणि 'Outline' रंग बदलले जात आहे हे दाखवणारे ऍनिमेशन.](images/edit_costume.gif)

--- /task ---

--- task ---

हा कॉश्चुम डुप्लीकेट करा, आणि त्यानंतर प्रक्रिया पुन्हा करा, यावेळी रंग तुमच्या आवडीच्या गडद रंगात **Fill** करा.

![दोन Earth कॉश्चुम, एक पांढरा आणि दुसरा जांभळा.](images/earth_costumes.png)

--- /task ---

--- task ---

कॉश्चुमच्या तुम्हा स्वतःला वेगवेगळ्या स्टाईल देण्यासाठी वेगळ्या व्हेक्टर कॉश्चुमसह ही प्रक्रिया आणखी काही वेळा पुन्हा करा.

![पांढरा आणि जांभळा रंग भरलेले Earth, butterfly, आणि heart कॉश्चुम.](images/multiple_costumes.png)

--- /task ---

--- task ---

तुमच्या कॉश्चुमचा पुन्हा क्रम लावा, जेणेकरून सर्व पांढरा रंग भरलेले वरच्या भागात येतील, आणि रंग भरलेले सर्व खालच्या भागात येतील, परंतु तरीही त्याच क्रमात.

![पांढरे कॉश्चुम वर आणि रंगीत कॉश्चुम खाली, परंतु सारख्याच क्रमात कॉश्चुमचे ऍनिमेशन क्रमात ठेवले जात आहे.](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![shape स्प्राईट.](images/shape_sprite.png)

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
