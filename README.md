
# Gochess: Terminal-Based Multiplayer Chess in Go ♟️

Gochess is a command-line multiplayer chess application built entirely in Go. It allows two players to connect over a network and play a classic game of chess with a fully interactive terminal-based interface. Designed with modularity and simplicity in mind, Gochess demonstrates core networking, game state management, and terminal UI in Go — making it ideal for learning systems programming and real-time multiplayer logic.

---

## 🚀 Features (MVP)

### 🔗 Multiplayer Networking
- **Server**: Listens on TCP, manages the entire game state, and coordinates turns between two players.
- **Client**: Connects to the server, sends moves, and receives real-time game state updates.

### 🧱 Terminal User Interface (TUI)
- Clean and dynamic chessboard rendered in ASCII or Unicode characters.
- Chessboard includes coordinate labels (a8 to h1).
- The board updates in real time after each move.

### ♜ Complete Chess Logic
- All FIDE-standard legal moves for pieces are implemented.
- Special moves:
  - **Castling** (both sides)
  - **En Passant**
  - **Pawn Promotion** (to Queen, Rook, Bishop, or Knight)
- **Check / Checkmate** detection
- Move validation enforced strictly per turn

### 🗂️ Game State Management
- Turn-based logic and move legality enforced on the server.
- Full **move history tracking**
- Game-ending conditions detected:
  - Checkmate
  - Stalemate
  - Insufficient material
  - Fifty-move rule

### 💬 User Interaction
- Input moves in standard algebraic notation (e.g., `e2e4`, `Ng1f3`)
- Support for simple in-game commands: `/resign`, `/draw`, etc.

---

## 💡 Future Plans (Post-MVP)

- ⏱️ **Time Control**: Add chess clocks (e.g., blitz, rapid)
- 🤖 **AI Opponent**: Play against a basic minimax-powered engine
- 🗨️ **In-Game Chat**: Simple message exchange between players
- 🧑‍🤝‍🧑 **Spectator Mode**: Let others watch without participating
- 💾 **Saved Games**: Save and resume games
- 📄 **FEN Support**: Load/export positions using Forsyth-Edwards Notation

---

## 🛠️ Build and Run

### Prerequisites
- Go 1.20 or above

### Clone and Build
```bash
git clone https://github.com/yourusername/gochess.git
cd gochess
go build -o gochess
```

### Run Server
```bash
./gochess server
```

### Run Client (on another terminal or machine)
```bash
./gochess client --host=127.0.0.1 --port=8080
```

---

## 🧠 Learnings

This project demonstrates:
- Building networked multiplayer applications in Go
- Designing robust terminal UIs with minimal dependencies
- Managing turn-based game state
- Enforcing chess rules and edge cases like en passant and stalemates

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

## 🙌 Contributions

Contributions, issues, and feature requests are welcome. Feel free to open a pull request or create an issue!

---

## 👤 Author

**Harsha Vardhan**  
🔗 [GitHub](https://github.com/hvardhan1024)  
🧠 Passionate about systems, Go, and chess engines.
