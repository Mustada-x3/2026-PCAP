# Fliperama em Java (MeuApp v5.0)

## O que é
Um código que roda um fliperama, com diferentes funcionalidades como dois jogos e um sistema de cadastro de jogadores, programado em Java.

## Como compilar e rodar
Compilar - javac Fliperama.java
Rodar - java Fliperama

## Arquivos
- Fliperama.java: onde habita todo o código que faz com que o fliperama funcione.
- jogadores.csv: onde os jogadores cadastrados são salvos e mesmo que se feche o programa, continuam a existir.

## C++ x Java: o que mudou
| O que | No fliperama.cppp (linha) | No Fliperama.java (linha) |
| ... | ... | ... |
| guardar um jogador | appelidos.push_back(novo) | jogadores.add(novo) |
| comparar apelidos | == | .equals(...) |
| a função que cadastra | void cadastrar(... &apelidos, ...) | static void cadastrar(ArrayList<Jogador> jogadores) |

## Autoavaliação
| Critério | Conceito que espero | Onde se prova (arquivo e linha) |
| ... | ... | ... |
| 1. Estrutura, compilação e Git | A | Todos os arquivos + todos os commits realizados corretamente |
| 2. Cadastro: fichas e lista | A | Fliperama.java linha 74 à 132 e jogadores.csv |
| 3. Jogos e Partidas | B | Fliperama.java linha 134 à 216 |
| 4. Persistência | A | Todas as aulas completas e corretas, visivel nos arquivos e commits |
| 5. Documentação e comparação | B | README.md |