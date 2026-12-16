## पॅटर्न तयार करण्यासाठी आकार क्लोन करा

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
पॅटर्न तयार करण्यासाठी आकार क्लोन करा.
</div>
<div>
![Scratch मधील झेंड्यावर क्लिक केल्यावर पॅटर्नच्या ऍनिमेशनची पुनरावृत्ती होते.](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

[Scratch स्टार्टर प्रोजेक्ट](https://scratch.mit.edu/projects/540476254/){:target="_blank"} उघडा. Scratch दुसऱ्या ब्राऊजर टॅबमध्ये उघडेल.

तुम्ही ऑफलाईन काम करत असल्यास, तुम्ही [स्टार्टर प्रोजेक्ट](https://scratch.mit.edu/projects/540476254/){:target="_blank"} डाऊनलोड करू शकता.

--- /task ---

--- task ---

`My Blocks`{:class='block3myblocks'} वर जा आणि तुमच्या ब्लॉक्सला नाव द्या (आम्ही त्याला `pattern:`{:class="block3myblocks"} म्हटले आहे). Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


!['my blocks' ब्लॉकचे ऍनिमेशन आणि अतिरीक्त पॅरामीटर जोडले जात आहे.](images/add-parameter.gif)

![shape स्प्राईट.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

`repeat`{:class='block3myblocks'} पॅरामीटर `define pattern`{:class='block3myblocks'} मधून `repeat`{:class='block3control'} लूप ब्लॉक मध्ये ड्रॅग करा.

!['repeat' पॅरामीटर 'define' ब्लॉक मधून 'repeat' ब्लॉकमध्ये ड्रॅग केले जात असल्याचे ऍनिमेशन.](images/use-repeat.gif)

![shape स्प्राईट.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

काही कोड `repeat`{:class='block3myblocks'} लूप मध्ये बघा जो तुमच्या `pattern`{:class='block3myblocks'} मध्ये आहे.

![shape स्प्राईट.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

`pattern`{:class='block3myblocks'} हा अनेक वेळा `repeat`{:class='block3myblocks'} करण्यासाठी `when flag clicked`{:class='block3events'} वर आणा.

![shape स्प्राईट.](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**चाचणी:** तुमचा प्रोग्राम रन करण्यासाठी हिरव्या झेंड्यावर क्लिक करून तुमचा पॅटर्न कसा दिसतो ते बघा.

--- /task ---

तुम्ही मंडल पॅटर्नची सुरूवात बघायला हवी. तुमच्या पॅटर्न मध्ये अधिक **पॅरामीटर्स**, किंवा आवश्यकता जोडल्याने तुमच्या मंडलाचा पहिला भाग तयार होईल.

--- save ---
