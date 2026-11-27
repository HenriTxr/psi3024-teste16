# Teste 16 (2025) — simulado com resolução: amplificador sensor

> **Sobre o enunciado.** O PDF `Material/Testes/2025/Teste 16 2025.pdf` traz
> **só o gabarito** (itens a e b). O enunciado abaixo foi **reconstruído** a
> partir dele e da figura do livro de onde a questão saiu: Sedra, 5ª ed.,
> **Fig. 11.23, p. 649** (seção 11.5.1, p. 648-650).
> **Matéria:** aula 36 — "DRAM, amplificador sensor, decodificadores,
> Exemplo 11.3" (p. 646-654).
> **Item (c):** é um **bônus**, que não estava no teste de 2025. Cobre o
> Exemplo 11.3, que está no cronograma desta semana, caso o teste de hoje
> venha com conta.

---

## Enunciado

![Circuito do Teste 16](figuras/t16-enunciado.png)

A figura mostra o amplificador sensor diferencial de uma coluna de uma
pastilha de memória, ligado às linhas de bit $B$ e $\overline{B}$, junto com
os transistores $Q_7$, $Q_8$ e $Q_9$. Os sinais de controle são $\phi_P$,
$\phi_S$ (com $\overline{\phi}_S$ na porta de $Q_6$) e a linha de palavra da
célula selecionada.

**a)** Qual é a função do bloco formado pelos transistores $Q_7$, $Q_8$ e
$Q_9$? Explique o papel de cada um.

**b)** Esboce os perfis temporais dos sinais $\phi_P$ e $\phi_S$ e da linha de
palavra durante uma operação de leitura, explicando a sequência de eventos.

**c)** *(bônus — Exemplo 11.3, p. 650)* Durante uma leitura de 1, a célula
fornece $\Delta V(1) = 0{,}1$ V na linha $B$. Os NMOS do amplificador têm
$(W/L)_n = 12\ \mu\text{m}/4\ \mu\text{m}$ e os PMOS
$(W/L)_p = 30\ \mu\text{m}/4\ \mu\text{m}$, com $\mu_nC_{ox} = 50$ µA/V²,
$\mu_pC_{ox} = 20$ µA/V², $V_{tn} = \lvert V_{tp}\rvert = 1$ V e
$V_{DD} = 5$ V. Com $C_B = 1$ pF, quanto tempo leva para $v_B$ atingir 4,5 V?

---

## Antes de resolver: o que é esse circuito e por que ele existe

*(p. 648)*. Numa memória, a célula que guarda o bit é **minúscula** (milhares
por coluna), e a linha de bit a que ela se liga é **longa**, com uma
capacitância enorme ($C_B$, $C_{\overline{B}}$). Quando a célula é ligada à
linha, ela só consegue criar uma diferença **pequena** entre $B$ e
$\overline{B}$, **tipicamente de 30 mV a 500 mV** *(p. 648-649)*.

Ninguém consegue ler "0" ou "1" com 100 mV. O **amplificador sensor** pega
essa diferença pequena e a transforma num nível lógico pleno: uma linha em
$V_{DD}$, a outra em 0 *(p. 648)*.

> 💡 **Detalhe curioso, e que cai:** os terminais de **entrada e de saída do
> amplificador são os mesmos**, os nós $x$ e $y$ ligados às linhas
> *(p. 648)*. A mesma linha que traz o sinal fraco recebe de volta o sinal
> amplificado. Numa DRAM, cuja leitura **destrói** o dado guardado, é esse
> sinal amplificado que **reescreve** a célula (a "restauração").

---

## Passo 1 — separar o circuito em blocos

![Os três blocos do circuito](figuras/t16-blocos.png)

O circuito parece complicado, mas são **três blocos**, e cada sinal de
controle comanda **um** deles:

