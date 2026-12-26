## एक मंडला बनाओ

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
मंडला बनाने के लिए और पैटर्न बनाएं!
</div>
<div>
![ध्वज पर क्लिक करने पर एक अधिक जटिल पैटर्न दिखाने वाला एनिमेशन बनने लगता है।](images/step_3.gif){:width="300px"}
</div>
</div>

--- task ---

`define pattern`{:class="block3myblocks"} ब्लॉक पर राइट क्लिक करें और अधिक पैरामीटर जोड़ने के लिए **Edit** चुनें ।

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![अतिरिक्त पैरामीटर में जोड़ने के लिए 'my blocks' के संपादन को दर्शाने वाला एनिमेशन।](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![shape स्प्राइट।](images/shape_sprite.png)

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

**परिक्षण:** अपने प्रोग्राम को चलाने के लिए हरे झंडे पर क्लिक करके देखें कि आपका पैटर्न कैसा दिखता है। यह अभी तक एक मंडला की तरह नहीं दिखता है! क्या आप सोच सकते हैं कि आप पैटर्न को वृत्ताकार कैसे बना सकते हैं?

--- /task ---

--- task ---

`turn`{:class="block3myblocks"} नामक एक अन्य इनपुट जोड़ें। फिर, अपने क्लोन को हिलाने के साथ-साथ, आप उसे घुमा भी सकते हैं।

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

`pattern`{:class="block3myblocks"} "में विभिन्न संख्याओं के साथ खेलने का प्रयास करें। आप जब चाहें अपने स्प्राइट की स्थिति और आकार को रीसेट कर सकते हैं।

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

अपने `when flag clicked`{:class="block3events"} ब्लॉक के नीचे कुछ और **calls** to your `pattern`{:class="block3myblocks"} जोड़ें ।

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
