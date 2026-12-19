## నమూనాను రూపొందించడానికి ఆకారాలను క్లోన్ చేయండి

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
నమూనాలను సృష్టించడానికి Clone sprite.
</div>
<div>
![Scratch లో ఫ్లాగ్‌ని క్లిక్ చేసినప్పుడు పునరావృతమయ్యే నమూనా యొక్క యానిమేషన్.](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

[Scratch స్టార్టర్ ప్రాజెక్ట్ ](https://scratch.mit.edu/projects/540476254/){:target="_blank"} ని తెరవండి. Scratch మరొక బ్రౌజర్ ట్యాబ్‌లో తెరవబడుతుంది.

మీరు ఆఫ్‌లైన్‌లో పని చేస్తుంటే, మీరు [స్టార్టర్ ప్రాజెక్ట్](https://scratch.mit.edu/projects/540476254/){:target="_blank"}ని డౌన్‌లోడ్ చేసుకోవచ్చు.

--- /task ---

--- task ---

`My Blocks`{:class='block3myblocks'}కి వెళ్లి మీ బ్లాక్‌లకు పేరు పెట్టండి (మనము దీనిని `pattern:`{:class="block3myblocks"} అని పిలుస్తాము). Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


!['My blocks' బ్లాక్ యొక్క యానిమేషన్ మరియు అదనపు పారామీటర్ జోడించబడుతోంది.](images/add-parameter.gif)

![Shape sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

`define pattern`{:class='block3myblocks'} నుంచి `repeat`{:class='block3myblocks'} పారామీటర్ ను `repeat`{:class='block3control'} లూప్ బ్లాకు లోనికి డ్రాగ్ చేయండి.

!['Repeat' పారామీటర్ ని 'define' బ్లాక్ నుండి మరియు 'repeat' బ్లాక్‌లోకి లాగినట్లు చూపుతున్న యానిమేషన్.](images/use-repeat.gif)

![Shape sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

మీ `pattern`{:class='block3myblocks'} యొక్క `repeat`{:class='block3myblocks'} లూప్‌లో కొంత కోడ్‌ని జోడించండి.

![Shape sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

`when flag clicked`{:class='block3events'} క్లిక్ చేసినపుడు, `pattern`{:class='block3myblocks'} ను అనేక సార్లు `repeat`{:class='block3myblocks'} కు తీసుకురండి.

![Shape sprite.](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**పరీక్ష:** మీ ప్రోగ్రామ్‌ని అమలు చేయడానికి ఆకుపచ్చ జెండాను క్లిక్ చేయడం ద్వారా మీ నమూనా ఎలా ఉందో చూడండి.

--- /task ---

మీరు mandala నమూనా యొక్క ప్రారంభాన్ని చూడాలి. మీ నమూనాకు మరిన్ని **parameters**, లేదా కావల్సినవి జోడించడం వలన మీ mandala లోని మొదటి భాగం సృష్టించబడుతుంది.

--- save ---
