# Sudoku - Projeto Java

![Java](https://img.shields.io/badge/Java-17+-blue?logo=java)
![DIO](https://img.shields.io/badge/Curso-DIO-orange)

Este projeto é um jogo de Sudoku desenvolvido em Java como parte do curso da [Digital Innovation One (DIO)](https://digitalinnovation.one/).  
O objetivo é praticar conceitos de programação orientada a objetos, manipulação de coleções e interação com o usuário via terminal.

---

## Funcionalidades

- Iniciar um novo jogo com tabuleiro pré-definido.
- Inserir números em posições livres.
- Remover números inseridos.
- Visualizar o estado atual do jogo.
- Verificar se o jogo possui erros.
- Limpar o tabuleiro para reiniciar o jogo.
- Finalizar o jogo e receber feedback se foi concluído corretamente.

---

## Estrutura do Projeto

- `Main.java` → classe principal, menu e lógica de interação com o usuário.
- `Board.java` → representação do tabuleiro do Sudoku.
- `Space.java` → representação de cada célula do tabuleiro (valor e se é fixo ou editável).
- `BoardTemplate.java` → template para exibir o tabuleiro no console.

---

## Tecnologias Utilizadas

- Java 17+
- IntelliJ IDEA (IDE recomendada)

---

## Como Rodar

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/sudoku.git
Abra o projeto no IntelliJ IDEA ou outra IDE de sua preferência.

Compile e execute a classe Main.java.

Siga o menu exibido no console para jogar:

1 - Iniciar um novo jogo

2 - Inserir um número

3 - Remover um número

4 - Visualizar jogo atual

5 - Verificar status jogo

6 - Limpar jogo

7 - Finalizar jogo

8 - Sair

```

---

## Créditos

Este projeto foi desenvolvido como parte do curso de Java da Digital Innovation One.