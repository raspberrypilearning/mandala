## मंडल तयार करा

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
मंडल तयार करण्यासाठी अधिक पॅटर्न तयार करा!
</div>
<div>
![हिरव्या झेंड्यावर क्लिक केल्यावर तयार होऊ लागणारे अधिक क्लिष्ट पॅटर्न दाखवणारे ऍनिमेशन.](images/step_3.gif){:width="300px"}
</div>
</div>

--- task ---

तुमच्या `define pattern`{:class="block3myblocks"} ब्लॉकवर राईट क्लिक करा आणि अधिक पॅरामीटर्स जोडण्यासाठी **Edit** निवडा.

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![अतिरीक्त पॅरामीटर्स जोडण्यासाठी 'my blocks' चे एडिटींग दाखवणारे ऍनिमेशन.](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![shape स्प्राईट.](images/shape_sprite.png)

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

**चाचणी:** तुमचा प्रोग्राम रन करण्यासाठी हिरव्या झेंड्यावर क्लिक करून तुमचा पॅटर्न कसा दिसतो ते बघा. ते अजून मंडलासारखे दिसत नाही! तुम्ही पॅटर्न गोलाकार कसे बनवू शकता याचा विचार करू शकता का?

--- /task ---

--- task ---

दुसरा इनपुट जोडा ज्याला म्हणतात `turn`{:class="block3myblocks"}. नंतर, तुमचा क्लोन हलवण्याबरोबरच, तुम्ही ते देखील वळवू शकता.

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

तुमच्या `pattern`{:class="block3myblocks"} मध्ये वेगवेगळ्या संख्यांसह खेळण्याचा प्रयत्न करा. तुम्‍ही तुमच्‍या स्‍प्राईटची पोजिशन आणि आकार तुम्‍हाला आवडेल तेव्‍हा रीसेट करू शकता.

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

तुमच्या `when flag clicked`{:class="block3events"} ब्लॉकच्या खाली, काही अधिक **calls** तुमच्या `pattern`{:class="block3myblocks"} मध्ये जोडा.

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