| Bloco | Transistores | Comandado por | Faz o quê |
|---|---|---|---|
| ① Célula | (dentro da caixa) | linha de palavra | liga o bit guardado às linhas $B$ e $\overline{B}$ |
| ② Amplificador sensor | $Q_1$–$Q_4$ (latch) + $Q_5$, $Q_6$ | $\phi_S$ ($\overline{\phi}_S$ em $Q_6$) | amplifica a diferença entre as linhas até 0 / $V_{DD}$ |
| ③ Pré-carga e equalização | $Q_7$, $Q_8$, $Q_9$ | $\phi_P$ | deixa as duas linhas em $V_{DD}/2$, exatamente iguais |

### Como enxergar o latch no bloco ②

Olhe só para $Q_2$ (PMOS, em cima) e $Q_1$ (NMOS, embaixo), no lado esquerdo:

- os **drenos** dos dois estão ligados entre si, e esse nó é o **$x$**;
- as **portas** dos dois estão ligadas entre si (o fio vertical à direita
  deles);
- o PMOS vai para o trilho de cima, e o NMOS para o de baixo.

Isso é exatamente um **inversor CMOS**: entrada nas portas, saída nos
drenos. O mesmo vale para $Q_4$ e $Q_3$, no lado direito, com saída **$y$**.

Agora siga os fios que se cruzam no meio (os "pulinhos" no desenho indicam
fios que se cruzam **sem** se ligar):

- a entrada do inversor $Q_1$/$Q_2$ está ligada em **$y$**;
- a entrada do inversor $Q_3$/$Q_4$ está ligada em **$x$**.

Cada inversor alimenta o outro, formando um **latch**, que é dois inversores
em laço *(p. 648)*. Um latch tem dois estados estáveis ($x = 0$, $y = V_{DD}$
ou o contrário) e um ponto de equilíbrio **instável** no meio, em
$x = y = V_{DD}/2$ *(p. 649)*.

**$Q_5$ e $Q_6$ são chaves:** $Q_6$ (PMOS) liga o trilho de cima do latch a
$V_{DD}$, e $Q_5$ (NMOS) liga o de baixo ao terra. As duas só conduzem com
$\phi_S = 1$ (e $\overline{\phi}_S = 0$ na porta do PMOS). Fora da hora de
ler, o latch fica **desligado**, o que poupa energia, e isso importa porque
há um amplificador **por coluna**: milhares por pastilha *(p. 648)*.

---

## Item (a) — a função de $Q_7$, $Q_8$ e $Q_9$

### O que cada transistor faz

Olhe o bloco verde da figura do Passo 1. Os três têm a porta em $\phi_P$, e
portanto conduzem juntos quando $\phi_P = 1$ *(p. 648)*:

| Transistor | Liga o quê a quê | Efeito |
|---|---|---|
| $Q_8$ | linha $\overline{B}$ ↔ nó $V_{DD}/2$ | **pré-carrega** $\overline{B}$ em $V_{DD}/2$ |
| $Q_9$ | linha $B$ ↔ nó $V_{DD}/2$ | **pré-carrega** $B$ em $V_{DD}/2$ |
| $Q_7$ | linha $\overline{B}$ ↔ linha $B$ (curto direto) | **equaliza**: força $v_B = v_{\overline{B}}$, e acelera a pré-carga |

### Por que $V_{DD}/2$?

Com as duas linhas em $V_{DD}/2$, quando o latch for ligado as entradas dos
dois inversores estarão **no meio da região de transição**, onde o ganho é
**máximo** *(p. 649)*. O latch começa no seu equilíbrio instável, como uma
bola equilibrada no topo de um morro. Qualquer empurrãozinho decide para que
lado ela rola, e quem dá o empurrão é a célula.

### Por que equalizar (o papel de $Q_7$)?

Se, antes da leitura, as linhas tivessem **qualquer** diferença entre si
(sobra do ciclo anterior, por exemplo), o latch amplificaria **essa
diferença** em vez da diferença que vem da célula, e leria o bit errado. A
equalização é **crítica** para o amplificador funcionar *(p. 648)*.

### ✍️ Resposta para escrever na prova

