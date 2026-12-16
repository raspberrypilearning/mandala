## Δημιουργία ενός μάνταλα

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Δημιούργησε περισσότερα μοτίβα για να φτιάξεις ένα μάνταλα!
</div>
<div>
![Κινούμενη εικόνα που δείχνει ένα πιο περίπλοκο μοτίβο που αρχίζει να σχηματίζεται όταν πατηθεί η σημαία.](images/step_3.gif){:width="300px"}
</div>
</div>

--- task ---

Κάνε δεξί κλικ στο μπλοκ `ορισμός μοτίβου`{:class="block3myblocks"} και επίλεξε **Επεξεργασία** για να προσθέσεις περισσότερες παραμέτρους.

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![Κινούμενη εικόνα που δείχνει την επεξεργασία των 'εντολών μου' για να προσθέσεις επιπλέον παραμέτρους.](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![Το αντικείμενο σχήματος.](images/shape_sprite.png)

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

**Δοκιμή:** Δες πώς μοιάζει το μοτίβο σου κάνοντας κλικ στην πράσινη σημαία για να εκτελέσεις το πρόγραμμά σου. Δεν μοιάζει ακόμα με μάνταλα! Μπορείς να σκεφτείς πώς μπορείς να κάνεις το μοτίβο κυκλικό;

--- /task ---

--- task ---

Πρόσθεσε ακόμη μία είσοδο που ονομάζεται `στροφή`{:class="block3myblocks"}. Στη συνέχεια, καθώς μετακινείς τον κλώνο σου, μπορείς να τον στρέψεις.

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

Δοκίμασε να παίξεις με διαφορετικούς αριθμούς στο `μοτίβο`{:class="block3myblocks"}. Μπορείς να επαναφέρεις τη θέση και το μέγεθος του αντικειμένου σου οποιαδήποτε στιγμή θέλεις.

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

Κάτω από το μπλοκ σου `όταν γίνει κλικ στην σημαία`{:class="block3events"}, πρόσθεσε μερικές ακόμα **κλήσεις** στο `μοτίβο`{:class="block3myblocks"}.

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
