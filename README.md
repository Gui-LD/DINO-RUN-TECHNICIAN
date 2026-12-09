# Corrida do Técnico

Um jogo *endless runner* 2D feito em HTML5 Canvas e JavaScript puro onde você controla um técnico de TI desviando de equipamentos da sala e ameaças digitais conforme a velocidade aumenta.

## Como Jogar

### Controles
* **Pular / Iniciar / Reiniciar:** `Espaço`, `Seta para cima (↑)`, toque/clique no canvas ou botão **▲ Pular**.
* **Abaixar (e acelerar a queda no ar):** `Seta para baixo (↓)` ou segurar o botão **▼ Abaixar** (em telas sensíveis ao toque / mobile).

### Regras e Pontuação
* A pontuação sobe continuamente durante a corrida (`+10` pontos por segundo).
* A velocidade inicial é de `360 px/s` (`1.0x`) e aumenta progressivamente até `900 px/s` (`2.5x`) conforme a pontuação avança.
* O hitbox do técnico tem altura de `60px` em pé e `34px` abaixado (quando no chão), com uma margem de tolerância de `3px` nas colisões.
* O recorde (`Recorde`) é salvo automaticamente no `localStorage` do navegador sob a chave `recordeTecnico`.

## Obstáculos e Ameaças

Os obstáculos surgem progressivamente de acordo com a pontuação atual:

| Tipo | Variações / Detalhes | Quando aparece | Mensagem de Game Over |
| :--- | :--- | :--- | :--- |
| **PC** | Agrupamentos de `1`, `2` ou até `3` computadores (monitor, tela, teclado) | Desde o início (`3` PCs após `200` pts) | `VOCÊ ORGANIZOU MAL A SALA!` |
| **Notebook** | Computador portátil na altura do chão | Acima de `60` pontos | `VOCÊ ORGANIZOU MAL A SALA!` |
| **Impressora** | Impressora com folha e LED indicador | Acima de `80` pontos | `VOCÊ ORGANIZOU MAL A SALA!` |
| **Rack** | Rack de servidores com indicadores luminosos | Acima de `120` pontos | `VOCÊ ORGANIZOU MAL A SALA!` |
| **Vírus** | Aparecem no alto (na altura da cabeça para abaixar ou mais altos para não pular cedo demais) em 6 variantes temáticas: **Vírus clássico**, **Worm**, **Trojan**, **Ransomware**, **Spyware** e **Phishing** | Acima de `40` pontos | `SISTEMA INFECTADO!` |

## Tecnologias Utilizadas

* **HTML5** (`<canvas>` responsivo com suporte a `pointer` e teclado)
* **CSS3** (estilização embutida com tipografia monoespaçada e `touch-action: none`)
* **JavaScript (Vanilla)** (loop de animação com `requestAnimationFrame`, física de salto/queda, detecção de colisão e persistência via `localStorage`)

## Como Executar

1. Baixe ou clone o arquivo `jogo-do-tecnico.html`.
2. Abra o arquivo diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari, etc.) — não requer servidor ou dependências externas.

## Estrutura do Projeto

* `jogo-do-tecnico.html` — Arquivo único contendo marcação, estilos, renderização 2D no canvas e lógica completa do jogo.
```[cite: 1]
