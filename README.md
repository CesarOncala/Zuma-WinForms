# Zuma em Windows Forms

Versão simplificada do jogo Zuma em C# com Windows Forms (.NET Framework 4.7.2), feita como trabalho da disciplina de Algoritmos e Estruturas de Dados usando uma lista circular encadeada implementada do zero.

> 🇺🇸 English version below.

## Funcionalidades

- A partida começa com uma sequência aleatória de símbolos (☾ ♞ ❤ ☯) exibida em uma lista numerada.
- A cada rodada o jogo sorteia um novo símbolo e o jogador escolhe a posição onde inseri-lo.
- Sequências de 3 ou 4 símbolos iguais são removidas e somam pontos (2 e 3 pontos).
- Vitória quando a lista esvazia; fim de jogo quando ela passa de 20 elementos.
- Dois níveis: no fácil, o símbolo sorteado sempre existe na lista; no difícil, pode ser qualquer um.
- Música de fundo na tela inicial.

## Tecnologias

C# · .NET Framework 4.7.2 · Windows Forms

## Como rodar

1. Abra `Zuma.sln` no Visual Studio (Windows).
2. Coloque um arquivo `soundtrack.wav` no diretório de execução (`Zuma\bin\Debug`): a tela inicial toca esse arquivo ao abrir e ele não faz parte do projeto.
3. Pressione F5, escolha a dificuldade e clique em Iniciar.

## Decisões

A sequência do jogo é a classe `Lista` (`Lista.cs`): lista circular simplesmente encadeada com nó cabeça, com inserção no fim e em posição, remoção por item e varredura para encontrar sequências repetidas. Não usa coleções do .NET, porque o objetivo do trabalho era praticar a estrutura de dados.

## Autoria

César Henrique Alves Oncala, Gabriel Jorge Soalheiro Só e Leonardo Aleixo Lopes.

---

## 🇺🇸 English

Simplified Zuma game built with C# and Windows Forms (.NET Framework 4.7.2) for a Data Structures course. The ball chain is a hand-written circular singly linked list with a head node; the player inserts a random symbol at a chosen position, and runs of 3 or 4 equal symbols are removed for points. Easy and hard modes; you win when the list is empty and lose when it grows past 20 items.

**How to run:** open `Zuma.sln` in Visual Studio, place a `soundtrack.wav` file in `Zuma\bin\Debug` (played by the start screen, not included in the project) and press F5.
