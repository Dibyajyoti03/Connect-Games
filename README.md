# Connect 4 Game

A classic Connect 4 game built with HTML, CSS, and vanilla JavaScript. Players take turns dropping colored pieces into a 6x7 grid, trying to connect four pieces in a row horizontally, vertically, or diagonally.

## Features

- **Two-Player Gameplay**: Alternating turns between Player 1 (yellow) and Player 2 (red)
- **Random Starting Player**: Game randomly selects which player goes first
- **Win Detection**: Automatic detection of winning combinations in all directions:
  - Horizontal (rows)
  - Vertical (columns)  
  - Diagonal (both directions)
- **Game Over Detection**: Handles board full scenarios
- **Responsive Design**: Clean, modern interface with visual player indicators
- **Restart Functionality**: Easy game reset with start screen overlay

## How to Play

1. Open `index.html` in your web browser
2. Click "Start Game" to begin
3. Players take turns clicking on columns to drop their pieces
4. Pieces fall to the lowest available slot in the selected column
5. First player to connect 4 pieces in a row wins!
6. Game ends when someone wins or the board is full

## File Structure

```
connect4-game/
│
├── index.html          # Main HTML structure
├── style.css           # Game styling and layout
├── script.js           # Game logic and functionality
└── README.md           # This file
```

## Game Rules

- **Objective**: Be the first player to connect 4 pieces in a row
- **Players**: 2 players (Player 1: Yellow, Player 2: Red)
- **Board**: 6 rows × 7 columns grid
- **Winning**: Connect 4 pieces horizontally, vertically, or diagonally
- **Turns**: Players alternate turns, starting with a randomly selected player

## Technical Details

### Key Components

- **Matrix Representation**: 6x7 array to track game state
- **Win Detection Algorithm**: Checks all possible winning combinations after each move
- **Piece Placement Logic**: Handles gravity simulation for dropping pieces
- **Player Management**: Alternates between players and tracks current turn

### Core Functions

- `matrixCreator()`: Builds the game grid DOM elements
- `fillBox()`: Handles player clicks and piece placement
- `setPiece()`: Places pieces in the correct position with gravity
- `winCheck()`: Determines if current move results in a win
- `verifyArray()`: Checks arrays for 4 consecutive matching pieces

## Browser Compatibility

- Modern browsers supporting ES6+ features
- Chrome, Firefox, Safari, Edge (latest versions)
- Mobile responsive design

## Installation & Setup

1. Clone or download the project files
2. Ensure all three files are in the same directory:
   - `index.html`
   - `style.css` 
   - `script.js`
3. Open `index.html` in your web browser
4. No additional dependencies or setup required!

## Customization

### Styling
- Modify `style.css` to change colors, fonts, or layout
- Player piece colors defined in `.player1` and `.player2` classes
- Grid styling controlled by `.grid-box` and `.container` classes

### Game Logic
- Adjust grid size by modifying the `initialMatrix` array
- Change win condition from 4 to other values in `verifyArray()`
- Modify player count or starting conditions in `startGame()`

## Future Enhancements

- [ ] AI opponent with difficulty levels
- [ ] Score tracking across multiple games  
- [ ] Animation effects for falling pieces
- [ ] Sound effects and background music
- [ ] Customizable grid sizes
- [ ] Online multiplayer support

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

Feel free to fork this project and submit pull requests for improvements or bug fixes. All contributions are welcome!

## 👨‍💻 Author

**Dibyajyoti Mohanty**  
📧 Email: dibyajyotimty508@gmail.com  
GitHub: [@Dibyajyoti03](https://github.com/Dibyajyoti03)