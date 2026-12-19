## Configure seu sprite

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Configure seu sprite para redefinir sua mandala.
</div>
<div>
![](images/step_4.gif){:width="300px"}
</div>
</div>

--- task ---

Use o menu `Meus blocos`{:class=“block3myblocks”} para criar um novo bloco chamado `configuração`{:class=“block3myblocks”}.

O bloco deve ter quatro parâmetros: `tamanho`{:class=“block3myblocks”}, `fantasma`{:class=“block3myblocks”}, `y`{:class=“block3myblocks”} e `movimento`{:class=“block3myblocks”}.

![A forma do sprite.](images/shape_sprite.png)

```blocks3
define setup: size (size) ghost (ghost) y (y) move (move)
```

--- /task ---

--- task ---

Agora, adicione alguns blocos para definir a aparência e a posição de seu sprite.

![A forma do sprite.](images/shape_sprite.png)

```blocks3
define setup: size (size) ghost (ghost) y (y) move (move)
+ set size to (size) %
+ set [ghost v] effect to (ghost)
+ go to x: (0) y: (0)
+ point in direction (90)
+ change y by (y)
+ move (move) steps
```

--- /task ---

--- task ---

No momento, seu `meus blocos`{:class=“block3myblocks”} não foi usado, portanto, não haverá efeito em seu padrão. Adicione o código a `setup`{:class=“block3myblocks”}, para que o código seja executado assim que o sinalizador for clicado.

![A forma do sprite.](images/shape_sprite.png)

```blocks3
when flag clicked
+ setup: size (60) ghost (50) y (10) move (10) ::custom
pattern: repeat (3) size (10) move (5) turn (60) ::custom
pattern: repeat (5) size (10) move (45) turn (30) ::custom
pattern: repeat (6) size (10) move (90) turn (30) ::custom
```

--- /task ---

--- task ---

**Teste** seu código clicando na bandeira e observando o modelo que foi desenhado. Em seguida, altere os valores dos parâmetros até obter um padrão que lhe agrade.

--- /task ---

--- task ---

O sprite (não seus clones) ainda está visível; ele pode ser escondido no final, mas precisará ser mostrado no início.

![A forma do sprite.](images/shape_sprite.png)

```blocks3
when flag clicked
+ show
setup: size (60) ghost (50) y (10) move (10) ::custom
pattern: repeat (3) size (10) move (5) turn (60) ::custom
pattern: repeat (5) size (10) move (45) turn (30) ::custom
pattern: repeat (6) size (10) move (90) turn (30) ::custom
+ hide
```

--- /task ---

--- save ---
