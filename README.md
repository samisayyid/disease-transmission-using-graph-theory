
# Disease Transmission Simulation Using Graph Theory

## Overview

An independent computational project investigating
disease transmission on contact networks using
a deterministic Susceptible-Infected-Recovered (SIR)
model.

The project explores the relationship between graph
structure, shortest-path distance, eccentricity,
diameter and disease transmission dynamics.

## Mathematical Concepts

- Simple undirected graphs
- Vertex neighbourhoods
- Graph connectivity
- Shortest-path distance
- Eccentricity and diameter
- Deterministic SIR model

## Graph Structures

The computational experiments compare four contact networks:

- Path graph
- Cycle graph
- Complete graph
- Random graph

![Contact Networks](contact_networks.png)

## Simulation Results

| Graph | Infection Reach Time | Peak Infected | End Time |
|---|---:|---:|---:|
| Path Graph | 5 | 2 | 7 |
| Cycle Graph | 3 | 4 | 5 |
| Complete Graph | 1 | 6 | 3 |
| Random Graph | 2 | 5 | 4 |

![SIR Simulation Results](sir_simulation_results.png)

## Tools and Technologies

- Python
- NetworkX
- Matplotlib
- Jupyter Notebook
- LaTeX / Overleaf

## Project Documentation

- [Computational Project Report (PDF)](Disease_Transmission_Using_Graph_Theory.pdf)
- [Python Implementation (Jupyter Notebook)](Disease_Transmission_Using_Graph_Theory.ipynb)

## Applications

- Mathematical epidemiology
- Healthcare network modelling
- Contact network analysis
- Computational graph theory
- Network science

## Limitations

The model uses deterministic transmission rules,
fixed infectious periods and small synthetic networks.
It is intended for mathematical investigation and
educational simulation, not prediction of actual
disease outbreaks.

## Author

**Sami Ullah**

Research interests: Graph Theory, Discrete Mathematics,
Combinatorics and Network Science.
