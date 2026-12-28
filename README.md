# Hibridizador: orbital hybridization simulator

Live site: https://fuska2.github.io/hibridizador/

A C++ program that samples electron clouds from |ψ|² by Monte Carlo
(hydrogen orbitals, sp/sp²/sp³ carbon hybrids, C–H and O–H bonds, CH₄, H₂O),
computes the H₂⁺ energy curve (LCAO) and solves H₂ with Hartree-Fock (STO-3G).
The results are exported as JSON/CSV and shown in an interactive 3D web viewer.

## What I made and what I had help with
- **C++ core** (`simulador.cpp`, `h2plus.cpp`, `hartree_fock.cpp`): I typed, ran,
  debugged and extended it with the help of Claude (AI).
  The menu-based program structure is my own.
- **Web pages** (`docs/`): mostly written by Claude at my request; I tested and published them.
- **estudos/**: my first programs, kept to show how the project grew.

## Sources
Harvard CS50 · MIT OCW 5.61 · Szabo & Ostlund, *Modern Quantum Chemistry* ·
Slater's rules · Pauling electronegativity · Three.js

## How to run
g++ -std=c++17 simulador.cpp -o simulador
./simulador   (type "exportar" to generate the clouds for the site)
