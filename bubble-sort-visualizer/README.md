# Algorithm Visualizer ++

Interactive algorithm visualization for students — built with pure HTML, CSS, and JavaScript.

By **Ram Mohan Kunwar**

## Algorithms

### Sorting
| Page | Algorithm | Complexity |
|------|-----------|------------|
| [bubble-sort.html](bubble-sort.html) | Bubble Sort | O(n²) |
| [insertion-sort.html](insertion-sort.html) | Insertion Sort | O(n²) |
| [quick-sort.html](quick-sort.html) | Quick Sort | O(n log n) |
| [merge-sort.html](merge-sort.html) | Merge Sort | O(n log n) |

### Searching
| Page | Algorithm | Complexity |
|------|-----------|------------|
| [linear-search.html](linear-search.html) | Linear Search | O(n) |
| [binary-search.html](binary-search.html) | Binary Search | O(log n) |

### Advanced
| Page | Algorithm | Complexity |
|------|-----------|------------|
| [recursion.html](recursion.html) | Recursion Visualizer | Call stack + tree |
| [hashmap.html](hashmap.html) | Hashmap (Chaining) | O(1) avg |
| [graph-visualizer.html](graph-visualizer.html) | Graph Algorithms | BFS, DFS, Dijkstra, Prim's, Topological Sort, Connected Components |

## How to Use

Open `index.html` in any browser — no build tools, no server, no dependencies.

Navigate to any algorithm page, adjust speed/size, and press **Play** to watch the visualization.

### Controls
- **Play / Search / Start** — Run the algorithm
- **Stop** — Halt and restore original state
- **Reset** — Generate a new random array
- **Speed** — Adjust animation speed
- **Size** — Change array/node count
- **Pause** — Click play again to pause/resume

## Project Structure

```
bubble-sort-visualizer/
├── index.html              # Hub page with cards linking to all visualizers
├── shared.css              # Shared styles (background, layout, controls, bar visualizer)
├── bubble-sort.html        # Bubble Sort visualizer
├── insertion-sort.html     # Insertion Sort visualizer
├── quick-sort.html         # Quick Sort visualizer
├── merge-sort.html         # Merge Sort visualizer
├── linear-search.html      # Linear Search visualizer
├── binary-search.html      # Binary Search visualizer
├── recursion.html          # Recursion visualizer (call stack + tree)
├── hashmap.html            # Hashmap visualizer (chaining)
└── graph-visualizer.html   # Graph algorithm visualizer (BFS, DFS, Dijkstra, etc.)
```

## Tech Stack

- Pure HTML/CSS/JavaScript — zero dependencies, zero build steps
- Each page is self-contained with shared styles via `shared.css`
- Async/await animation system with pause/stop/resume
- Dark theme with animated backgrounds and glassmorphism UI
- SVG-based rendering for graph algorithms
