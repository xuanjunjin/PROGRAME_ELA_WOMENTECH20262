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
