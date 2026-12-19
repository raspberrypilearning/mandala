## Faça uma mandala

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Crie mais padrões para fazer uma mandala!
</div>
<div>
Animação mostrando um modelo mais complicado que começa a se formar quando a bandeira é clicada](images/step_3.gif){:width=“300px”}
</div>
</div>

--- task ---

Clique com o botão direito do mouse no bloco `definir padrão`{:class=“block3myblocks”} e escolha **Edite** para adicionar mais parâmetros.

--- /task ---

--- task ---

Start by adding a `size`{:class="block3myblocks"} text label and a `size`{:class="block3myblocks"} input. Then, add a  `move`{:class="block3myblocks"} label and input.

![Animação mostrando a edição de 'meus blocos' para adicionar parâmetros extras.](images/edit-parameter.gif)

--- /task ---

--- task ---

Add the following blocks to your script:

![A forma do sprite.](images/shape_sprite.png)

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

**Teste:** Veja a aparência do seu padrão clicando na bandeira verde para executar o programa. Ainda não se parece com uma mandala! Você consegue pensar em como poderia tornar o padrão circular?

--- /task ---

--- task ---

Adicione outra entrada chamada `giro`{:class=“block3myblocks”}. Então, além de mover seu clone, você também pode girá-lo.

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

Tente brincar com números diferentes em seu `padrão`{:class=“block3myblocks”}. Você pode redefinir a posição e o tamanho do seu sprite sempre que desejar.

![The sprite properties show size 100%, x 0 and y 0.](images/reset-attributes.png)

```blocks3
when flag clicked
pattern repeat (3) size (0) move (0) turn (60) ::custom
```

--- /task ---

--- task ---

Abaixo de seu bloco `quando a bandeira é clicada`{:class=“block3events”}, adicione mais algumas **chamadas** ao seu `padrão `{:class=“block3myblocks”}.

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
