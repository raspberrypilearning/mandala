## एक और मंडला बनाएं

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
अपने अनुकूलित कोड ब्लॉक का उपयोग करके आसानी से एक और मंडला बनाएं।
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![Scratch लाइब्रेरी से Earth की पोशाक।](images/earth_costume.png)

इससे कोई फर्क नहीं पड़ता कि आप कौन सी पोशाक चुनते हैं, लेकिन आपको यह सुनिश्चित करना चाहिए कि यह **Vector** पोशाक है न कि **Bitmap** पोशाक। आप बता सकते हैं कि आपने  **Vector**  पोशाक  चुनी है  जैसे  ही  आपको  **Convert to Bitmap** लेबल वाला एक बटन दिखाई देगा। **इस बटन को क्लिक न करें**. यदि आपने एक पोशाक का चयन किया है जो कि **Bitmap**, है तो उसे हटा दें और दूसरी चुनें।

!['Convert to Bitmap' बटन।](images/convert_to_bitmap.png)

--- /task ---

--- task ---

पोशाक से सभी रंग हटा दें ताकि आपको केवल रूपरेखा मिल सके। संपूर्ण पोशाक का चयन करें और **Fill** **Saturation** को `0` में बदलें और **Outline** **Brightness** को `0` में।

!['Earth' पोशाक का चयन करने वाला एनिमेशन, फिर 'Fill' और 'Outline' के रंग बदले जा रहे हैं।](images/edit_costume.gif)

--- /task ---

--- task ---

इस पोशाक की नकल करें, और फिर इस प्रक्रिया को दोहराएं, इस बार **Fill** रंग को अपनी पसंद के गहरे रंग में बदलें।

![पृथ्वी की दो पोशाकें, एक सफेद और दूसरी बैंगनी रंग की।](images/earth_costumes.png)

--- /task ---

--- task ---

अपने आप को विभिन्न शैलियों की पोशाक देने के लिए, विभिन्न वेक्टर परिधानों के साथ इस प्रक्रिया को कुछ और बार दोहराएं।

![पृथ्वी, तितली, और हृदय की पोशाक को सफेद और बैंगनी रंग से दिखाया गया है।](images/multiple_costumes.png)

--- /task ---

--- task ---

अपनी पोशाक को फिर से व्यवस्थित करें, ताकि सभी सफेद रंग से भरे हुए शीर्ष पर हों, और जो रंगों से भरे हुए हैं वे नीचे हैं, लेकिन फिर भी उसी क्रम में हों।

![पोशाकों का एनिमेशन क्रम में रखा जा रहा है, जिसमें सबसे ऊपर सफेद पोशाक और रंगीन वाले नीचे हैं, लेकिन उसी क्रम में।](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![shape स्प्राइट।](images/shape_sprite.png)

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
