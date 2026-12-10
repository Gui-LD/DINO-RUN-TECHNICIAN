# 🏃 Corrida do Técnico

**Corrida do Técnico** é um jogo de corrida infinita (*endless runner*) desenvolvido em HTML, CSS e JavaScript puro. Nele, o jogador controla um técnico de informática que precisa desviar de equipamentos e ameaças digitais enquanto tenta sobreviver pelo maior tempo possível.

O objetivo é alcançar a maior pontuação, evitando obstáculos que aparecem pelo caminho e aumentando progressivamente a velocidade do jogo.

## 🎮 Como jogar

O jogo começa quando o jogador realiza o primeiro comando.

| Comando | Ação |
|---|---|
| `Espaço` | Pular |
| `↑` (Seta para cima) | Pular |
| `↓` (Seta para baixo) | Abaixar |
| Botão **Pular** | Pular |
| Botão **Abaixar** | Abaixar |

Em dispositivos móveis, é possível utilizar os botões exibidos abaixo da tela do jogo.

## 🎯 Objetivo

- Desviar dos obstáculos.
- Evitar os vírus e outras ameaças digitais.
- Sobreviver pelo maior tempo possível.
- Acumular pontos.
- Superar o próprio recorde.

## 🚧 Obstáculos

Durante a partida, o jogador encontrará diferentes obstáculos relacionados ao universo da informática:

| Obstáculo | Descrição |
|---|---|
| 🖥️ Computadores | Equipamentos que precisam ser evitados com saltos. |
| 💻 Notebooks | Obstáculos baixos que exigem atenção. |
| 🖨️ Impressoras | Equipamentos que bloqueiam o caminho. |
| 🗄️ Racks | Estruturas de equipamentos de rede. |
| 🦠 Vírus | Ameaças digitais que aparecem em diferentes alturas. |

Os vírus possuem seis variantes visuais, representando diferentes tipos de ameaças: vírus clássico, worm, trojan, ransomware, spyware e phishing.

## ⚙️ Mecânicas do jogo

- **Dificuldade progressiva:** a velocidade aumenta conforme a pontuação cresce.
- **Geração aleatória:** os obstáculos aparecem de maneira aleatória.
- **Sistema de colisão:** encostar em um obstáculo encerra a partida.
- **Sistema de pontuação:** os pontos aumentam continuamente enquanto o jogador sobrevive.
- **Recorde local:** a melhor pontuação é armazenada no navegador utilizando `localStorage`.
- **Cenário com paralaxe:** prédios e nuvens se movimentam em velocidades diferentes, criando sensação de profundidade.
- **Animação:** o personagem possui animação de corrida e movimento de salto.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura da página e elemento Canvas.
- **CSS3:** estilização e organização da interface.
- **JavaScript:** lógica, física, movimentação, colisões e geração de obstáculos.
- **Canvas API:** renderização dos personagens, cenários e objetos.
- **LocalStorage:** armazenamento do recorde do jogador.

## 📱 Compatibilidade

O jogo foi desenvolvido para funcionar em:

- Computadores.
- Smartphones.
- Navegadores modernos com suporte a HTML5 e JavaScript.

A tela se adapta às dimensões disponíveis, incluindo mudanças de orientação em dispositivos móveis.

## 🚀 Como executar

Não é necessário instalar dependências ou configurar um servidor.

1. Baixe ou clone este repositório.
2. Localize o arquivo `index.html`.
3. Abra o arquivo em um navegador moderno.
4. Comece a jogar!

### Executar pelo terminal

```bash
git clone URL_DO_REPOSITORIO
cd NOME_DO_REPOSITORIO
```

Depois, abra o arquivo `index.html` no navegador.

## 📂 Estrutura do projeto

```text
corrida-do-tecnico/
│
└── index.html
```

Toda a implementação está concentrada em um único arquivo, incluindo HTML, CSS e JavaScript.

## 🏆 Recorde

O recorde é salvo automaticamente no armazenamento local do navegador.

Isso significa que a pontuação máxima permanece disponível entre partidas no mesmo navegador, desde que os dados locais não sejam apagados.

## 📜 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

---

**Divirta-se e não deixe o sistema ser infectado!** 🦠💻
