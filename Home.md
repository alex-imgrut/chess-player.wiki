# Business requirements
## Introduction
Chess Player is able to ingest chess games and replay them graphically step-by-step.

## Use cases
1. Nominal use case : user loads a game sequence and plays it step-by-step (back and forth)
2. Persistence : user loads a game, plays some steps and quits; later on user start the application and wants to retrieve it in the same state he left
3. Robustness : invalid game sequences (syntax or semantic errors) are detected and raise an error
4. Chess Player supports most common game sequence notation (further to be extended to support several notations with auto-detection)
5. User shall be able to store game sequences and replay them
6. Ability to start a game sequence from a state that is not the initial one (how to manage that?)
7. Chess Player supports automatic play mode (e.g. configurable panorama)

## System requirements
TBD

## Open points
1. What notation(s) shall Chess Player support?

## Technologies
* C++
* [SDL](https://www.libsdl.org/)
* Visual Studio Community 2015 with Update 3
* GitHub
* [Unit testing](https://www.codeproject.com/tips/1085171/how-to-do-unit-testing-with-cplusplus-in-visual-st)

# System architecture
## Block diagram
TBD
## State machine
TBD

# Implementation
TBD

# Organization

## Sprint 1 (01.08.2017-22.08.2017)
Objectives
*Ramp-up Visual Studio, C++, SDL, unit testing
*Define system architecture and state machine
