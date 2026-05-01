# Dynamic Wumpus Logic Agent

This is my Artificial Intelligence assignment project.  
The project is a simple web-based Wumpus World game where an agent uses logic to find safe cells before moving.

The main idea of this project is to show how a Knowledge-Based Agent works using Propositional Logic, CNF clauses, and Resolution Refutation.

---

## Project Overview

In this project, the agent is placed inside a grid world. The grid contains hidden dangers such as pits and a Wumpus. The agent does not know where these dangers are at the start.

The agent receives hints from the environment:

- Breeze means there may be a pit nearby.
- Stench means there may be a Wumpus nearby.
- No Breeze means nearby cells do not have a pit.
- No Stench means nearby cells do not have the Wumpus.

Using this information, the agent updates its Knowledge Base and tries to prove which cells are safe.

---

## Features

This project includes:

- Dynamic grid size
- Random starting position of the agent
- Random pit placement
- Random Wumpus placement
- Breeze and Stench percepts
- Knowledge Base for storing logic rules
- CNF-style clause storage
- Resolution Refutation for inference
- Safe cell detection
- Simple web-based interface
- Dashboard for current agent position, percepts, KB size, and resolution steps

---

## Technologies Used

This project is made using:

- HTML
- CSS
- JavaScript

No backend is used.  
No database is used.  
No external library is required.

The project can run directly in a web browser.

---

## How to Run the Project

### Method 1: Run Directly

Download the project files.

Open the file:

```text
index.html
