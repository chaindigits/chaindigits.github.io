# Chain Digits (HTML, CSS, JavaScript)

A captivating browser-based puzzle game where you **connect numbered cells in sequential order** while filling the entire grid. Built entirely with **HTML, CSS, and vanilla JavaScript** - no frameworks or dependencies required.

## 🎮 Features

### Core Gameplay
* **20 unique handcrafted levels** across 4 difficulty tiers
* **Connect numbers sequentially** (1→2→3...) using adjacent cells
* **Fill every cell** in the grid to complete each level
* **Smart path validation** - only horizontal and vertical moves allowed
* **Multiple grid sizes**: 5×5, 6×6, 7×7, 8×8, 9×9, and 10×10
* **Intuitive drag-and-draw** mechanics for smooth gameplay

### Advanced Features
* **💡 Intelligent Hint System** - Advanced backtracking solver finds optimal paths
  - Uses depth-first search with pruning
  - Manhattan distance heuristics for number targeting
  - Reachability validation to prevent dead ends
  - Timeout protection for complex puzzles
* **↶ Unlimited Undo** - Revert to any previous state
* **🏆 Comprehensive Leaderboard** - Track best times for each level
  - Organized by difficulty (Easy/Medium/Hard/Expert)
  - Top 10 times per level with timestamps
  - Visual ranking indicators (🥇🥈🥉)
* **💾 Auto-save Progress** - Game state persists across sessions
* **⏱ Precision Timer** - Track completion times down to the second
* **✓ Progress Tracking** - Visual indicators for completed levels
* **📱 Fully Responsive** - Optimized for desktop, tablet, and mobile

### UI/UX
* Beautiful gradient design with smooth animations
* Real-time coverage percentage display
* Touch-optimized controls for mobile devices
* Animated success/error feedback
* Celebration dialog with time statistics
* Difficulty progression system
* Comprehensive how-to-play instructions

## 🚀 Getting Started

### Play Locally

1. Clone this repository:

   ```bash
   git clone https://github.com/chaindigits/chaindigits.github.io
   ```
2. Navigate to the project folder:

   ```bash
   cd chaindigits.github.io
   ```
3. Open `index.html` in your browser.

That's it! No build tools, npm packages, or server required.

## 🌐 Play Online

You can access the latest version live here: **[chaindigits.github.io](https://chaindigits.github.io)**

## 🎯 How to Play

### Basic Controls
- **Click or Drag**: Draw path through cells
- **Mouse/Touch**: Start at number 1, drag through adjacent cells
- **Undo Button**: Revert to previous state
- **Reset Button**: Start level from beginning
- **Hint Button**: Automatically fill next cell using optimal solution

### Game Rules
1. **Start at number 1** - Always begin your path at the cell marked "1"
2. **Connect in order** - Visit numbered cells sequentially (1→2→3...)
3. **Adjacent moves only** - Move horizontally or vertically (no diagonals)
4. **Fill every cell** - Complete the level by filling all cells in the grid
5. **Backtrack allowed** - Drag back over your path to undo recent moves
6. **Use hints wisely** - The hint system uses advanced algorithms to find solutions

### Difficulty Levels
- **Easy (Levels 1-5)**: 5×5 and 6×6 grids - Perfect for learning
- **Medium (Levels 6-10)**: 7×7 grids - Strategic thinking required
- **Hard (Levels 11-15)**: 8×8 grids - Complex path planning
- **Expert (Levels 16-20)**: 9×9 and 10×10 grids - Ultimate challenge

## 📂 Project Structure

```
index.html       # Complete game in a single file
                 # - HTML structure
                 # - CSS styling with responsive design
                 # - JavaScript game logic and solver
favicon.ico      # Game icon
```

## 🛠️ Technologies Used

* **HTML5** - Semantic structure and canvas graphics
* **CSS3** - Modern layouts with Grid/Flexbox, animations, and gradients
* **JavaScript (ES6+)** - Game logic and puzzle solver
  - Canvas API for path visualization
  - LocalStorage for persistence
  - Backtracking algorithm with optimizations
  - Manhattan distance heuristics
  - Reachability validation using BFS

## 🧠 Solver Implementation

The hint system uses a sophisticated backtracking algorithm:

1. **Depth-First Search** - Explores all possible paths systematically
2. **Priority Heuristics** - Prioritizes moves toward next numbered cell using Manhattan distance
3. **Reachability Check** - Validates that all remaining cells can be reached before committing to a move
4. **Pruning** - Eliminates invalid paths early to improve performance
5. **Timeout Protection** - Prevents infinite loops on extremely complex puzzles
6. **Optimal Path Finding** - Guarantees solution if one exists

### Algorithm Complexity
- **Time**: O(4^n) worst case, heavily optimized with pruning
- **Space**: O(n) for recursion stack where n = grid size²

## 📱 Browser Compatibility

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Customization

The game uses CSS custom properties for easy theming:
- Gradient backgrounds for visual appeal
- Responsive cell sizing based on grid dimensions
- Smooth animations for user feedback
- Color-coded difficulty indicators

## 📜 License

This project is released under the **MIT License**. Feel free to use, modify, and distribute.

## 🙌 Acknowledgments

Inspired by classic number-connecting puzzle games, enhanced with modern web technologies and intelligent solving algorithms.

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs or gameplay issues
- Suggest new level designs
- Propose algorithm improvements
- Submit pull requests
- Improve documentation

## 💡 Tips for Players

- **Plan ahead** - Look at all numbered positions before starting
- **Use undo freely** - Experiment with different paths
- **Corner strategy** - Often efficient to work from corners inward
- **Hint sparingly** - Try solving yourself first for better satisfaction
- **Beat your times** - Replay levels to improve leaderboard rankings

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

**Enjoy playing Chain Digits!** 🔗🎮