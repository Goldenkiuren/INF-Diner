# INF Diner

*[Leia em português](README.pt-BR.md)*

[![Java](https://img.shields.io/badge/language-Java-ED8B00?logo=openjdk&logoColor=white)](core/src/main/java/INF_Diner/java)
[![libGDX](https://img.shields.io/badge/engine-libGDX-E74A45)](https://libgdx.com/)
[![Windows | Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-0078D6)](#getting-started)

**INF Diner is a time-management cooking game set in the restaurant of UFRGS's Instituto de
Informática.** You are the cook. The professors come in, line up at the counter and order a
dish. You run between the kitchen and the restaurant, take ingredients from their boxes, cook
them, assemble the recipe on a plate and bring it out before they give up and leave. You have
five minutes to earn as much as you can. The game is in Portuguese.

A team project for the Java programming course at UFRGS, written with
[libGDX](https://libgdx.com/) in 2024 by Augusto Mattei Grohmann,
[Miguel Dutra](https://github.com/minguell) and [Angelo](https://github.com/Angelsolist).

![The kitchen, with a pizza ready to serve](docs/screenshot.png)

## How to play

### Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` / arrows | Move |
| `Space` | Take an ingredient from a box, use the counter (plate, stove, trash), serve a customer |
| `Enter` | Pick up what is on a plate; confirm in menus |
| `R` | Open or close the recipe book. The match stops while it is open. |
| `C` | Show the controls screen (main menu) |
| `Tab` | Switch between fullscreen and a window (menus) |
| `Esc` | Leave the match, go back a screen, or quit from the main menu |

### The kitchen

The ten ingredient boxes line the walls, and the counter along the top has a trash can, a plate
and a stove on each side. Face a box and press `Space` to take its ingredient. The counter is
used from just below it, facing up.

| Counter | `Space` does | `Enter` does |
|---|---|---|
| Plate | Puts down the ingredient or Mistura you carry. Ingredients stack in the order you add them. | Picks up the plate: a single ingredient comes back as it was, two or more become a **Mistura** (a mix) |
| Stove | Cooks what you carry: see below | |
| Trash | Throws away what you carry | |

The stove cooks a raw ingredient (bife, arroz, feijão, macarrão, ovo, peixe) once. Cooking it
again, or cooking anything that needs no cooking, burns it to **Cinzas** (ashes). A Mistura
whose ingredients match a recipe, in the same order, becomes that dish, and any other Mistura
becomes **Gororoba** (slop), which nobody orders.

### The restaurant

Walk off the bottom of the kitchen to reach the restaurant, and off its top to go back. A
customer walks in at the start and then every 30 seconds while a place is free, up to six at a
time. A speech bubble shows the dish they want. Stand at the counter just above them and press
`Space` to serve it. A wrong dish only gets a "não!".

| Customer | Waits | Orders | Pays |
|---|---|---|---|
| **Professor** | 35 s | 1 dish | 2 per ingredient |
| **Professor rico** (rich professor) | 55 s | 2 dishes, one after the other | 2 per ingredient of the first, 1 per ingredient of the second, plus a tip of up to 5 |
| **Diretor** (dean) | 70 s | 3 dishes | 2 per ingredient of each, plus a tip of up to 19 |

The wait starts when a customer walks in, and one who waits too long leaves without paying.
The difficulty, set in the settings, decides who comes in:

| | **Fácil** (easy) | **Médio** (medium) | **Brutal** (default) |
|---|---|---|---|
| Professor | all | 5 in 8 | 4 in 8 |
| Professor rico | | 3 in 8 | 2 in 8 |
| Diretor | | | 2 in 8 |

When the five minutes are up you go back to the main menu, which shows the best score of the
session. A match left with `Esc` doesn't count.

### Recipes

Ingredients go on the plate in the order listed. `R` opens the same list in the game.

| Dish | Ingredients, in order |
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
<summary>The recipe book also lists a secret one, the <b>Pizza Demoníaca</b>.</summary>

Pão, cinzas, ovo cozido, cinzas. Cooking it turns the cook into a demon, and from then on a new
customer walks in every 3 seconds instead of every 30.
</details>

## How it works

```mermaid
flowchart LR
    A[Controls screen] --> B[Main menu]
    B <--> C[Settings]
    B --> D[Kitchen]
    D <--> E[Restaurant]
    D -- "5 minutes" --> B
    E -- "5 minutes" --> B
```

libGDX calls `render()` 60 times a second, and
[MenuPrincipal](core/src/main/java/INF_Diner/java/MenuPrincipal.java) decides each time which
screen draws itself: the controls, the settings, the match or the menu. The screen is
1920×1080, scaled to fit any window or monitor.

**The match** lives in [Cozinha](core/src/main/java/INF_Diner/java/Cozinha.java) (the kitchen),
which owns the [Restaurante](core/src/main/java/INF_Diner/java/Restaurante.java), the cook and
the clock. The customers keep arriving, waiting and leaving while you are in the kitchen. They
are subclasses of the abstract [Cliente](core/src/main/java/INF_Diner/java/Cliente.java), and
each one decides how long it waits, how many dishes it orders and how it pays. Cooking a
Mistura compares its ingredient names, in order, with every recipe in
[TodasReceitas](core/src/main/java/INF_Diner/java/TodasReceitas.java).

**Both rooms are grids of 8×6 tiles** of 240×180 pixels, written as a matrix in the code. The
kitchen, with row 0 at the bottom of the screen:

```java
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 1, 0, 0, 0, 0, 0, 0, 1 },
{ 5, 4, 3, 2, 2, 3, 4, 5 }
```

| Number | Tile |
|---|---|
| `0` | floor |
| `1` | ingredient box |
| `2` | stove |
| `3` | plate |
| `4` | trash can |
| `5` | empty counter |

## Getting started

### Requirements

- A **JDK**, version 11 or newer. It was tested with Java 21.
- Nothing else: the Gradle wrapper downloads Gradle and libGDX on the first build.

### Build and run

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

The jar holds the game with all its images and sounds, so it runs from any folder. The game
starts in fullscreen, and `Tab` in the menus switches to a window.

The unit tests run with `./gradlew core:test`.

## Project layout

```
core/src/main/java/   the game: menus, kitchen, restaurant, customers, recipes
core/src/test/java/   unit tests (JUnit 5)
lwjgl3/               desktop launcher and window icons
assets/               images, music and sound effects
docs/                 the screenshot above
```

## Limitations

- **The game is only in Portuguese**, in the text and in the images.
- **The best score is not saved.** It lasts until the game is closed.
- **The screen is 16:9.** On monitors of another shape the picture is stretched to fit.
- **It has not been tried on macOS.** The launcher includes libGDX's standard macOS startup
  code, so it should work there.

## License

The code is released under the [MIT License](LICENSE). Most of the art, music and sound effects
are not ours: they come from other authors and are not covered by it.
