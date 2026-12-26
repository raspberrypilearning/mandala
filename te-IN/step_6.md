## మరొక mandala ను సృష్టించండి

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
మీ ఆప్టిమైజ్ చేసిన కోడ్ బ్లాక్‌లను ఉపయోగించి మరొక mandala ని సులభంగా సృష్టించండి.
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![Scratch లైబ్రరీ నుండి Earth costume.](images/earth_costume.png)

మీరు ఏ costumeని ఎంచుకున్నారనేది ముఖ్యం కాదు, కానీ అది **Vector** costume అని మరియు **Bitmap** costume కాదని మీరు నిర్ధారించుకోవాలి. మీరు **Convert to Bitmap** అనే బటన్‌ను చూస్తారు కాబట్టి మీరు **Vector** costume ఎంచుకున్నారని చెప్పవచ్చు. **ఈ బటన్‌ని క్లిక్ చేయవద్దు**. మీరు **Bitmap** costume ని ఎంచుకున్నట్లయితే, దానిని తొలగించి, మరొక దానిని ఎంచుకోండి.

!['Convert to Bitmap' బటన్.](images/convert_to_bitmap.png)

--- /task ---

--- task ---

దుస్తులు నుండి అన్ని రంగులను తీసివేయండి, తద్వారా మీరు కేవలం అవుట్‌లైన్‌ను పొందుతారు. మొత్తం costume ని ఎంచుకుని, **Fill** **Saturation** ను `0` కి మరియు **Outline** **Brightness** ను `0`కి మార్చండి.

!['Earth' costume ఎంపిక చేయబడిందని, ఆపై 'Fill' మరియు 'Outline' రంగులు మార్చబడుతున్నాయని చూపుతున్న యానిమేషన్.](images/edit_costume.gif)

--- /task ---

--- task ---

ఈ costume లను డూప్లికేట్ చేసి, ఆపై ప్రక్రియను పునరావృతం చేయండి, ఈసారి **Fill** రంగును మీకు నచ్చిన ముదురు రంగుకు మారుస్తుంది.

![రెండు Earth costume లు, ఒకటి తెలుపు రంగులో మరియు మరొకటి ఊదా రంగులో ఉన్నాయి.](images/earth_costumes.png)

--- /task ---

--- task ---

విభిన్న వెక్టార్ costume లతో ఈ ప్రక్రియను మరికొన్ని సార్లు పునరావృతం చేయండి, మీకు విభిన్న శైలుల costume లు లభిస్తాయి.

![భూమి, సీతాకోకచిలుక మరియు హృదయపు costume లు తెలుపు మరియు ఊదా రంగులతో చూపబడ్డాయి.](images/multiple_costumes.png)

--- /task ---

--- task ---

మీ costume ల యొక్క క్రమాన్ని మార్చుకోండి, తద్వారా తెలుపు రంగుతో నిండినవి ఎగువన ఉంటాయి మరియు రంగులతో నిండినవి క్రిందికి ఉంటాయి, కానీ ఇప్పటికీ అదే క్రమంలో ఉంటాయి.

![కాస్ట్యూమ్‌ల యానిమేషన్ క్రమంలో ఉంచబడింది, పైభాగంలో తెల్లని దుస్తులు మరియు రంగులు మరింత క్రిందికి ఉంటాయి, కానీ అదే క్రమంలో ఉంటాయి.](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![Shape sprite.](images/shape_sprite.png)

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
