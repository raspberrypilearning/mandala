## Clone formas para criar um padrão

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Clone sprites para criar um padrão.
</div>
<div>
![Animação de um padrão sendo repetido quando a bandeira é clicada no Scratch](images/step_2.gif){:width=“300px”}
</div>
</div>

--- task ---

Abra [o projeto inicial do Scratch](https://scratch.mit.edu/projects/540476254/){:target=“_blank”}. O Scratch será aberto em outra aba do navegador.

Se estiver trabalhando off-line, poderá fazer o download do [projeto inicial](https://scratch.mit.edu/projects/540476254/){:target=“_blank”}.

--- /task ---

--- task ---

Vá para `Meus blocos`{:class='block3myblocks'} e nomeie seus blocos (nós o chamamos de `padrão:`{:class=“block3myblocks”}). Click **add a label** and call it `repeat`{:class="block3myblocks"}. Then click **Add an Input - number or text** and create a **parameter** called `repeat`{:class="block3myblocks"}.


![Animação de um bloco “my blocks” e um parâmetro adicional sendo adicionado.](images/add-parameter.gif)

![A forma do sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
```

--- /task ---

--- task ---

Arraste o parâmetro `repita`{:class='block3myblocks'} de `definir padrão`{:class='block3myblocks'} para um bloco de loop `repita`{:class='block3control'}.

![Animação mostrando o parâmetro 'repitir' sendo arrastado do bloco 'defina' para o bloco 'repita'.](images/use-repeat.gif)

![A forma do sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
```

--- /task ---


--- task ---

Adicione algum código ao loop `repeta`{:class='block3myblocks'} do seu `padrão`{:class='block3myblocks'}.

![A forma do sprite.](images/shape_sprite.png)

```blocks3
define pattern: repeat (repeat)
repeat (repeat)
+ change size by (10) //So you can see the clones
+ move (5) steps 
+ create clone of (myself v)
```

--- /task ---


--- task ---

Obtenha o `padrão`{:class='block3myblocks'} para `repita`{:class='block3myblocks'} um número de vezes `quando a bandeira for clicada`{:class='block3events'}.

![A forma do sprite.](images/shape_sprite.png)
```blocks3
when flag clicked
show //Shape is displayed 
set size to (50) % //Not too big
go to x: (0) y: (0) //Displayed in the middle
pattern: repeat (3) ::custom
```

--- /task ---


--- task ---

**Teste:** Veja como ficou seu padrão clicando na bandeira verde para executar seu programa.

--- /task ---

Você verá o início de um padrão de mandala. Adicionar mais **parâmetros**, ou requisitos, ao seu padrão criará a primeira parte de sua mandala.

--- save ---
