# 🧪 Como jogar **Programa Ela** - Tutorial de Jogo

Autores: Camila Huang, Xuanjun Jin

[Link do Jogo](https://xuanjunjin.github.io/PROGRAME_ELA_WOMENTECH20262/)

[Códigos](https://github.com/xuanjunjin/PROGRAME_ELA_WOMENTECH20262/tree/main)


Você ajuda a **Dra. Ana** (👩‍🔬) a cumprir a rotina do dia. Em vez de mover a personagem com o teclado, você **monta uma sequência de blocos** (um algoritmo) e depois clica em *Iniciar Dia* para ver a Dra. Ana executá-la.

---

## Passo a passo

### 1. Leia a missão (no topo da tela)
O texto muda a cada nível e diz o que a Dra. Ana precisa fazer. Exemplo do Nível 1: *ir ao Laboratório, fazer o experimento e voltar para Casa.*
<img width="950" height="665" alt="image" src="https://github.com/user-attachments/assets/b8ccbe35-d74e-45c9-b531-a8cb445b73ec" />

### 2. Observe o mapa 10x10
- Ela sempre começa em **🏠 Casa**.
- Os locais são: 🔬 Laboratório, 🍽️ Cozinha, 🏋️ Academia, 📚 Biblioteca.
- 🌳 **Árvores** bloqueiam o caminho. Elas ficam em posições aleatórias, mas o jogo garante que existe pelo menos uma rota livre entre os locais importantes.
- Se não gostar do mapa, clique em **🎲 Novo Mapa 10x10**.
- 
<img width="950" height="665" alt="image" src="https://github.com/user-attachments/assets/abb7ff33-5ae0-499f-8de2-96f5aba266cd" />

### 3. Acompanhe os 3 indicadores (canto superior esquerdo)
- ⚡ **Energia** (começa em 100)
- 🍎 **Fome** (começa em 0)
- ⏰ **Tempo** (começa em 480)

Se a energia ou o tempo chegarem a 0, o dia termina em falha.

<img width="950" height="665" alt="image" src="https://github.com/user-attachments/assets/1ba8e5cb-69ed-439e-b0f0-bf2abb2126c1" />


### 4. Monte a fila de comandos
Clique nos blocos coloridos da paleta (é só clicar, não precisa arrastar). Cada clique adiciona o bloco ao final da lista **"Sua Programação"**. Para tirar um bloco, clique no ✖ ao lado dele; para apagar tudo, use **🗑 Limpar**.

| Tipo de bloco | O que faz |
|---|---|
| 🎯 **Alvo** | Marca qual local você está mirando (contorno azul no mapa) |
| ⬆️⬇️⬅️➡️ **Direção** | Move a Dra. Ana **uma casa** por clique |
| ✅ **Ação** | *Fazer Experimento* (só funciona no Laboratório) e *Pesquisar Artigo* |
| ❓ **Condição** | *Se fome > 30: Comer* (só vale na Cozinha) e *Se energia < 35: Descansar* |
| 🔁 **Repetição** | *Enquanto energia ≥ 40: Treinar* (só na Academia) e *Repetir 3x: Pesquisar* |

<img width="950" height="665" alt="image" src="https://github.com/user-attachments/assets/44bc8c0a-3dbb-4885-9052-d493644f0bc0" />
<img width="950" height="665" alt="image" src="https://github.com/user-attachments/assets/07c60e58-f67f-4da1-a620-436a0538f99c" />


### 5. Veja o código real
Abaixo da fila, o painel traduz seus blocos em tempo real para **Python, Java ou C**. Troque de linguagem pelas abas.
<img width="950" height="665" alt="image" src="https://github.com/user-attachments/assets/05993719-9bd8-4557-a434-e7facb9d0ac2" />


### 6. Clique em ▶ INICIAR DIA
A Dra. Ana executa os blocos **na ordem**, um por vez, e o bloco atual fica destacado. Cada movimento gasta tempo e aumenta a fome, e cada ação muda energia, fome e tempo.
<img width="950" height="665" alt="image" src="https://github.com/user-attachments/assets/3303894a-0383-407d-955e-b14ec300b831" />

### 7. Veja o resultado
- ✅ **Sucesso**: aparece "Parabéns!" e o botão **Próximo Nível**.
<img width="957" height="665" alt="image" src="https://github.com/user-attachments/assets/53b5b503-b34d-43ca-ba11-8319ef3098a8" />

- ❌ **Falha**: o assistente **Léo** explica o problema (bateu numa árvore, chegou na borda, estava no lugar errado, faltou algum objetivo). Clique em **Ajustar Sequência**, corrija a fila e tente de novo.
<img width="953" height="638" alt="image" src="https://github.com/user-attachments/assets/1472fce5-0a63-40ec-a001-e0620eee0d1e" />

---

## Os 3 níveis

| Nível | O que fazer | Dica de lógica |
|---|---|---|
| **1** | Ir ao Laboratório → fazer o experimento → voltar para Casa | Conte as casas e desvie das árvores |
| **2** | Laboratório → experimento → Cozinha com *Se fome > 30: Comer* → Casa | O experimento aumenta a fome em 35. Faça-o **antes** da Cozinha, senão a condição fica falsa e o nível não conclui |
| **3** | Laboratório → experimento → Academia com *Enquanto energia ≥ 40: Treinar* → Casa | O experimento gasta 25 de energia. O treino precisa de energia ≥ 40 para rodar, então cuide do gasto antes |

---

## 🧭 Exemplo resolvido (passo a passo)

No jogo  o mapa é sorteado, então use o raciocínio, não a sequência decorada.

### Nível 1

#### O mapa e missão do nível 1

As linhas e colunas vão de 0 a 9. A linha 0 é o topo e a coluna 0 é a esquerda.

<img width="383" height="380" alt="image" src="https://github.com/user-attachments/assets/48402a24-4880-4d7c-acf1-67aecbb93762" />


Missão: **Casa 🏠 (linha 6, coluna 4) → Laboratório 🔬 (linha 7, coluna 6) → fazer o experimento → voltar para Casa**.
<img width="718" height="27" alt="image" src="https://github.com/user-attachments/assets/8f9b37a3-f8c6-48bd-9387-bfc5e07398d9" />


#### Passo A: planeje antes de clicar

Ela precisa descer 1 casa e ir 2 casas para a direita. Essa rota está livre de árvores: na linha 6 só há árvores nas colunas 0 e 3, atrás dela.

#### Passo B: monte a fila de blocos

| # | Bloco | Onde a Dra. Ana fica depois |
|---|---|---|
| 1 | 🎯 Alvo: Laboratório | Casa (6,4). Só marca o destino no mapa |
| 2 | ➡️ Direita | (6,5) |
| 3 | ➡️ Direita | (6,6) |
| 4 | ⬇️ Baixo | (7,6), no Laboratório 🔬 |
| 5 | 🔬 Fazer Experimento | continua no Laboratório |
| 6 | 🎯 Alvo: Casa | continua no Laboratório. Só marca o destino |
| 7 | ⬆️ Cima | (6,6) |
| 8 | ⬅️ Esquerda | (6,5) |
| 9 | ⬅️ Esquerda | (6,4), em Casa 🏠 |

<img width="543" height="175" alt="image" src="https://github.com/user-attachments/assets/b9204dae-13e3-4e64-bc4f-23efcb06f1ea" />
<img width="536" height="170" alt="image" src="https://github.com/user-attachments/assets/b4810a45-6639-4607-8461-22830054a10b" />
<img width="539" height="172" alt="image" src="https://github.com/user-attachments/assets/54a19f09-893a-4da1-ba09-6cdd24a3714a" />

#### Passo C: clique em ▶ INICIAR DIA e confira a conta

- 6 movimentos: 6 × 4 = 24 de tempo e 6 × 2 = 12 de fome.
- Experimento: −25 de energia, −60 de tempo e +35 de fome.
- Final: ⚡ Energia 75, 🍎 Fome 47, ⏰ Tempo 396. A Dra. Ana termina em Casa depois de fazer o experimento, então o nível é concluído ✅
- A Dra. Ana terminou em Casa e fez o experimento, então a missão está cumprida ✅.

<img width="961" height="639" alt="image" src="https://github.com/user-attachments/assets/d7d98bfa-33b2-42bb-b553-c17a50e29de8" />

O painel de código mostra algo parecido com isto (Python):

<img width="533" height="161" alt="image" src="https://github.com/user-attachments/assets/dc9a9a50-4d6f-44fa-ae47-60d706b13909" />


#### Exemplo de erro e depuração (debug)

Se você começasse com ⬅️ Esquerda a partir da Casa, o Léo avisaria:

> *"Há uma árvore bloqueando a passagem."*

O jogo para ali. Clique em **Ajustar Sequência**, remova o bloco que causou o erro (✖) e escolha outro caminho. Isso é depurar: ler a mensagem de erro, achar a causa e corrigir.

<img width="957" height="707" alt="image" src="https://github.com/user-attachments/assets/00f59a91-8ae2-4b69-9b70-eab09361fc46" />

#### Rota alternativa

Você também pode descer primeiro: ⬇️ Baixo, ➡️ Direita, ➡️ Direita. A linha 7 está livre nas colunas 4 e 5, e o gasto é o mesmo. O que não funciona é seguir para a direita pela linha 7 além do Laboratório, porque há árvores nas colunas 7, 8 e 9.

#### Atenção
- Os blocos 🎯 Alvo são opcionais e só destacam o local, não movem a personagem.
- O mapa é sorteado, então o seu pode mudar se você clicar em 🎲 Novo Mapa 10x10. O raciocínio é o mesmo: contar quantas casas faltam e contornar as árvores.

### Nível 2 

#### O mapa e missão do nível 2

<img width="392" height="381" alt="image" src="https://github.com/user-attachments/assets/a9296efc-de1b-4740-9741-12ff47bd0a79" />

Missão: Laboratório → experimento → Cozinha com **Se fome > 30: Comer** → Casa.
<img width="633" height="32" alt="image" src="https://github.com/user-attachments/assets/075d222e-4509-4f66-b674-d0f27b28025c" />

#### Passo A: planeje antes de clicar

Neste mapa, a Dra. Ana 👩‍🔬 está na linha 4, coluna 6, contando a partir de 0 no canto superior esquerdo. É a posição da Casa. O Laboratório 🔬 está em (5,8) e a Cozinha 🍽️ em (1,3). A Academia 🏋️ fica em (4,5), colada à esquerda da Casa. Eu conferi no código do jogo que só as árvores bloqueiam o caminho: passar por cima de um local, como a Academia, é permitido.

#### Passo B: monte a fila de blocos

| # | Bloco | Onde a Dra. Ana fica depois |
|---|---|---|
| 1 | 🎯 Alvo: Laboratório | Casa (4,6). Só marca o destino no mapa |
| 2 | ⬇️ Baixo | (5,6) |
| 3 | ➡️ Direita | (5,7) |
| 4 | ➡️ Direita | (5,8), no Laboratório 🔬 |
| 5 | 🔬 Fazer Experimento | continua no Laboratório *(A fome sobe para 41)* |
| 6 | 🎯 Alvo: Cozinha | continua no Laboratório. Só marca o destino |
| 7 a 11 | ⬅️ Esquerda ×5 | anda pela linha 5, que está toda livre, até (5,3) |
| 12 a 15 | ⬆️ Cima ×4 | (4,3), (3,3), (2,3), (1,3), na Cozinha 🍽️ |
| 16 | ❓ Se fome > 30: Comer | continua na Cozinha *(fome 59 > 30 é verdadeiro: fome vai a 0 e energia a 90)* |
| 17 | 🎯 Alvo: Casa | continua na Cozinha. Só marca o destino |
| 18 a 20 | ⬇️ Baixo ×3 | (2,3), (3,3), (4,3) |
| 21 a 23 | ➡️ Direita ×3 | (4,4), (4,5) (passa pela Academia), (4,6), em Casa 🏠 |

<img width="532" height="161" alt="image" src="https://github.com/user-attachments/assets/521309d1-4a43-4cdd-bf8c-ff1c8df9284f" />
<img width="539" height="180" alt="image" src="https://github.com/user-attachments/assets/ea0765e4-7ba3-4e19-8480-e8fbb919fd55" />
<img width="533" height="176" alt="image" src="https://github.com/user-attachments/assets/82b2f270-3bc1-47bf-a935-640378de0942" />
<img width="537" height="174" alt="image" src="https://github.com/user-attachments/assets/c3e03567-02a5-41a4-93a9-cb77a2a04d0f" />
<img width="547" height="173" alt="image" src="https://github.com/user-attachments/assets/7debe0a8-b62a-4298-8620-ea9b21c1de56" />
<img width="536" height="173" alt="image" src="https://github.com/user-attachments/assets/6b8e91ac-8d60-4291-bab8-581fef640ae0" />


**Por que a ordem importa:** se você fosse à Cozinha **antes** do experimento, a fome estaria baixa (≤ 30), a condição seria falsa e o jogo diria que você não comeu, então o nível não seria concluído.

#### Passo C: clique em ▶ INICIAR DIA e confira a conta

- 18 movimentos: 18 × 4 = 72 de tempo e 18 × 2 = 36 de fome.
- Experimento: −25 de energia, −60 de tempo e +35 de fome.
Comer: −30 de tempo, energia +15 e fome zerada.
- Final: ⚡ Energia 90, 🍎 Fome 12, ⏰ Tempo 318. A Dra. Ana termina em Casa, fez o experimento e comeu, então o nível é concluído ✅.
  
#### Armadilhas deste mapa
- Não dá para sair da Casa subindo. A casa de cima (3,6) tem uma árvore, assim como (3,7). Por isso a rota começa descendo.
- Ir à Cozinha antes do experimento falha. A fome estaria baixa, a condição seria falsa e o jogo diria: "a fome estava ≤ 30. Faça o experimento antes de ir à Cozinha".
- Usar o bloco ❓ fora da Cozinha dá erro. Ele só vale em (1,3).
- Cuidado com as árvores em (1,6) e (0,6). Se você tentar ir da Cozinha para a direita pela linha 1, vai bater nelas.


### Nível 3 

#### O mapa e missão do nível 3

<img width="392" height="391" alt="image" src="https://github.com/user-attachments/assets/1aa3b4c6-a974-4f50-817b-234b42418088" />


Missão:  Laboratório → experimento, → Academia (Enquanto energia >= 40: Treinar)  → Casa.

<img width="719" height="29" alt="image" src="https://github.com/user-attachments/assets/38785ae6-dc89-4973-9379-28353a3fabac" />



#### Passo A: planeje antes de clicar

Neste mapa, a Dra. Ana 👩‍🔬 está em Casa, na linha 4, coluna 4, contando a partir de 0 no canto superior esquerdo. O Laboratório 🔬 está em (4,8) e a Academia 🏋️ em (0,8). A Cozinha 🍽️ fica em (1,8), logo abaixo da Academia.

O caminho reto até o Laboratório é bloqueado por uma árvore em (4,6). A linha 3 está toda livre, então a rota sobe, anda pela linha 3 e desce. A subida até a Academia também tem uma árvore no meio, em (2,8), e outra em (0,7), à esquerda da Academia.


#### Passo B: monte a fila de blocos

| \# | Bloco | Onde a Dra. Ana fica depois | 
| ----- | ----- | ----- | 
| 1 | 🎯 Alvo: Laboratório | Casa (4,4). Só marca o destino no mapa | 
| 2 | ⬆️ Cima | (3,4) | 
| 3 a 6 | ➡️ Direita ×4 | (3,5), (3,6), (3,7), (3,8) | 
| 7 | ⬇️ Baixo | (4,8), no Laboratório 🔬 | 
| 8 | 🔬 Fazer Experimento | continua no Laboratório *(energia 75, fome 47, tempo 396)* | 
| 9 | 🎯 Alvo: Academia | continua no Laboratório. Só marca o destino | 
| 10 | ⬆️ Cima | (3,8) | 
| 11 | ⬅️ Esquerda | (3,7) | 
| 12 | ⬆️ Cima | (2,7) | 
| 13 | ⬆️ Cima | (1,7) | 
| 14 | ➡️ Direita | (1,8). Passa pela Cozinha, o que é permitido | 
| 15 | ⬆️ Cima | (0,8), na Academia 🏋️ | 
| 16 | 🔁 Enquanto energia ≥ 40: Treinar | continua na Academia *(roda 2 vezes)* | 
| 17 | 🎯 Alvo: Casa | continua na Academia. Só marca o destino | 
| 18 | ⬇️ Baixo | (1,8) | 
| 19 | ⬅️ Esquerda | (1,7) | 
| 20 | ⬇️ Baixo | (2,7) | 
| 21 | ⬇️ Baixo | (3,7) | 
| 22 a 24 | ⬅️ Esquerda ×3 | (3,6), (3,5), (3,4) | 
| 25 | ⬇️ Baixo | (4,4), em Casa 🏠 | 



#### Passo C: clique em ▶ INICIAR DIA e confira a conta

##### A conta do treino

O bloco repete enquanto a energia for ≥ 40, e cada treino custa −20 de energia, −30 de tempo e +10 de fome:

| Treino | Energia antes | Energia depois |
| :--- | :--- | :--- |
| 1º | 75 ($\ge$ 40, roda) | 55 |
| 2º | 55 ($\ge$ 40, roda) | 35 |
| 3º | 35 ($<$ 40, para) | — |

- 20 movimentos: 20 × 4 = 80 de tempo e 20 × 2 = 40 de fome.
- Experimento: −25 de energia, −60 de tempo e +35 de fome.
- 2 treinos: −40 de energia, −60 de tempo e +20 de fome.
- Final: ⚡ Energia 35, 🍎 Fome 95, ⏰ Tempo 280. A Dra. Ana termina em Casa, fez o experimento e treinou, então o nível é concluído ✅.

#### Armadilhas deste mapa

- Treinar fora da Academia dá erro. O bloco só vale em (0,8).
- Gastar energia antes do treino pode impedir o treino. Se a energia estiver abaixo de 40 ao chegar na Academia, o laço não roda nenhuma vez e o nível falha com "faltou treinar". Evite blocos como Pesquisar no meio do caminho.
- A rota reta pela coluna 8 falha. A árvore em (2,8) bate de frente, e por isso o desvio pela coluna 7.
- A linha 4 até o Laboratório falha. A árvore em (4,6) bloqueia, e por isso o caminho pela linha 3.
- A fome chega a 95. Não há bloco de comer neste nível além do da Cozinha, e o jogo não reprova por fome alta. O que reprova é energia ou tempo chegarem a 0.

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
