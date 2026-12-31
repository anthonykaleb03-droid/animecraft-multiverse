# 🎮 ANIMECRAFT — MULTIVERSE

Jogo 3D de mundo aberto em blocos, inspirado em Minecraft e nos universos de anime.
Versão **standalone**: roda direto no navegador, sem depender de nenhum aplicativo.
É só abrir o link e jogar — no celular, no tablet ou no computador.

## 🛠️ Correção 1.3.1
- 🖤 **Tela preta corrigida**: um erro fazia o mundo não desenhar (só apareciam os controles). Corrigido e testado com o jogo rodando.
- 🛡️ Proteção nova: se algo falhar, o jogo continua desenhando e avisa, em vez de ficar preto.

## ✨ Novidades da versão 1.3
- 👆 **Multi-toque de verdade**: andar + pular + poder + olhar ao mesmo tempo
- 🧱 **Construir como no Minecraft**: toque rápido coloca bloco com bloco fantasma de prévia, segurar quebra, botão 🧱 repete a colocação
- 🎨 Gráfico mais bonito: texturas mais ricas, folhas com transparência, iluminação por face, menu com frase amarela divertida
- 🏡 Moradores mais vivos e inteligentes: rotina, conversas entre si com balõezinhos, fogem de monstro, missões, diálogos que lembram de você; animais pastam e seguem comida
- 💨🛡️💚 Novos poderes: dash, escudo e cura, com recarga visível
- 📦 Atualização por cima do app já instalado, sem perder o progresso

## ▶️ Como jogar

Abra o link do jogo (GitHub Pages) e toque em **Jogar · Sobrevivência** ou **Jogar · Criativo**.

- 🌍 Mundo infinito gerado conforme você explora: florestas, montanhas, neve, praia, oceano e vilas
- ⛏️ Quebre e coloque blocos, construa casas, castelos e o que imaginar (salva sozinho no aparelho)
- 🏡 Vilas estilo Minecraft com moradores que andam, conversam, dão moedas e fazem trocas
- 🦸 9 heróis prontos (Naruto, Goku, Tanjiro, Luffy, Ichigo, Yuji, Deku, Eren e Gon), cada um com poder e especial, ou personalize seu próprio personagem
- ☀️🌙 15 minutos de dia e 15 minutos de noite, com contador na tela
- ⚔️ Modo Sobrevivência (vida, fome, energia, monstros à noite) e Modo Criativo (blocos infinitos e voo)
- 🐷 Animais pelo mundo e monstros com comportamentos próprios
- 🎵 Trilha sonora que muda com o momento (menu, dia, vila, noite, combate) e sons de passos, blocos, poderes e muito mais

### Controles

**Celular:** setinhas ◀▲▼▶ andam, arrastar o dedo olha em volta, ⬆️ pula, ⬇️ abaixa. **Multi-toque de verdade:** dá pra andar + pular + usar poder ao mesmo tempo. **Toque rápido na tela coloca o bloco** selecionado (bloco fantasma mostra onde vai), segurar parado quebra, botão 🧱 coloca e segurar repete. Poderes 🌀💥🔥💨 dash 🛡️ escudo 💚 cura, com recarga visível. 📷 alterna primeira/terceira pessoa (sempre entra em primeira). O jogo é deitado — se o celular estiver em pé, ele gira sozinho.

**Computador:** WASD anda, arrastar o mouse olha, Espaço pula, Shift corre, Ctrl abaixa, clique esquerdo segurado quebra, clique direito coloca bloco (segurar repete), Q poder, E especial, R transformação, V dash, X escudo, H cura, F conversar, C/F5 câmera, 1–6 escolhe o bloco.

## 📲 Instalar como app

### Android
1. Abra o link do jogo no **Chrome**
2. Toque nos três pontinhos **⋮**
3. Toque em **“Instalar app”** (ou “Adicionar à tela inicial”)
4. Pronto: o ANIMECRAFT fica com ícone na tela, igual um app baixado

### iPhone / iPad
1. Abra o link do jogo no **Safari**
2. Toque no botão **Compartilhar** (quadradinho com seta pra cima)
3. Toque em **“Adicionar à Tela de Início”**
4. Pronto: abre em tela cheia, deitado, igual um app

## 🚀 Publicar no GitHub Pages (para quem cuida do repositório)

1. Crie um repositório no GitHub (ex.: `animecraft-multiverse`) e envie os arquivos desta pasta (`index.html`, `manifest.webmanifest`, `icon.svg`, `sw.js` e este `README.md`) para a branch `main`
2. No repositório, vá em **Settings → Pages**
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**
4. Selecione a branch `main` e a pasta `/ (root)` e clique em **Save**
5. Aguarde 1–2 minutos: o link oficial aparece na mesma tela, no formato
   `https://SEU-USUARIO.github.io/animecraft-multiverse/`
6. Compartilhe esse link: qualquer pessoa joga pelo site ou instala como app no Android/iPhone

## 🛠️ Testar no computador antes de publicar

Na pasta do projeto, rode um servidor local simples:

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.
(Abrir o `index.html` direto pelo arquivo também funciona para jogar, mas a instalação como app e o modo offline precisam do link HTTPS do GitHub Pages.)

## ℹ️ Observações honestas desta versão

- O progresso (construções, moedas, nível, personagem) salva **neste aparelho**, no navegador de cada jogador
- As conversas com os moradores são geradas dentro do próprio jogo (sem internet e sem IA externa): variadas e no personagem, mas não são uma IA que entende qualquer assunto
- Esta versão standalone é **solo**: o multiplayer online da versão do Muse não está incluído aqui
- A trilha e os sons são gerados pelo próprio jogo (WebAudio), então o arquivo continua leve; o som liga no primeiro toque na tela

## Novidades da versão 1.1

- Tela cheia de verdade no celular (paisagem e retrato girado, sem encolher).
- Visual estilo blocos melhorado: texturas pixeladas próprias, sombras suaves, água com brilho do sol, céu em gradiente, sol/lua quadrados e nuvens quadradas.
- Vida no mundo: pétalas na brisa, pássaros em bandos, borboletas, vaga-lumes, flores, grama balançando, lanternas acesas à noite, fumaça nas chaminés, poço e plantação na vila.
- Quebra progressiva com rachaduras, item dropado que voa pra você, bloco mirado destacado, mão com katana balançando e HUD com corações.

## Novidades da versão 1.2

- **Menos claro:** exposição, sol, céu e névoa equilibrados (cores ricas, sombras visíveis, dia sem estourar). Dá pra ajustar em Configurações → ☀️ Brilho.
- **Controles corrigidos:** setinha ◀ anda pra esquerda e ▶ pra direita; arrastar pra esquerda olha pra esquerda (antes o movimento lateral estava invertido).
- **Câmera:** você entra direto em **primeira pessoa**, sem escolher nada. O botão 📷 no topo alterna pra terceira pessoa (vê seu personagem andando, pulando e batendo) e volta. No computador: **C** ou **F5**.
- **Botões limpos:** setinhas ◀▲▼▶ pra andar (segurar; duas juntas = diagonal; dois toques no ▲ = correr), ⬆️ pular (dois toques voa no Criativo), ⬇️ abaixar, e os poderes 🌀💥🔥 em botõezinhos logo acima do pular. Toque rápido na tela ataca, segurar o dedo parado quebra o bloco da mira, dois toques rápidos colocam bloco. Câmera, conversa, som, mochila, personagem e pausa viraram ícones pequenos no topo.
- **Atualização:** o app Android 1.2 instala **por cima** da versão anterior (mesmo pacote), sem precisar apagar nada e mantendo o progresso.
