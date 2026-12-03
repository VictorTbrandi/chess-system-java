# Chess System — Java e orientação a objetos

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![POO](https://img.shields.io/badge/Projeto-POO-136CA6?style=flat-square)
![Terminal](https://img.shields.io/badge/Interface-Terminal-526779?style=flat-square)

Jogo de xadrez para dois jogadores executado no terminal, desenvolvido como projeto de estudos do curso **Java Completo: Programação Orientada a Objetos + Projetos**, ministrado por **Nélio Alves**.

O objetivo do projeto é exercitar a modelagem de um domínio com regras próprias, utilizando Java e programação orientada a objetos sem frameworks.

## Funcionalidades

- Tabuleiro de 8 × 8 e alternância de turnos entre as peças brancas e pretas.
- Seleção de peças por coordenadas, exibição de movimentos possíveis e validação das jogadas.
- Captura de peças e acompanhamento da partida.
- Detecção de xeque e xeque-mate, com reversão de movimentos que deixam o próprio rei em xeque.
- Implementação de jogadas especiais: roque, en passant e promoção de peão.

## Organização do código

| Pacote | Responsabilidade |
| --- | --- |
| `application` | Entrada da aplicação, interação com os jogadores e exibição do tabuleiro. |
| `boardgame` | Abstrações de tabuleiro, peça, posição e exceções. |
| `chess` | Controle da partida, regras de xadrez, posições e cores das peças. |
| `chess.pieces` | Implementações específicas de movimento para cada tipo de peça. |

A classe abstrata `Piece` define o contrato de movimentos possíveis. As peças concretas especializam esse comportamento, enquanto `ChessMatch` coordena as regras da partida. Essa separação permite praticar herança, polimorfismo e encapsulamento.

## Tecnologias e conceitos

`Java` · `POO` · `Classes abstratas` · `Herança` · `Polimorfismo` · `Matrizes` · `Coleções` · `Exceções`

## Como executar

1. Clone este repositório e abra o projeto em uma IDE Java.
2. Configure um JDK compatível (o projeto estava configurado com JDK 23).
3. Execute o método `main` da classe `application.Program`.
4. Informe a posição da peça e a posição de destino, por exemplo, `e2` e `e4`.

Para a visualização das cores no tabuleiro, utilize um terminal com suporte a sequências ANSI.

## Contexto de aprendizado

Projeto educacional voltado à prática de POO, modelagem de classes e implementação de regras de negócio. Não pretende reproduzir todas as regras oficiais de competição de xadrez.

**Victor Terrengui Brandi** · [GitHub](https://github.com/VictorTbrandi)
