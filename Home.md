# Chess Player

## Introduction
One of the best ways to learn playing chess is to analyze other players'strategy.
Problem is, game sequences are usually encoded with chess notations, like :

1. e4 e5
2. Nf3 d6
3. d4 Bg4
4. d4xe5 Bxf3
5. Qxf3 d6xe5
6. Bc4 Nf6
7. ...

This kind of notation (there are several notations) is difficult to visualize, especially for a beginner.
Idea for Chess Player is to provide a graphical way to visualize game sequences and be able to play them back and forth step-by-step.

## Technologies
* C++
* [SFML](https://www.sfml-dev.org/)
* Visual Studio Community 2015 with Update 3
* GitHub
* [Unit testing](https://www.codeproject.com/tips/1085171/how-to-do-unit-testing-with-cplusplus-in-visual-st)

## Business

### Notation
* [SAN - Standard Algebraic Notation](https://en.wikipedia.org/wiki/Algebraic_notation_(chess))
* [PGN - Portable Game Notation](https://en.wikipedia.org/wiki/Portable_Game_Notation)
* [FEN - Forsyth–Edwards Notation](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation)
* "Storing the starting position is accomplished with a SetUp tag and an FEN string using the definitions for traditional chess games"

### Use cases
1. Nominal use case : user loads a game sequence and plays it step-by-step (back and forth)
2. Persistence : user loads a game, plays some steps and quits; later on user start the application and wants to retrieve it in the same state he left
3. Robustness : invalid game sequences (syntax or semantic errors) are detected and raise an error
4. Chess Player supports most common game sequence notation (further to be extended to support several notations with auto-detection)
5. User shall be able to store game sequences and replay them
6. Ability to start a game sequence from a state that is not the initial one (how to manage that?)
7. Chess Player supports automatic play mode (e.g. configurable panorama)

## System architecture

### State machine
TBD

### Block diagram
[[https://github.com/alex-imgrut/chess-player/blob/master/doc/pics/architecture.png|alt=System architecture]]

Each block has a specific role:
* **Engine** : this is the core module, containing main process and reacting to events (it is also responsible for drawing the main panel)
* **Games Manager** : that module is called to load/save game sequences (game sequences are saved to files and can be re-loaded)
* **Vector Generator** : a game sequence is represented internally as a vector of successive positions, this module is responsible for converting a PGN representation into a position vector
* **Board Drawer** : this module is responsible for drawing the chess board according to a position vector, it is called each time the user clicks on next or previous buttons

### System requirements
TBD

## Implementation

### Engine
GUI is made of one single main screen following more or less this canvas:

[[https://github.com/alex-imgrut/chess-player/blob/master/doc/pics/main_screen.png|alt=Chess Player main screen]]

### Games Manager
TBD

### Vector Generator
TBD

### Board Drawer
TBD

## Organization

### Sprint 1 (01.08.2017-22.08.2017)
Objectives
* Ramp-up Visual Studio, C++, SFML, unit testing
* Define system architecture and state machine

### Sprint 2 (23.08.2017-13.09.2017)
Objectives
* Implement Board Drawer module (incl. documentation and unit tests)
* Implement Vector Generator module (incl. documentation and unit tests)
