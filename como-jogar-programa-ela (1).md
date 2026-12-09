# 🧪 Como jogar **Programa Ela**

Você ajuda a **Dra. Ana** (👩‍🔬) a cumprir a rotina do dia. Em vez de mover a personagem com o teclado, você **monta uma sequência de blocos** (um algoritmo) e depois clica em *Iniciar Dia* para ver a Dra. Ana executá-la.

---

## Passo a passo

### 1. Leia a missão (no topo da tela)
O texto muda a cada nível e diz o que a Dra. Ana precisa fazer. Exemplo do Nível 1: *ir ao Laboratório, fazer o experimento e voltar para Casa.*

### 2. Observe o mapa 10x10
- Ela sempre começa em **🏠 Casa**.
- Os locais são: 🔬 Laboratório, 🍽️ Cozinha, 🏋️ Academia, 📚 Biblioteca.
- 🌳 **Árvores** bloqueiam o caminho. Elas ficam em posições aleatórias, mas o jogo garante que existe pelo menos uma rota livre entre os locais importantes.
- Se não gostar do mapa, clique em **🎲 Novo Mapa 10x10**.

### 3. Acompanhe os 3 indicadores (canto superior esquerdo)
- ⚡ **Energia** (começa em 100)
- 🍎 **Fome** (começa em 0)
- ⏰ **Tempo** (começa em 480)

Se a energia ou o tempo chegarem a 0, o dia termina em falha.

### 4. Monte a fila de comandos
Clique nos blocos coloridos da paleta (é só clicar, não precisa arrastar). Cada clique adiciona o bloco ao final da lista **"Sua Programação"**. Para tirar um bloco, clique no ✖ ao lado dele; para apagar tudo, use **🗑 Limpar**.

| Tipo de bloco | O que faz |
|---|---|
| 🎯 **Alvo** | Marca qual local você está mirando (contorno azul no mapa) |
| ⬆️⬇️⬅️➡️ **Direção** | Move a Dra. Ana **uma casa** por clique |
| ✅ **Ação** | *Fazer Experimento* (só funciona no Laboratório) e *Pesquisar Artigo* |
| ❓ **Condição** | *Se fome > 30: Comer* (só vale na Cozinha) e *Se energia < 35: Descansar* |
| 🔁 **Repetição** | *Enquanto energia ≥ 40: Treinar* (só na Academia) e *Repetir 3x: Pesquisar* |

### 5. Veja o código real
Abaixo da fila, o painel traduz seus blocos em tempo real para **Python, Java ou C**. Troque de linguagem pelas abas.

### 6. Clique em ▶ INICIAR DIA
A Dra. Ana executa os blocos **na ordem**, um por vez, e o bloco atual fica destacado. Cada movimento gasta tempo e aumenta a fome, e cada ação muda energia, fome e tempo.

### 7. Veja o resultado
- ✅ **Sucesso**: aparece "Parabéns!" e o botão **Próximo Nível**.
- ❌ **Falha**: o assistente **Léo** explica o problema (bateu numa árvore, chegou na borda, estava no lugar errado, faltou algum objetivo). Clique em **Ajustar Sequência**, corrija a fila e tente de novo.

---

## Os 3 níveis

| Nível | O que fazer | Dica de lógica |
|---|---|---|
| **1** | Ir ao Laboratório → fazer o experimento → voltar para Casa | Conte as casas e desvie das árvores |
| **2** | Laboratório → experimento → Cozinha com *Se fome > 30: Comer* → Casa | O experimento aumenta a fome em 35. Faça-o **antes** da Cozinha, senão a condição fica falsa e o nível não conclui |
| **3** | Laboratório → experimento → Academia com *Enquanto energia ≥ 40: Treinar* → Casa | O experimento gasta 25 de energia. O treino precisa de energia ≥ 40 para rodar, então cuide do gasto antes |

---

## 🧭 Exemplo resolvido (passo a passo)

Este exemplo usa um mapa **fictício**. No jogo real o mapa é sorteado, então use o raciocínio, não a sequência decorada.

### O mapa do exemplo

As linhas e colunas vão de 0 a 9. A linha 0 é o topo e a coluna 0 é a esquerda.

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| **0** | | | | | | | | | | |
| **1** | | | | | | | | 🍽️ | | |
| **2** | | | 📚 | | | | | | | |
| **3** | | | | | | | 🌳 | | | |
| **4** | | | | | 🔬 | 🌳 | | | | |
| **5** | | | 🌳 | | | | | | | |
| **6** | | | | | | | | | | |
| **7** | | 🏠 | 🌳 | | | | | | | |
| **8** | | | | | | | | | 🏋️ | |
| **9** | | | | | | | | | | |

Missão: **Casa 🏠 (linha 7, coluna 1) → Laboratório 🔬 (linha 4, coluna 4) → fazer o experimento → voltar para Casa**.

### Passo A: planeje antes de clicar

1. Compare a posição da Casa com a do Laboratório: o Laboratório está **3 linhas acima** e **3 colunas à direita**.
2. Tente o caminho mais direto. Aqui há uma árvore 🌳 logo à direita da Casa (linha 7, coluna 2). Então **não dá para começar indo para a direita**.
3. Solução: subir primeiro pela coluna 1, que está livre, e só depois ir para a direita pela linha 4, que também está livre.

### Passo B: monte a fila de blocos

