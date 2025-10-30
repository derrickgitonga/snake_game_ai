# Snake Game AI

A classic Snake game implementation with a twist: an AI agent that learns to play the game using a Reinforcement Learning algorithm (Q-Learning). This project demonstrates the fundamentals of RL by training an agent to master the Snake game from scratch.

![Python](https://img.shields.io/badge/Python-3.6%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-success)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Demo](#demo)
- [Installation](#installation)
- [Usage](#usage)
  - [Playing Manually](#playing-manually)
  - [Training the AI](#training-the-ai)
  - [Watching the Trained AI](#watching-the-trained-ai)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

## Overview

This project consists of two main components:
1.  A fully functional Snake game built with Pygame.
2.  An AI agent that uses a Q-Learning algorithm to learn the optimal policy for playing the game, maximizing its score by eating food and avoiding collisions.

It's an excellent resource for anyone interested in getting started with Reinforcement Learning and seeing a practical, visual application of these concepts.

## Features

- **Classic Snake Gameplay**: Smooth and responsive controls for manual play.
- **Reinforcement Learning AI**: Implements Q-Learning to train an autonomous agent.
- **State Representation**: Efficiently models the game state for the AI's decision-making process.
- **Customizable Parameters**: Easily adjust learning rate, discount factor, exploration rate, and more.
- **Visualization**: Watch the AI learn and play in real-time with a Pygame interface.
- **Model Persistence**: Save and load trained Q-tables to avoid retraining.

## Demo

*You can add a GIF or screenshot here once you have one.*

![AI Snake Game Demo](demo/demo.gif) <!-- Example, replace with your own -->

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/derrickgitonga/snake_game_ai.git
    cd snake_game_ai
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    # On Windows
    venv\Scripts\activate
    # On macOS/Linux
    source venv/bin/activate
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

### Playing Manually

To play the game yourself and get a feel for it:
```bash
python main.py --mode human
