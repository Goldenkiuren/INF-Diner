# INF Diner

*[Read in English](README.md)*

[![Java](https://img.shields.io/badge/linguagem-Java-ED8B00?logo=openjdk&logoColor=white)](core/src/main/java/INF_Diner/java)
[![libGDX](https://img.shields.io/badge/engine-libGDX-E74A45)](https://libgdx.com/)
[![Windows | Linux](https://img.shields.io/badge/plataforma-Windows%20%7C%20Linux-0078D6)](#como-começar)

**INF Diner é um jogo de culinária e gerenciamento de tempo que se passa no restaurante do
Instituto de Informática da UFRGS.** Você é o cozinheiro. Os professores entram, fazem fila no
balcão e pedem um prato. Você corre entre a cozinha e o restaurante, pega os ingredientes nas
caixas, cozinha, monta a receita num prato e leva antes que eles desistam e vão embora. Você tem
cinco minutos para ganhar o máximo que puder. O jogo é em português.

Um projeto em equipe da disciplina de programação em Java da UFRGS, escrito com
[libGDX](https://libgdx.com/) em 2024 por Augusto Mattei Grohmann,
[Miguel Dutra](https://github.com/minguell) e [Angelo](https://github.com/Angelsolist).

![A cozinha, com uma pizza pronta para servir](docs/screenshot.png)

## Como jogar

### Controles

| Tecla | Ação |
|---|---|
| `W` `A` `S` `D` / setas | Andar |
| `Espaço` | Pegar um ingrediente de uma caixa, usar o balcão (prato, fogão, lixo), servir um cliente |
| `Enter` | Pegar o que está num prato, confirmar nos menus |
| `R` | Abrir ou fechar o livro de receitas. A partida para enquanto ele está aberto. |
| `C` | Mostrar a tela de controles (menu principal) |
| `Tab` | Alternar entre tela cheia e janela (menus) |
| `Esc` | Sair da partida, voltar uma tela ou fechar o jogo pelo menu principal |

### A cozinha

As dez caixas de ingredientes ficam nas paredes, e o balcão no alto tem uma lixeira, um prato e
um fogão de cada lado. Fique de frente para uma caixa e aperte `Espaço` para pegar o ingrediente.
Para usar o balcão, fique logo abaixo dele, virado para cima.

| Balcão | `Espaço` faz | `Enter` faz |
|---|---|---|
| Prato | Larga o ingrediente ou a Mistura que você carrega. Os ingredientes se empilham na ordem em que são colocados. | Pega o prato. Um ingrediente sozinho volta como estava, e dois ou mais viram uma **Mistura** |
| Fogão | Cozinha o que você carrega (veja abaixo) | |
| Lixo | Joga fora o que você carrega | |

O fogão cozinha um ingrediente cru (bife, arroz, feijão, macarrão, ovo, peixe) uma vez. Cozinhar
de novo, ou cozinhar algo que não precisa ser cozido, queima e vira **Cinzas**. Uma Mistura com os ingredientes de uma receita, na mesma ordem, vira esse prato, e qualquer outra Mistura
vira **Gororoba**, que ninguém pede.

### O restaurante

Saia pela parte de baixo da cozinha para chegar ao restaurante, e pela parte de cima dele para
voltar. Um cliente entra no começo e depois a cada 30 segundos, sempre que houver lugar livre,
até seis ao mesmo tempo. Um balão de fala mostra o prato que ele quer. Fique no balcão logo acima
dele e aperte `Espaço` para servir. Se o prato estiver errado, você só recebe um "não!".

| Cliente | Espera | Pede | Paga |
|---|---|---|---|
| **Professor** | 35 s | 1 prato | 2 por ingrediente |
| **Professor rico** | 55 s | 2 pratos, um depois do outro | 2 por ingrediente do primeiro, 1 por ingrediente do segundo, mais uma gorjeta de até 5 |
| **Diretor** | 70 s | 3 pratos | 2 por ingrediente de cada um, mais uma gorjeta de até 19 |

A espera começa quando o cliente entra, e quem espera demais vai embora sem pagar. A
dificuldade, escolhida nas configurações, decide quem entra:

| | **Fácil** | **Médio** | **Brutal** (padrão) |
|---|---|---|---|
| Professor | todos | 5 a cada 8 | 4 a cada 8 |
| Professor rico | | 3 a cada 8 | 2 a cada 8 |
| Diretor | | | 2 a cada 8 |

Quando os cinco minutos acabam, você volta ao menu principal, que mostra a melhor pontuação da
sessão. Uma partida abandonada com `Esc` não conta.

### Receitas

Os ingredientes vão no prato na ordem da lista. `R` abre a mesma lista dentro do jogo.

| Prato | Ingredientes, em ordem |
|---|---|
| Pizza | pão, tomate, queijo |
| A La Minuta | arroz cozido, feijão cozido, ovo cozido, alface, bife cozido |
| Pão com Ovo | pão, ovo cozido |
| Macarrão com Queijo | macarrão cozido, queijo |
| Macarrão com Peixe | macarrão cozido, peixe cozido, ovo cozido |
| Macarrão Bolonhesa | macarrão cozido, bife cozido, tomate |
| Hambúrguer | pão, bife cozido, queijo, alface, pão |
| Marmita Simples | arroz cozido, feijão cozido |
| Salada | alface, tomate, alface |
| Batida de Proteína | bife cozido, peixe cozido, ovo cozido |
| Sanduíche de Peixe | pão, peixe cozido, pão |

<details>
<summary>O livro de receitas também traz uma secreta, a <b>Pizza Demoníaca</b>.</summary>

Pão, cinzas, ovo cozido, cinzas. Cozinhá-la transforma o cozinheiro num demônio, e a partir daí
entra um cliente novo a cada 3 segundos em vez de a cada 30.
</details>

## Como funciona

```mermaid
flowchart LR
    A[Tela de controles] --> B[Menu principal]
    B <--> C[Configurações]
    B --> D[Cozinha]
    D <--> E[Restaurante]
    D -- "5 minutos" --> B
    E -- "5 minutos" --> B
```

A libGDX chama `render()` 60 vezes por segundo, e o
[MenuPrincipal](core/src/main/java/INF_Diner/java/MenuPrincipal.java) decide a cada quadro qual tela desenhar: os controles, as configurações, a partida ou o menu. A tela é 1920×1080, escalada
para caber em qualquer janela ou monitor.

**A partida** fica na [Cozinha](core/src/main/java/INF_Diner/java/Cozinha.java), que contém o [Restaurante](core/src/main/java/INF_Diner/java/Restaurante.java), do cozinheiro e do relógio. Os
clientes continuam chegando, esperando e indo embora enquanto você está na cozinha. Eles são
subclasses da classe abstrata [Cliente](core/src/main/java/INF_Diner/java/Cliente.java), e cada um
decide quanto tempo espera, quantos pratos pede e como paga. Cozinhar uma Mistura compara os nomes
dos ingredientes, em ordem, com cada receita de
[TodasReceitas](core/src/main/java/INF_Diner/java/TodasReceitas.java).

**As duas salas são grades de 8×6 blocos** de 240×180 pixels, escritas como uma matriz no código.
A cozinha, com a linha 0 na parte de baixo da tela:

```java
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 5, 4, 3, 2, 2, 3, 4, 5 }
```

| Número | Bloco |
|---|---|
| `0` | chão |
| `1` | caixa de ingrediente |
| `2` | fogão |
| `3` | prato |
| `4` | lixeira |
| `5` | balcão vazio |

## Como começar

### Requisitos

- Um **JDK**, versão 11 ou mais nova. Foi testado com Java 21.
- Mais nada. O Gradle wrapper baixa o Gradle e a libGDX no primeiro build.

### Compilar e rodar

**Linux**:

```bash
./gradlew lwjgl3:jar
java -jar "lwjgl3/build/lib/INF Diner-1.0.0.jar"
```

**Windows**:

```bash
gradlew.bat lwjgl3:jar
java -jar "lwjgl3\build\lib\INF Diner-1.0.0.jar"
```

O jar traz o jogo com todas as imagens e sons, então roda de qualquer pasta. O jogo abre em tela
cheia, e `Tab` nos menus troca para janela.

Os testes unitários rodam com `./gradlew core:test`.

## Estrutura do projeto

```
core/src/main/java/   o jogo: menus, cozinha, restaurante, clientes, receitas
core/src/test/java/   testes unitários (JUnit 5)
lwjgl3/               inicializador para desktop e ícones da janela
assets/               imagens, música e efeitos sonoros
docs/                 a captura de tela acima
```

## Limitações

- **O jogo é só em português**, nos textos e nas imagens.
- **A melhor pontuação não é salva.** Ela dura até o jogo ser fechado.
- **A tela é 16:9.** Em monitores de outro formato, a imagem é esticada para caber.
- **Não foi testado no macOS.** O inicializador inclui o código padrão da libGDX para o macOS,
  então deve funcionar lá.

## Licença

O código é distribuído sob a [Licença MIT](LICENSE). A maior parte da arte, da música e dos
efeitos sonoros não é nossa. Eles vêm de outros autores e não estão cobertos por ela.
