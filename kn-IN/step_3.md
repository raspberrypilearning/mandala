## ಮಂಡಲ ಮಾಡಿ

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
ಮಂಡಲವನ್ನು ಮಾಡಲು ಇನ್ನಷ್ಟು ವಿನ್ಯಾಸಗಳನ್ನು ರಚಿಸಿ!
</div>
<div>
![ಬಾವುಟವನ್ನು ಕ್ಲಿಕ್‌ ಮಾಡಿದಾಗ ಹೆಚ್ಚು ಸಂಕೀರ್ಣವಾದ ವಿನ್ಯಾಸಗಳು ನಿರ್ಮಾಣವಾಗಲು ಪ್ರಾರಂಭವಾಗುವುದನ್ನು ತೋರಿಸುತ್ತಿರುವ ಅನಿಮೇಶನ್.](images/step_3.gif){:width="300px"}
</div>
</div>

--- task ---

ನಿಮ್ಮ `define pattern`{:class="block3myblocks"} ಬ್ಲಾಕ್‌ ಮೇಲೆ ರೈಟ್-ಕ್ಲಿಕ್‌ ಮಾಡಿ ಮತ್ತು ಹೆಚ್ಚು ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಸೇರಿಸಲು **Edit** ಆಯ್ಕೆ ಮಾಡಿ.

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![ಹೆಚ್ಚುವರಿ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳನ್ನು ಸೇರಿಸಲು 'my blocks' ನ್ನು ಎಡಿಟ್‌ ಮಾಡುತ್ತಿರುವುದನ್ನು ತೋರಿಸುತ್ತಿರುವ ಅನಿಮೇಶನ್.](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![ಆಕಾರ ಸ್ಪ್ರೈಟ್.](images/shape_sprite.png)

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

**ಪರೀಕ್ಷೆ:** ನಿಮ್ಮ ಪ್ರೋಗ್ರಾಮ್‌ನ್ನು ರನ್‌ ಮಾಡಲು ಹಸಿರು ಬಾವುಟ ಕ್ಲಿಕ್‌ ಮಾಡಿ ನಿಮ್ಮ ವಿನ್ಯಾಸ ಹೇಗೆ ಕಾಣುತ್ತದೆ ಎಂದು ನೋಡಿ. ಅದು ಇನ್ನೂ ಮಂಡಲದಂತೆ ಕಾಣಿಸುವುದಿಲ್ಲ! ನೀವು ವಿನ್ಯಾಸವನ್ನು ಹೇಗೆ ವೃತ್ತಾಕಾರ ಮಾಡಬಹುದು ಎಂದು ನೀವು ಯೋಚಿಸಬಹುದೇ?

--- /task ---

--- task ---

`turn`{:class="block3myblocks"} ಎನ್ನುವ ಇನ್ನೊಂದು ಇನ್‌ಪುಟ್‌ನ್ನು ಸೇರಿಸಿ. ನಂತರ, ನೀವು ನಿಮ್ಮ ತದ್ರೂಪವನ್ನು ಚಲಿಸುವುದರ ಜೊತೆಗೆ ಅದನ್ನು ತಿರುಗಿಸಬಹುದು ಕೂಡ.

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

ನಿಮ್ಮ `pattern`{:class="block3myblocks"} ನಲ್ಲಿ ಬೇರೆ ಬೇರೆ ಸಂಖ್ಯೆಗಳ ಜೊತೆ ಆಟವಾಡಲು ಪ್ರಯತ್ನಿಸಿ. ನೀವು ಯಾವಾಗಬೇಕಾದರೂ ನಿಮ್ಮ ಸ್ಪ್ರೈಟ್‌ನ ಸ್ಥಾನ ಮತ್ತು ಗಾತ್ರವನ್ನು ಮರುಹೊಂದಿಸಬಹುದು.

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

ನಿಮ್ಮ `when flag clicked`{:class="block3events"} ಕೆಳಗೆ, ಇನ್ನೂ ಕೆಲವು **calls**ನ್ನು ನಿಮ್ಮ `pattern`{:class="block3myblocks"}ಗೆ ಸೇರಿಸಿ.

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