> O bloco $Q_7$, $Q_8$, $Q_9$ é o **circuito de pré-carga e equalização**.
> Quando $\phi_P$ vai a nível alto, antes da leitura, os três conduzem:
> **$Q_8$ e $Q_9$ pré-carregam** as linhas $\overline{B}$ e $B$ em
> $V_{DD}/2$, e **$Q_7$ equaliza** as duas, curto-circuitando-as, o que
> acelera o processo e garante $v_B = v_{\overline{B}}$ exatamente. Assim o
> amplificador sensor parte do seu ponto de equilíbrio (inversores na região
> de ganho alto), e a única diferença entre as linhas passa a ser a imposta
> pela célula. Qualquer diferença prévia levaria a uma leitura errada.

> ⚠️ **O gabarito de 2025 troca os papéis.** Ele diz que $Q_7$ faz a
> pré-carga e que $Q_8$ e $Q_9$ equalizam. **O livro diz o contrário**
> *(p. 648: "Enquanto $Q_8$ e $Q_9$ pré-carregam as linhas $\overline{B}$ e
> $B$ em $V_{DD}/2$, o transistor $Q_7$ acelera esse processo equalizando as
> tensões em ambas as linhas")*, e o circuito confirma: $Q_7$ liga uma linha
> à **outra**, sem tocar no nó $V_{DD}/2$, então não tem como pré-carregar
> nada sozinho. Escreva a versão do livro. Se o desenho da prova numerar
> diferente, identifique pelo **que está ligado a quê**, e não pelo número.

---

## Passo 2 — o que conduz em cada fase da leitura

Antes de desenhar formas de onda, entenda **o estado do circuito em cada
fase**. A figura acende o que está ligado e apaga o resto, numa **leitura de
1** (a célula guarda 1):

![O circuito em cada fase](figuras/t16-fases.png)

**Fase 1 — pré-carga** ($\phi_P = 1$). Só o bloco verde conduz. As duas
linhas vão a $V_{DD}/2$ e ficam iguais. Depois **$\phi_P$ volta a 0**, e as
linhas ficam **flutuando** em $V_{DD}/2$ por um breve intervalo *(p. 649)*:
ninguém as segura, e a tensão fica guardada nas capacitâncias $C_B$ e
$C_{\overline{B}}$.

**Fase 2 — linha de palavra sobe.** A célula se liga às linhas. Como ela
guarda 1, $v_B$ sobe um pouquinho e $v_{\overline{B}}$ desce um pouquinho
($\pm\Delta V$, de 30 a 500 mV) *(p. 649)*. O sensor ainda está **desligado**:
só se espera a diferença aparecer.

**Fase 3 — sensor ligado** ($\phi_S = 1$). $Q_5$ e $Q_6$ ligam o latch ao
terra e a $V_{DD}$. Os inversores partem de $V_{DD}/2$ (ganho alto) com um
pequeno desequilíbrio a favor de $B$, e a **realimentação positiva** o
amplia: a saída de um inversor empurra a entrada do outro, que empurra de
volta *(p. 649)*. Resultado: $v_B \to V_{DD}$ e $v_{\overline{B}} \to 0$. Como
a linha de palavra **ainda está em 1**, esses níveis cheios **reescrevem** a
célula (a restauração da DRAM, *p. 648*).

**Fase 4 — desligamento.** Primeiro a **linha de palavra desce**: a célula se
isola já com o valor restaurado guardado. **Depois** $\phi_S$ desce: o latch
é desligado, para poupar energia.

---

## Item (b) — os perfis temporais

### A lógica: cada sinal só muda quando o anterior terminou o seu trabalho

O diagrama não se decora: ele sai de **quatro regras de ordem**, e cada uma
tem um motivo físico. Vamos montá-lo evento por evento:

![Montagem do diagrama de tempos](figuras/t16-tempos-construcao.png)

**Passo 3a — $\phi_P$ primeiro** ($t_1$ sobe, $t_1'$ desce). Tudo começa pela
pré-carga, para apagar o que sobrou do ciclo anterior. Na figura, as linhas
vinham de $V_{DD}$ e 0 e se encontram em $V_{DD}/2$.

**Passo 3b — linha de palavra** (sobe em $t_2$, **depois** de $t_1'$).

> **Regra 1: $t_1' < t_2$.** A pré-carga tem de estar **desligada** antes de
> a célula se ligar. Se $Q_7$ ainda conduzisse, ele curto-circuitaria $B$ com
> $\overline{B}$ e **apagaria** o $\Delta V$ que a célula está tentando criar.
> E $Q_8$/$Q_9$ prenderiam as linhas em $V_{DD}/2$.

**Passo 3c — $\phi_S$** (sobe em $t_3$, **depois** de $t_2$; desce em $t_3'$,
**depois** de $t_2'$).

> **Regra 2: $t_2 < t_3$.** O sensor só é ligado **depois** que a célula já
> criou um $\Delta V$ adequado *(p. 649, passo 3: "com um sinal de tensão
> diferencial adequado... o amplificador sensor é ligado")*. Se fosse ligado
> com as linhas ainda iguais, o latch cairia para um lado **aleatório**.

> **Regra 3: linha de palavra ainda em 1 durante $\phi_S$.** O intervalo
> $t_3 \to t_2'$ é quando os níveis cheios ($V_{DD}$ e 0) **reescrevem** a
> célula. Sem isso, a leitura destrutiva da DRAM perderia o dado.

> **Regra 4: $t_2' < t_3'$.** A linha de palavra desce **antes** de $\phi_S$:
> a célula é desligada enquanto as linhas ainda estão firmes nos níveis
> restaurados, e guarda o valor certo. Só então o sensor é desligado.

> **Regra de bônus: $\phi_P$ e $\phi_S$ nunca estão em 1 juntos.** Pré-carga
> e amplificação são fases opostas: uma força as linhas a serem iguais, a
> outra as separa.

### ✍️ A resposta (o desenho que se pede)

![Resposta do item (b)](figuras/t16-resposta-b.png)

As três primeiras curvas, $\phi_S$, $\phi_P$ e a linha de palavra, na ordem do
gabarito, são o que o item pede. A quarta, das linhas de bit, **não é pedida**,
mas desenhá-la (ou citá-la) mostra que você entendeu *por que* os sinais estão
nessa ordem.

**Como esboçar na prova, em 1 minuto:**

1. Desenhe três eixos empilhados, com a mesma escala de tempo.
2. Marque as linhas pontilhadas verticais $t_1 < t_1' < t_2 < t_3 < t_2' <
   t_3'$ **antes** de desenhar os pulsos.
3. $\phi_P$: pulso de $t_1$ a $t_1'$.
4. Linha de palavra: pulso de $t_2$ a $t_2'$, **largo**.
5. $\phi_S$: pulso de $t_3$ a $t_3'$, deslocado para a direita em relação à
   linha de palavra.

**Texto da sequência (para acompanhar o desenho):**

> 1. **$t_1$:** $\phi_P$ sobe; $Q_8$ e $Q_9$ pré-carregam $B$ e
>    $\overline{B}$ em $V_{DD}/2$ e $Q_7$ as equaliza. **$t_1'$:** $\phi_P$
>    desce e as linhas ficam flutuando em $V_{DD}/2$.
> 2. **$t_2$:** a linha de palavra sobe; a célula é conectada às linhas e
>    surge uma diferença pequena ($v_B > v_{\overline{B}}$ se a célula guarda
>    1; o contrário se guarda 0).
> 3. **$t_3$:** com a diferença já estabelecida e a palavra ainda em 1,
>    $\phi_S$ sobe; $Q_5$ e $Q_6$ ligam o latch, e a realimentação positiva
>    leva uma linha a $V_{DD}$ e a outra a 0. O valor vai para a saída e é
>    reescrito na célula.
> 4. **$t_2'$:** a linha de palavra desce; a célula se isola com o valor
>    restaurado.
> 5. **$t_3'$:** $\phi_S$ desce; o amplificador é desligado (economia de
>    energia) e o circuito fica pronto para a próxima pré-carga.

> ⚠️ **Dois deslizes no gabarito de 2025, para não copiar:**
> - No passo 4 ele diz que, em $t_2'$, "os valores nas linhas $B$ e
>   $\overline{B}$ voltam a ser zero". O livro **não diz isso**: as linhas
>   ficam nos níveis amplificados ($V_{DD}$ e 0) e só voltam a $V_{DD}/2$ na
>   **próxima pré-carga**. As duas a zero também não faria sentido, porque
>   descarregaria a informação antes de a célula ser isolada.
> - No passo 3 ele diz "lido pela célula RAM estática". Quem é **lido** é o
>   sinal amplificado, pelo decodificador de coluna e pelo pino de E/S
>   *(p. 648)*. A célula pode ser SRAM ou DRAM *(p. 648)*.
>
> As **formas de onda** do gabarito, que são o que vale ponto, coincidem com
> a resposta acima.

---

## Item (c) — bônus: quanto tempo o sensor leva (Exemplo 11.3)

![Laço regenerativo e crescimento exponencial](figuras/t16-bonus.png)

### O modelo

*(p. 650)*. No instante em que o sensor é ligado, os dois inversores estão em
$V_{DD}/2$, na região de transição. Para sinais pequenos, cada inversor vira
um **transcondutor**: uma tensão $v_i$ na entrada produz uma corrente
$G_m v_i$ na saída, com

$$G_m = g_{mn} + g_{mp} \qquad\textit{(p. 650)}$$

Essa corrente carrega o capacitor da outra linha, cuja tensão volta pelo
outro inversor, e assim por diante (painel a). O resultado é um crescimento
**exponencial** com constante de tempo $\tau = C_B/G_m$. Numa leitura de 1:

$$v_B = \frac{V_{DD}}{2} + \Delta V(1)\,e^{(G_m/C_B)\,t}, \qquad v_B \leq V_{DD}
\qquad\textit{(Eq. 11.10, p. 650)}$$

e, numa leitura de 0, $v_B = V_{DD}/2 - \Delta V(0)\,e^{(G_m/C_B)\,t}$
*(Eq. 11.11, p. 650)*.

- $\Delta V(1)$: o incremento inicial que a célula criou na linha [V]
- $G_m$: transcondutância do inversor em $V_{DD}/2$ [A/V]
- $C_B$: capacitância da linha de bit [F]

> ⚠️ É um modelo de pequenos sinais: só é preciso perto de $V_{DD}/2$. Para
> o livro, serve como estimativa razoável do tempo *(p. 650)*.

**Dados.** $\Delta V(1) = 0{,}1$ V · $(W/L)_n = 12/4 = 3$ · $(W/L)_p = 30/4 = 7{,}5$ · $\mu_nC_{ox} = 50$ µA/V² · $\mu_pC_{ox} = 20$ µA/V² · $V_t = 1$ V · $V_{DD} = 5$ V · $C_B = 1$ pF

**Imediato.** Polarização em $V_{GS} = V_{DD}/2 = 5/2 = 2{,}5$ V · $V_{GS} - V_t = 2{,}5 - 1 = 1{,}5$ V

**Pede-se.** $\Delta t$ para $v_B = 4{,}5$ V

### Passo c1 — as transcondutâncias

Para o NMOS *(p. 650)*:

$$g_{mn} = \mu_nC_{ox}\left(\frac{W}{L}\right)_n(V_{GS} - V_t)$$

$$g_{mn} = 50 \times 3 \times 1{,}5 = 225\ \mu\text{A/V} = 0{,}225\ \text{mA/V}$$

Para o PMOS *(p. 650)*:

$$g_{mp} = \mu_pC_{ox}\left(\frac{W}{L}\right)_p(V_{GS} - \lvert V_t\rvert)$$

$$g_{mp} = 20 \times 7{,}5 \times 1{,}5 = 225\ \mu\text{A/V} = 0{,}225\ \text{mA/V}$$

(São iguais porque o PMOS foi feito $7{,}5/3 = 2{,}5$ vezes mais largo, que
é exatamente a razão $\mu_nC_{ox}/\mu_pC_{ox} = 50/20 = 2{,}5$: o inversor é
casado.)

### Passo c2 — $G_m$ e $\tau$

$$G_m = g_{mn} + g_{mp}$$

$$G_m = 0{,}225 + 0{,}225 = 0{,}45\ \text{mA/V}$$

$$\tau = \frac{C_B}{G_m}$$

$$\tau = \frac{1 \times 10^{-12}}{0{,}45 \times 10^{-3}} = 2{,}22 \times
10^{-9}\ \text{s} = 2{,}22\ \text{ns}$$

### Passo c3 — isolar $\Delta t$ na Eq. 11.10

Partindo da **Eq. 11.10** com $t = \Delta t$:

$$v_B = \frac{V_{DD}}{2} + \Delta V(1)\,e^{\Delta t/\tau}$$

Passando $V_{DD}/2$ para a esquerda e dividindo por $\Delta V(1)$:

$$e^{\Delta t/\tau} = \frac{v_B - V_{DD}/2}{\Delta V(1)}$$

Tomando o logaritmo natural:

$$\Delta t = \tau\,\ln\!\left(\frac{v_B - V_{DD}/2}{\Delta V(1)}\right)$$

Substituindo:

$$\Delta t = 2{,}22 \times \ln\!\left(\frac{4{,}5 - 2{,}5}{0{,}1}\right)
= 2{,}22 \times \ln\!\left(\frac{2}{0{,}1}\right) = 2{,}22 \times \ln 20
= 2{,}22 \times 2{,}996$$

$$\boxed{\Delta t = 6{,}65\ \text{ns}}$$

Bate com o livro *(p. 650)* ✓.

> 💡 **O ponto do item (c).** O tempo cresce só com o **logaritmo** de
> $1/\Delta V$: um sinal da célula 10 vezes menor custa apenas
> $\tau \ln 10 = 2{,}22 \times 2{,}30 = 5{,}1$ ns a mais. É por isso que dá
> para usar células minúsculas, com sinal de dezenas de mV: o laço de
> realimentação positiva compensa. Para acelerar, aumente $G_m$ (transistores
> mais largos) ou diminua $C_B$ (linhas mais curtas).

---

## Resumo para os 5 minutos antes do teste

| Pergunta | Resposta curta |
|---|---|
| O que é o amplificador sensor? | Um **latch** (dois inversores CMOS em laço, $Q_1$–$Q_4$) ligado às linhas $B$ e $\overline{B}$; entrada e saída são os mesmos nós |
| $Q_5$, $Q_6$? | Chaves que ligam o latch ao terra e a $V_{DD}$ **só quando $\phi_S = 1$** (economia de energia) |
| $Q_8$, $Q_9$? | **Pré-carga**: levam $\overline{B}$ e $B$ a $V_{DD}/2$ |
| $Q_7$? | **Equalização**: curto entre $B$ e $\overline{B}$, para ficarem exatamente iguais |
| Por que $V_{DD}/2$? | Inversores na região de transição, com ganho máximo; o latch parte do equilíbrio instável |
| Ordem dos sinais | $\phi_P$ ↑↓ → palavra ↑ → $\phi_S$ ↑ → palavra ↓ → $\phi_S$ ↓ |
| Por que essa ordem? | pré-carga antes de ligar a célula · $\Delta V$ antes de ligar o sensor · palavra em 1 durante o sensor (reescreve) · palavra desce antes do sensor |
| Sinal da célula | 30 a 500 mV |
| Conta (se cair) | $g_m = \mu C_{ox}(W/L)(V_{DD}/2 - V_t)$; $G_m = g_{mn}+g_{mp}$; $\tau = C_B/G_m$; $\Delta t = \tau\ln[(v_B - V_{DD}/2)/\Delta V]$ |