| # | Bloco | Onde a Dra. Ana fica depois |
|---|---|---|
| 1 | 🎯 Alvo: Laboratório | Casa (7,1). Só marca o destino no mapa |
| 2 | ⬆️ Cima | (6,1) |
| 3 | ⬆️ Cima | (5,1) |
| 4 | ⬆️ Cima | (4,1) |
| 5 | ➡️ Direita | (4,2) |
| 6 | ➡️ Direita | (4,3) |
| 7 | ➡️ Direita | (4,4), no Laboratório 🔬 |
| 8 | 🔬 Fazer Experimento | continua no Laboratório |
| 9 | 🎯 Alvo: Casa | continua no Laboratório. Só marca o destino |
| 10 | ⬅️ Esquerda | (4,3) |
| 11 | ⬅️ Esquerda | (4,2) |
| 12 | ⬅️ Esquerda | (4,1) |
| 13 | ⬇️ Baixo | (5,1) |
| 14 | ⬇️ Baixo | (6,1) |
| 15 | ⬇️ Baixo | (7,1), em Casa 🏠 |

### Passo C: clique em ▶ INICIAR DIA e confira a conta

- 12 movimentos: 12 × 4 = **48** de tempo e 12 × 2 = **24** de fome.
- Experimento: **−25** de energia, **−60** de tempo, **+35** de fome.
- Resultado final: ⚡ Energia **75**, 🍎 Fome **59**, ⏰ Tempo **372**.
- A Dra. Ana terminou em Casa e fez o experimento, então a missão está cumprida ✅.

O painel de código mostra algo parecido com isto (Python):

```python
dra_ana.definir_alvo("Laboratório")
dra_ana.mover_cima()
dra_ana.mover_cima()
dra_ana.mover_cima()
dra_ana.mover_direita()
dra_ana.mover_direita()
dra_ana.mover_direita()
dra_ana.fazer_experimento()
dra_ana.definir_alvo("Casa")
dra_ana.mover_esquerda()
dra_ana.mover_esquerda()
dra_ana.mover_esquerda()
dra_ana.mover_baixo()
dra_ana.mover_baixo()
dra_ana.mover_baixo()
```

### Exemplo de erro e depuração (debug)

Se você começasse com ➡️ Direita a partir da Casa, o Léo avisaria:

> *"Há uma árvore bloqueando a passagem."*

O jogo para ali. Clique em **Ajustar Sequência**, remova o bloco que causou o erro (✖) e escolha outro caminho. Isso é depurar: ler a mensagem de erro, achar a causa e corrigir.

### Exemplo do Nível 2 (mesmo mapa)

Missão: Laboratório → experimento → Cozinha com **Se fome > 30: Comer** → Casa.

| Trecho | Blocos | Observação |
|---|---|---|
| Casa → Laboratório | ⬆️ ×3, ➡️ ×3 | Igual ao Nível 1 |
| No Laboratório | 🔬 Fazer Experimento | A fome sobe para 12 + 35 = **47** |
| Laboratório → Cozinha (1,7) | ⬆️ ×3, ➡️ ×3 | Caminho livre de árvores. A fome chega a **59** |
| Na Cozinha | ❓ Se fome > 30: Comer | 59 > 30, então a condição é **verdadeira**: a fome zera e a energia sobe 15 |
| Cozinha → Casa | ⬅️ ×6, ⬇️ ×6 | Sobe pela linha 1 e desce pela coluna 1 |

**Por que a ordem importa:** se você fosse à Cozinha **antes** do experimento, a fome estaria baixa (≤ 30), a condição seria falsa e o jogo diria que você não comeu, então o nível não seria concluído.

### Como fazer isso no seu mapa

1. Localize 🏠 e o destino e conte quantas linhas e colunas separam os dois.
2. Desenhe (mentalmente ou no papel) o caminho mais direto.
3. Onde houver 🌳, contorne.
4. Clique nos blocos na ordem do caminho.
5. Execute e leia a mensagem do Léo se algo falhar.
6. Ajuste só o trecho que deu errado e rode de novo.

---

## Custos de cada ação

| Ação | Energia | Fome | Tempo |
|---|---|---|---|
| Mover 1 casa | — | +2 | −4 |
| Fazer Experimento | −25 | +35 | −60 |
| Pesquisar Artigo | −10 | +8 | −25 |
| Comer (se fome > 30) | +15 | zera | −30 |
| Descansar (se energia < 35) | +25 | — | −25 |
| Treinar (cada repetição, máx. 5) | −20 | +10 | −30 |
| Repetir 3x Pesquisar (cada) | −8 | +5 | −20 |

---

## Dicas importantes

- **A ordem importa.** Fazer o experimento fora do Laboratório gera erro.
- **Os blocos de 🎯 Alvo são só visuais**: eles destacam o local no mapa, mas **não movem** a personagem. Quem move são as setas.
- Rotas mais curtas economizam tempo, fome e energia.
- Errou? É parte do aprendizado: o jogo chama isso de **depuração** (debug).

---

## Conceitos de programação que você pratica

| Conceito | Como aparece no jogo |
|---|---|
| Sequência | A ordem dos blocos define o sucesso do dia |
| Variáveis | Energia, Fome e Tempo mudam conforme as ações |
| Condicional (if) | Blocos "Se fome > 30" e "Se energia < 35" |
| Repetição (while/for) | Blocos "Enquanto energia ≥ 40" e "Repetir 3x" |
| Depuração | Corrigir a fila depois de uma falha |
| Algoritmo | A fila de blocos é o seu programa |
