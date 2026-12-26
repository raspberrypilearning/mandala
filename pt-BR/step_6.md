## Crie outra mandala

<div style="display: flex; flex-wrap: wrap">
<div style="flex-basis: 200px; flex-grow: 1; margin-right: 15px;">
Crie outra mandala facilmente usando seus blocos de código otimizados.
</div>
<div>
![](images/step_5.png)
</div>
</div>

--- task ---

Choose a vector costume to add, such as `Earth`{:class="block3looks"}.

![O traje Terra da biblioteca do Scratch.](images/earth_costume.png)

Não importa qual traje você escolher, mas certifique-se de que seja um traje **Vetor** e não um **Bitmap**. Você pode dizer que escolheu um **Vetor** sofisticado, pois verá um botão chamado **Converter para Bitmap**. **Não clique nesse botão**. Se você tiver selecionado um traje que seja um **Bitmap**, exclua-o e escolha outro.

![O botão “Converter em bitmap”.](images/convert_to_bitmap.png)

--- /task ---

--- task ---

Remova toda a cor do traje para obter apenas o contorno. Selecione todo o traje e altere **preencher** **Saturação** para `0` e **contorno** **Brilho** para `0`.

![Animação mostrando o traje “Terra” sendo selecionado e, em seguida, as cores “Preenchimento” e “Contorno” sendo alteradas.](images/edit_costume.gif)

--- /task ---

--- task ---

Duplique esse traje e repita o processo, dessa vez alterando a cor **preencha** para uma cor escura de sua escolha.

![Os dois trajes da Terra, um preenchido em branco e o outro em roxo.](images/earth_costumes.png)

--- /task ---

--- task ---

Repita esse processo mais algumas vezes com diferentes trajes vetoriais, para obter diferentes estilos de trajes.

![Trajes de terra, borboleta e coração mostrados com preenchimentos brancos e roxos.](images/multiple_costumes.png)

--- /task ---

--- task ---

. Reorganize seus trajes de modo que todos os preenchidos com branco fiquem na parte superior e os preenchidos com cores fiquem na parte inferior, mas ainda na mesma ordem.

![Animação dos trajes sendo colocados em ordem, com os trajes brancos no topo e os coloridos mais abaixo, mas na mesma ordem.](images/order_costumes.gif)

--- /task ---

--- task ---

Choose a white costume in the **Costumes** tab for your new mandala. In the `when this sprite clicked`{:class="block3events"} script, choose its coloured partner from the costume menu. For the white `Earth`{:class="block3looks"} costume, choose the purple `Earth2`{:class="block3looks"}.

![A forma do sprite.](images/shape_sprite.png)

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
