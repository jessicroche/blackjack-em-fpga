# Blackjack em FPGA (VHDL)

Implementação do jogo de Blackjack (21) em VHDL, desenvolvida para a FPGA DE1 com Cyclone II, como projeto final da disciplina de Sistemas Digitais da Universidade Federal da Fronteira Sul (UFFS).

O projeto utiliza máquinas de estados finitos (FSMs) para controlar o fluxo do jogo e a geração de cartas, permitindo a interação por meio dos componentes físicos da FPGA.

## Funcionalidades

- Distribuição de cartas para jogador e dealer;
- Controle das rodadas por meio das ações HIT e STAY;
- Verificação de vitória, derrota e empate;
- Tratamento automático do Ás como 1 ou 11;
- Geração de cartas em modo aleatório ou manual;
- Exibição das cartas e pontuações em displays de 7 segmentos;
- Indicação do resultado por meio de LEDs;
- Reinicialização da partida pelo botão START.

## Implementação

O sistema é dividido em duas máquinas de estados finitos:

- **Controle do jogo:** gerencia as rodadas, as ações do jogador e do dealer e a determinação dos resultados.
- **Geração de cartas:** controla a obtenção das cartas, permitindo geração aleatória ou entrada manual para testes.

A integração dos módulos é realizada em um componente de nível superior, responsável pela comunicação com os dispositivos físicos da FPGA.

## Mapeamento FPGA

| Sinal | Componente | Função |
|---|---|---|
| `clk` | KEY(0) | Clock |
| `reset/start` | KEY(1) | Reinicialização |
| `hit` | SW(0) | Solicitar carta |
| `stay` | SW(1) | Encerrar jogada |
| `reqManual` | SW(5) | Ativar modo manual |
| `cartaManual` | SW(9:6) | Valor da carta manual |
| `Plose` | LEDR(0) | Derrota |
| `TIE` | LEDR(1) | Empate |
| `Pwin` | LEDR(2) | Vitória |
| `HEX0` e `HEX1` | Displays de 7 segmentos | Pontuação |
| `HEX3` | Display de 7 segmentos | Carta atual |

## Autores

- Arthur Emanuel da Silva
- Jéssica Brito da Silva

**UFFS — Ciência da Computação — Sistemas Digitais — 2025**
