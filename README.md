# Wumpus Logic Agent (Single‑File Web App)

This project is a **single `index.html`** that runs entirely in the browser and demonstrates a Wumpus World–style grid with a **propositional-logic Knowledge Base (KB)** and **resolution refutation** inference.

## What’s included

- **Dynamic grid**: choose Rows × Columns
- **Random hazards**: pits + a wumpus are placed randomly each run
- **Percepts**:
  - **Breeze** when adjacent to a pit
  - **Stench** when adjacent to the wumpus
  - **Glitter** on the gold cell
- **KB (CNF clauses)**:
  - The agent TELLs facts and biconditionals (converted into CNF clauses)
  - The agent ASK s whether cells are safe using **resolution refutation**
- **Visualization + metrics**: grid state, percept indicators, KB clause view, inference step counter, move counter, etc.

## How to run

### Option A (simplest)

Open `index.html` directly in your browser (double‑click it).

### Option B (recommended: local server)

Some browsers apply extra restrictions to `file://` pages. Running a tiny local server avoids issues.

Using Python (if available):

```bash
python3 -m http.server 5173
```

Then open `http://127.0.0.1:5173` in your browser.

Or using Node:

```bash
npx serve .
```

## Controls

- Click **INITIALIZE WORLD** to generate a new world.
- Use the **arrow keys** or the on-screen direction buttons to move.
- Press **G** (or click ✦) to **grab gold** when you are on the gold cell.
- Use **AUTO STEP** to let the agent traverse automatically (speed adjustable).

## Files

- `index.html`: everything (UI + logic + inference engine)

