# 🎮 Tic Tac Toe Game

A simple and interactive **Tic Tac Toe** game built using **HTML, CSS, and JavaScript**.  
Play against a friend in this classic 3x3 grid game!

---

## 🚀 Live Demo
[Click here to play](https://renu-kg.github.io/Tic-Tac-Toe/)  

---

## ✨ Features
- Two-player mode (play with a friend on the same device)
- Interactive and responsive UI
- Detects wins, losses, and draws
- Option to restart the game

---

## 🛠️ Tech Stack
- **HTML** – structure  
- **CSS** – styling and layout  
- **JavaScript** – game logic  

---

## 🎮 How to Play
1. Open the deployed site or run locally.  
2. Player 1 is **X**, Player 2 is **O**.  
3. Take turns placing your marks on the 3x3 board.  
4. The first to align 3 marks (row, column, or diagonal) wins!  
5. If the board fills up with no winner → it’s a **Draw**.  

---

## 📂 Run Locally
```bash
# Clone the repository
git clone https://github.com/renu-kg/Tic-Tac-Toe.git

# Open index.html in your browser
```

## 🧑‍💻 JavaScript Concepts Used

This project showcases some **core JavaScript programming concepts**:

### 🎯 Event Listeners
Used to detect clicks on each cell of the Tic Tac Toe board.
```js
cells.forEach(cell => {
  cell.addEventListener("click", handleClick);
});
```
