## Δημιουργία νέου μάνταλα

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Δημιούργησε ακόμη ένα μάνταλα εύκολα χρησιμοποιώντας τα βελτιστοποιημένα μπλοκ κώδικα.
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![Η ενδυμασία Earth από τη βιβλιοθήκη του Scratch.](images/earth_costume.png)

Δεν έχει σημασία ποια ενδυμασία θα επιλέξεις, αλλά θα πρέπει να βεβαιωθείς ότι είναι ενδυμασία **Διάνυσμα** και όχι ενδυμασία **Bitmap**. Μπορείς να πεις ότι έχεις επιλέξει μια ενδυμασία **Διάνυσμα**, καθώς θα δεις ένα κουμπί με ετικέτα **Μετατροπή σε Bitmap**. **Μην κάνεις κλικ σε αυτό το κουμπί**. Εάν έχεις επιλέξει μια ενδυμασία που είναι **Bitmap**, τότε διέγραψέ την και επίλεξε μια άλλη.

![Το κουμπί 'Μετατροπή σε Bitmap'.](images/convert_to_bitmap.png)

--- /task ---

--- task ---

Αφαίρεσε όλο το χρώμα από την ενδυμασία για να έχεις μόνο το περίγραμμα. Επίλεξε ολόκληρη την ενδυμασία και άλλαξε το **Γέμισμα** **Κορεσμός** σε `0` και το **Περίγραμμα** **Φωτεινότητα** σε `0`.

![Κινούμενη εικόνα που δείχνει την ενδυμασία 'Earth' να επιλέγεται και μετά να αλλάζουν τα χρώματα 'Γέμισμα' και 'Περίγραμμα'.](images/edit_costume.gif)

--- /task ---

--- task ---

Κάνε διπλασιασμό αυτής της ενδυμασίας, και στη συνέχεια επανάλαβε τη διαδικασία, αλλάζοντας αυτή τη φορά το χρώμα **Γέμισμα** σε ένα σκούρο χρώμα της επιλογής σου.

![Οι δύο ενδυμασίες Earth, η μία χρώμα λευκό και η άλλη σε μοβ.](images/earth_costumes.png)

--- /task ---

--- task ---

Επανάλαβε αυτή τη διαδικασία μερικές ακόμη φορές με διαφορετικά διανυσματικά κοστούμια, για να αποκτήσεις διαφορετικά στυλ ενδυμασιών.

![Ενδυμασίες γης, πεταλούδας και καρδιάς με χρώμα λευκό και μοβ.](images/multiple_costumes.png)

--- /task ---

--- task ---

Αναδιέταξε τις ενδυμασίες σου, έτσι ώστε όλες αυτές που γεμίζουν με λευκό να είναι στην κορυφή, και αυτές που γεμίζουν με χρώματα να είναι χαμηλότερα προς τα κάτω, αλλά ακόμη στην ίδια σειρά.

![Κινούμενη εικόνα των ενδυμασιών τοποθετημένων με τη σειρά, με τις λευκές ενδυμασίες στην κορυφή και τις χρωματιστές πιο κάτω, αλλά με την ίδια σειρά.](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![Το αντικείμενο σχήματος.](images/shape_sprite.png)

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
