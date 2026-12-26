## Teste Rápido

Responda às duas perguntas. Há dicas para guiá-lo para a resposta correta.

Quando você tiver respondido a cada pergunta, clique em**Verificar minha resposta**.

Divirta-se!

--- pergunta ---

---
legend: Question 1 of 2
---

No seu projeto, você usou clones para criar padrões. Observe a seguinte definição de `Meus blocos`{:class='block3myblocks'}:

```blocks3
define pattern (repeat) (size) (move) (turn)
repeat (repeat)
change size by (size)
move (move) steps
turn cw (turn) degrees
create clone of (myself v)
```

Aqui está um padrão criado. ![quatro pétalas igualmente espaçadas, todas partindo do mesmo centro. Cada pétala aumenta de tamanho.](images/quiz_1.png)

Qual das seguintes opções criaria o padrão acima?

--- escolhas ---

- ( )
```blocks3
when flag clicked
pattern (3) (10) (0) (90)::custom
```
  --- comentários ---

Assim apenas três clones seriam criados, mas há quatro exibidos na imagem.

  --- /comentários ---

- ( )

```blocks3
when flag clicked
pattern (4) (10) (100) (90)::custom
```

  --- comentários ---

Assim o clone se moveria em `100` etapas, mas todos os clones na imagem têm a mesma coordenada: `x` e `y`.

  --- /comentários ---

- (x)

```blocks3
when flag clicked
pattern (4) (10) (0) (90)::custom
```

  --- comentários ---

Sim, esse código cria 4 pétalas, cada uma aumentando o tamanho em 10. Cada pétala foi girada em 90 graus.

  --- /comentários ---

- ( )

```blocks3
when flag clicked
pattern (4) (10) (0) (360)::custom
```

  --- comentários ---

Assim os clones dariam uma volta completa, de modo que você só conseguiria ver um único clone grande.

  --- /comentários ---

--- /escolhas ---

--- /pergunta ---
