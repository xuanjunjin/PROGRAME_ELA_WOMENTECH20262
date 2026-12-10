# 👩‍🔬 Programa Ela – O Jogo

Autores: Camila Huang, Xuanjun Jin

> Um jogo que ensina a pensar como programadora, sem precisar programar.

**Programa Ela** é um jogo educativo digital (web/PWA) de quebra-cabeça de lógica e programação em blocos. A jogadora ajuda a **Dra. Ana**, uma cientista, a organizar a rotina do dia usando blocos de comando, como faz uma programadora ao montar um algoritmo.

Projeto do **Grupo 5 – Programação** do programa **WomenTech**.

🎮 **Jogue agora:** https://xuanjunjin.github.io/PROGRAME_ELA_WOMENTECH20262/

---

## 💡 Por que este projeto existe

Meninas e mulheres ainda são minoria na tecnologia. Muitas nunca programaram porque o primeiro contato costuma ser técnico, frio e masculinizado (carros, robôs, jogos de tiro). O Programa Ela oferece uma porta de entrada acolhedora, visual e divertida, com uma personagem feminina na ciência.

## 🎯 Objetivos

- Ensinar **sequência, condição, repetição e depuração** (pensamento computacional).
- Mostrar que computadores executam comandos na ordem em que são dados.
- Ensinar a corrigir erros (debug) ajustando a sequência.
- Desenvolver raciocínio lógico, planejamento e resolução de problemas.
- Criar identificação com mulheres em ciência e tecnologia.

## 👥 Público-alvo

- **Primário:** meninas e mulheres de 10 a 18 anos, iniciantes em tecnologia.
- **Secundário:** professoras, educadores e projetos sociais.
- **Terciário:** qualquer pessoa curiosa sobre pensamento computacional.

## 🕹️ Como jogar

1. O jogo gera um **mapa 10x10 aleatório** com Casa, Laboratório, Cozinha, Academia, Biblioteca e árvores 🌳 que bloqueiam o caminho.
2. Toque nos blocos da paleta para montá-los na **fila de comandos**:
   - 🎯 **Definir Alvo** (Laboratório, Casa, Cozinha, Academia ou Biblioteca)
   - ⬆️⬇️⬅️➡️ **Direções** (Cima, Baixo, Esquerda, Direita)
   - ✅ **Ações** (Fazer Experimento, Pesquisar Artigo)
   - ❓ **Condicionais** (Se fome > 30: Comer, Se energia < 35: Descansar)
   - 🔁 **Repetições** (Enquanto energia >= 40: Treinar, Repetir 3x: Pesquisar)
3. Clique em **Iniciar Dia** e veja a Dra. Ana executar a sequência, com as barras de **Energia, Fome e Tempo** mudando.
4. Se falhar (árvore, borda ou missão incompleta), o assistente **Léo** explica o bloqueio, sem revelar a rota, e a jogadora corrige a sequência.

Use **Novo Mapa 10x10** para gerar outro mapa.

## 📚 Níveis

| Nível | Conceito | Missão |
|-------|----------|--------|
| 1 – Básico | Sequência + navegação | Chegar ao Laboratório desviando das árvores, fazer o experimento e ir para Casa |
| 2 – Intermediário | Sequência + condição | Laboratório, Cozinha (Se fome > 30: Comer) e Casa |
| 3 – Avançado | Loops + condições | Laboratório, Academia (Enquanto energia >= 40: Treinar) e Casa |

## 🧠 Conceitos de programação no jogo

| Conceito | Como aparece |
|----------|--------------|
| Sequência | A ordem dos blocos determina o sucesso do dia |
| Variáveis | Energia, Fome e Tempo mudam conforme as ações |
| Condicional (if/else) | Blocos "Se fome > 30" e "Se energia < 35" |
| Loop (while/for) | Blocos "Enquanto energia >= 40" e "Repetir 3x" |
| Depuração | Corrigir a fila depois de uma falha |
| Algoritmo | A fila de blocos é um algoritmo |

### 🔍 Painel de Código Real

Enquanto a jogadora monta os blocos, o painel traduz a fila em tempo real para **Python, Java e C**, ligando o raciocínio em blocos a linguagens reais.

## 🛠️ Tecnologia

- **HTML, CSS e JavaScript puros**, sem frameworks nem dependências.
- **PWA**: `manifest.json` + Service Worker (`sw.js`), com instalação na tela inicial e funcionamento **offline**.
- Controle por **clique/toque**, sem arrastar, para funcionar em celulares simples e ajudar quem tem dificuldade motora.

## 📁 Estrutura

```
├── index.html      # Jogo (interface, lógica e painel de código)
├── manifest.json   # Configuração do PWA
├── sw.js           # Service Worker (modo offline)
└── README.md
```

## ▶️ Como rodar localmente

```bash
git clone https://github.com/xuanjunjin/PROGRAME_ELA_WOMENTECH20262.git
cd PROGRAME_ELA_WOMENTECH20262
python3 -m http.server 8000
```

Abra `http://localhost:8000` no navegador. O Service Worker exige `localhost` ou HTTPS, por isso use um servidor local em vez de abrir o arquivo direto.

Para instalar como app, use a opção **Instalar / Adicionar à tela inicial** do navegador.

## 👩‍💻 Equipe – Grupo 5 (Programação)

- **Camila Huang** – RA 10419606
- **Xuanjun Jin** – RA 10436456

---

*Se ela programa a rotina de uma cientista, programa também a própria confiança.* 💜
