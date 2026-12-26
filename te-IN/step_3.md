## Mandala ను తయారు చేయండి

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Mandala ని తయారు చేయడానికి మరిన్ని నమూనాలను సృష్టించండి!
</div>
<div>
![ఫ్లాగ్‌ను క్లిక్ చేసినప్పుడు ఏర్పడటం ప్రారంభమయ్యే మరింత సంక్లిష్టమైన నమూనాను చూపుతున్న యానిమేషన్.](images/step_3.gif){:width="300px"}
</div>
</div>

--- task ---

మరిన్ని పారామీటర్ లను జోడించడానికి మీ `define pattern`{:class="block3myblocks"} బ్లాక్‌పై రైట్ క్లిక్ చేసి, **Edit** ని ఎంచుకోండి.

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![అదనపు పారామీటర్ లను జోడించడానికి 'my blocks' సవరణను చూపుతున్న యానిమేషన్.](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![Shape sprite.](images/shape_sprite.png)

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

**పరీక్ష:** మీ ప్రోగ్రామ్‌ని అమలు చేయడానికి ఆకుపచ్చ జెండాను క్లిక్ చేయడం ద్వారా మీ నమూనా ఎలా ఉందో చూడండి. ఇది ఇంకా mandala లా కనిపించడం లేదు! మీరు నమూనాను వృత్తాకారంగా ఎలా తయారు చేయవచ్చో ఆలోచించగలరా?

--- /task ---

--- task ---

`turn`{:class="block3myblocks"} అని పిలువబడే మరొక ఇన్‌పుట్‌ని జోడించండి. అప్పుడు, అలాగే మీ క్లోన్‌ను కదిలించడంతోపాటు, మీరు దాన్ని కూడా తిప్పవచ్చు.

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

మీ `pattern`{:class="block3myblocks"}లోని విభిన్న సంఖ్యలతో ఆడటానికి ప్రయత్నించండి. మీరు ఎప్పుడైనా మీ sprite యొక్క స్థానం మరియు పరిమాణాన్ని రీసెట్ చేయవచ్చు.

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

`when flag clicked`{:class="block3events"} బ్లాక్ కింద, మీ `pattern`{:class="block3myblocks"} కి మరికొన్ని **calls** ను జోడించండి.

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
