## आकृतियों को एक पैटर्न बनाने के लिए क्लोन करें

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
एक पैटर्न बनाने के लिए स्प्राइट को क्लोन करें
</div>
<div>
![Scratch में ध्वज को क्लिक करने पर दोहराए जा रहे पैटर्न का एनिमेशन.](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

[Scratch स्टार्टर प्रोजेक्ट](https://scratch.mit.edu/projects/540476254/){:target="_blank"} खोलें। Scratch दूसरे ब्राउज़र टैब में खुलेगा।

यदि आप ऑफ़लाइन काम कर रहे हैं, तो [प्रोजेक्ट स्टार्टर फ़ाइल](https://scratch.mit.edu/projects/540476254/){:target="_blank"} डाउनलोड करें

--- /task ---

--- task ---

`My Blocks`{:class='block3myblocks'} पर जाएं और अपने ब्लॉक्स को नाम दें (हमने इसे `pattern:`{:class="block3myblocks"} नाम दिया है)। Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


![एक 'my blocks' ब्लॉक का एनिमेशन और एक अतिरिक्त पैरामीटर जोड़ा जा रहा है।](images/add-parameter.gif)

![shape स्प्राइट।](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

`define pattern`{:class='block3myblocks'} में से `repeat`{:class='block3myblocks'} पैरामीटर को `repeat`{:class='block3control'} लूप ब्लॉक में खीचें।

![एनिमेशन जो 'repeat' पैरामीटर को 'define' ब्लॉक से 'repeat'' ब्लॉक में घसीटा हुआ दिखा रहा है ।](images/use-repeat.gif)

![shape स्प्राइट।](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

आपके `pattern`{:class='block3myblocks'} के `repeat`{:class='block3myblocks'} लूप में कुछ कोड जोड़ें।

![shape स्प्राइट।](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

`when flag clicked`{:class='block3events'} हो `pattern`{:class='block3myblocks'} से कई बार `repeat`{:class='block3myblocks'}।

![shape स्प्राइट।](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**परिक्षण:** अपने प्रोग्राम को चलाने के लिए हरे झंडे पर क्लिक करके देखें कि आपका पैटर्न कैसा दिखता है।

--- /task ---

आपको मंडला पैटर्न की शुरुआत देखनी चाहिए। अपने पैटर्न में अधिक **parameters**, या आवश्यकताएँ जोड़ने से आपके मंडल का पहला भाग बन जाएगा।

--- save ---
