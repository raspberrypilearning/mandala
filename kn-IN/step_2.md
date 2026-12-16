## ವಿನ್ಯಾಸವನ್ನು ಮಾಡಲು ತದ್ರೂಪದ ಆಕಾರಗಳು

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
ವಿನ್ಯಾಸವನ್ನು ರಚಿಸಲು ಕ್ಲೋನ್‌ ಸ್ಪ್ರೈಟ್‌ಗಳು.
</div>
<div>
![Scratch ನಲ್ಲಿ ಬಾವುಟವನ್ನು ಕ್ಲಿಕ್‌ ಮಾಡಿದಾಗ ವಿನ್ಯಾಸದ ಅನಿಮೇಶನ್‌ ಪುನರಾವರ್ತನೆಯಾಗುತ್ತದೆ.](images/step_2.gif){:width="300px"}
</div>
</div>

--- task ---

[ Scratch ಪ್ರಾರಂಭಿಕ ಪ್ರಾಜೆಕ್ಟ್](https://scratch.mit.edu/projects/540476254/){:target="_blank"} ತೆರೆಯಿರಿ. Scratch ಇನ್ನೊಂದು ಬ್ರೌಸರ್ ಟ್ಯಾಬ್‌ನಲ್ಲಿ ತೆರೆಯುತ್ತದೆ.

ನೀವು ಆಫ್‌ಲೈನ್‌ನಲ್ಲಿ ಕೆಲಸ ಮಾಡುತ್ತಿದ್ದರೆ, [ಪ್ರಾರಂಭಿಕ ಪ್ರಾಜೆಕ್ಟ್](https://scratch.mit.edu/projects/540476254/){:target="_blank"} ಡೌನ್‌ಲೋಡ್‌ ಮಾಡಿಕೊಳ್ಳಿ.

--- /task ---

--- task ---

`My Blocks`{:class='block3myblocks'} ಹೋಗಿ ಮತ್ತು ನಿಮ್ಮ ಬ್ಲಾಕ್‌ಗಳನ್ನು (we have called it `pattern:`{:class="block3myblocks"}) ಎಂದು ಹೆಸರಿಸಿ. Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


!['my blocks' ಬ್ಲಾಕ್‌ ಮತ್ತು ಹೆಚ್ಚುವರಿ ಪ್ಯಾರಾಮೀಟರ್‌ನ್ನು ಸೇರಿಸುವ ಅನಿಮೇಶನ್.](images/add-parameter.gif)

![ಆಕಾರ ಸ್ಪ್ರೈಟ್.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

`define pattern`{:class='block3myblocks'} ದಿಂದ `repeat`{:class='block3myblocks'} ಪ್ಯಾರಾಮೀಟರ್‌ನ್ನು `repeat`{:class='block3control'} ಲೂಪ್‌ ಬ್ಲಾಕ್‌ ಒಳಕ್ಕೆ ಎಳೆಯಿರಿ.

!['repeat' ಪ್ಯಾರಾಮೀಟರ್‌ನ್ನು 'define' ಬ್ಲಾಕ್‌ನಿಂದ ಮತ್ತು 'repeat' ಬ್ಲಾಕ್‌ ಒಳಕ್ಕೆ ಎಳೆಯುತ್ತಿರುವುದನ್ನು ತೋರಿಸುತ್ತಿರುವ ಅನಿಮೇಶನ್.](images/use-repeat.gif)

![ಆಕಾರ ಸ್ಪ್ರೈಟ್.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

ನಿಮ್ಮ `pattern`{:class='block3myblocks'} ಗೆ ಕೆಲವು ಕೋಡ್‌ನ್ನು `repeat`{:class='block3myblocks'}ಲೂಪ್‌ ಒಳಗೆ ಸೇರಿಸಿ.

![ಆಕಾರ ಸ್ಪ್ರೈಟ್.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

`when flag clicked`{:class='block3events'} `pattern`{:class='block3myblocks'} ಹಲವು ಬಾರಿ `repeat`{:class='block3myblocks'} ಆಗುವಂತೆ ಮಾಡಿ.

![ಆಕಾರ ಸ್ಪ್ರೈಟ್.](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**ಪರೀಕ್ಷೆ:** ನಿಮ್ಮ ಪ್ರೋಗ್ರಾಮ್‌ನ್ನು ರನ್‌ ಮಾಡಲು ಹಸಿರು ಬಾವುಟ ಕ್ಲಿಕ್‌ ಮಾಡಿ ನಿಮ್ಮ ವಿನ್ಯಾಸ ಹೇಗೆ ಕಾಣುತ್ತದೆ ಎಂದು ನೋಡಿ.

--- /task ---

ನೀವು ಮಂಡಲ ವಿನ್ಯಾಸದ ಪ್ರಾರಂಭವನ್ನು ನೋಡಬೇಕು. ನಿಮ್ಮ ವಿನ್ಯಾಸಕ್ಕೆ ಇನ್ನಷ್ಟು **ನಿಯತಾಂಕಗಳು**, ಅಥವಾ ಅವಶ್ಯಕತೆಗಳನ್ನು ಸೇರಿಸುವುದು ನಿಮ್ಮ ಮಂಡಲದ ಮೊದಲನೆಯ ಭಾಗವನ್ನು ರಚಿಸುತ್ತದೆ.

--- save ---
