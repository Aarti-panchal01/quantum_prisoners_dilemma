# 🌐 Quantum Prisoner's Dilemma - Multiplayer + QRNG

![Two players choose and the payoff appears](docs/screenshot.png)

**How quantum is it?** The "quantum" choice asks a real quantum random number service, and falls back to ordinary random numbers if that fails. The game itself is the classic one.

This advanced version allows players to input strategies simultaneously. If a player chooses "Quantum", the decision (C or D) is resolved using true quantum randomness via ANU QRNG API.

## Features
- Two-player input panel
- Real QRNG API integration (https://qrng.anu.edu.au/)
- Visual feedback and strategy resolution
- Classic payoff matrix visualization

## How to Run
```bash
streamlit run app.py
```

## Requirements
- Python 3.7+
- Streamlit
- NumPy
- Matplotlib
- Requests

## Created by
Aarti Panchal  
B.Tech AIML, PES University  
April 2025

## Why I built it

I wanted to play with game theory and use a real source of quantum randomness.

## What I learned

Calling an outside service means planning for the day it does not answer.

## With more time

Make it a real quantum game with entangled players.

## Status

Finished. One of seven small projects from April 2025, my second semester. All seven are together in [Quantum.projects](https://github.com/Aarti-panchal01/Quantum.projects).
