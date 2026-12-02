# Rubik's Cube Solver — make.fun bounty entry

Kociemba two-phase IDA* solver (twist / flip / slice + CP / EP / MP
pruning tables, all derived from a 3D cubie model and verified against it).

## Run

```
node bot/main.ts
```

The program reads one 54-letter facelet string (Kociemba order, faces
U, R, F, D, L, B) from `cube.txt` in the working directory (or next to the
script), from a file path or bare string on the command line, or from
stdin (one facelet string per line), and writes the solving move string
to stdout, one line per instance.

- Half-turn metric: U, U2 and U' each count one move.
- Pure Node.js standard library only; tables are embedded as base64.
- Typical solution: ~20-24 moves in ~2-3 seconds per cube.
