# Sudoku Solver & Game System

## 1. Problem Statement

A Sudoku puzzle is a constraint satisfaction problem over a partially filled `N×N` grid partitioned into `√N × √N` regions. The player must fill every empty cell with a digit from `1` to `N` such that each row, column, and region contains every digit exactly once.

The system must validate arbitrary boards, solve puzzles efficiently, generate new puzzles with controllable difficulty, and provide a full game experience with hints, timing, and scoring — all while supporting multiple board sizes.

## 2. Requirements

### Functional

| ID | Requirement |
|----|-------------|
| F1 | Validate a board against Sudoku rules (rows, columns, regions) |
| F2 | Solve a board using backtracking with constraint propagation |
| F3 | Generate puzzles at Easy, Medium, Hard, and Expert difficulty |
| F4 | Support 4×4, 6×6, 9×9, and 16×16 board sizes |
| F5 | Provide hints (fill one correct cell) |
| F6 | Track elapsed time and compute a score |
| F7 | Undo/redo player moves |
| F8 | Save and restore board state (snapshot) |

### Non-Functional

| ID | Requirement |
|----|-------------|
| NF1 | Solve any valid 9×9 puzzle in under 100ms |
| NF2 | Generated puzzles must have a unique solution |
| NF3 | Hint system must never reveal a cell the player already filled correctly |

## 3. Core Entities / Domain Model

| Entity | Role |
|--------|------|
| **Cell** | A single position on the board — holds a value, a flag for whether it's a given clue, and candidate marks |
| **Board** | The N×N grid of Cells. Knows the size, sub-grid dimensions, and region layout. Owns validation and constraint-checking |
| **SolverStrategy** | Pluggable solving algorithm (Strategy pattern) |
| **PuzzleGenerator** | Produces puzzles given a difficulty and board size |
| **GameSession** | Ties everything together — holds the current board, the solved board, the player's moves, the timer, and the score |
| **Move** | A single player action (set cell, clear cell) used for undo/redo |
| **BoardSnapshot** | Immutable copy of board state for save/restore (Memento) |
| **Timer** | Counts elapsed time and emits ticks to observers |
| **Scorer** | Computes score based on difficulty, time, and hints used |

## 4. Class Diagram

```mermaid
classDiagram
    class Cell {
        +int value
        +bool isGiven
        +Set~int~ candidates
        +bool isEmpty()
        +bool isFilled()
    }

    class Board {
        +int size
        +int boxRows
        +int boxCols
        +Cell[][] grid
        +isValid() bool
        +isComplete() bool
        +getRow(int) Cell[]
        +getCol(int) Cell[]
        +getBox(int, int) Cell[]
        +isSafe(int row, int col, int num) bool
        +clone() Board
    }

    class SolverStrategy {
        <<interface>>
        +solve(Board) bool
        +getName() string
    }

    class BacktrackingSolver {
        +solve(Board) bool
    }

    class ConstraintPropagationSolver {
        +solve(Board) bool
    }

    class PuzzleGenerator {
        +generate(int size, Difficulty) Board
    }

    class Difficulty {
        <<enumeration>>
        EASY
        MEDIUM
        HARD
        EXPERT
    }

    class GameSession {
        -Board board
        -Board solution
        -Stack~Move~ undoStack
        -Stack~Move~ redoStack
        -Timer timer
        -Scorer scorer
        +start()
        +setCell(int row, int col, int value) bool
        +getHint() HintResult
        +undo()
        +redo()
        +saveSnapshot() BoardSnapshot
        +restoreSnapshot(BoardSnapshot)
        +getScore() int
    }

    class Move {
        +int row
        +int col
        +int oldValue
        +int newValue
    }

    class BoardSnapshot {
        -int[][] grid
        +restore() Board
    }

    class Timer {
        -int elapsedSeconds
        -List~Observer~ observers
        +start()
        +stop()
        +reset()
        +getElapsed() int
    }

    class Scorer {
        +calculate(Difficulty, int time, int hintsUsed) int
    }

    class Observer {
        <<interface>>
        +update()
    }

    class ScoreDisplay {
        +update()
    }

    class TimerDisplay {
        +update()
    }

    Board --> Cell : contains
    BacktrackingSolver ..|> SolverStrategy
    ConstraintPropagationSolver ..|> SolverStrategy
    GameSession --> SolverStrategy : uses
    GameSession --> PuzzleGenerator : uses
    PuzzleGenerator --> Difficulty
    PuzzleGenerator --> SolverStrategy : uses solver to verify uniqueness
    GameSession --> Move : manages stacks
    GameSession --> BoardSnapshot : creates/restores
    GameSession --> Timer : has
    GameSession --> Scorer : has
    Timer --> Observer : notifies
    ScoreDisplay ..|> Observer
    TimerDisplay ..|> Observer
    GameSession --> Board : contains
```

## 5. Design Patterns Used

| Pattern | Role | Participants |
|---------|------|-------------|
| **Strategy** | Interchangeable solving algorithms | `SolverStrategy` (interface), `BacktrackingSolver`, `ConstraintPropagationSolver` |
| **Template Method** | Algorithm skeleton for puzzle generation | `AbstractGenerator` defines the fixed `generate → solve → remove cells` pipeline; subclasses override the removal heuristic |
| **Command** | Undo/redo for player moves | `Move` (command object), `GameSession` (invoker with undo/redo stacks) |
| **Observer** | Decoupled timer/score updates | `Timer`, `Scorer` (subjects), `TimerDisplay`, `ScoreDisplay` (observers) |
| **Memento** | Save/restore board snapshots | `BoardSnapshot` (memento), `GameSession` (originator & caretaker) |
| **Factory Method** | Board construction for different sizes | `BoardFactory.create(size)` returns `Board4x4`, `Board6x6`, `Board9x9`, `Board16x16` |

## 6. Implementation

### C++

```cpp
#include <algorithm>
#include <chrono>
#include <cmath>
#include <functional>
#include <iostream>
#include <memory>
#include <numeric>
#include <optional>
#include <random>
#include <set>
#include <sstream>
#include <stack>
#include <stdexcept>
#include <string>
#include <vector>

// ============================================================
// Cell
// ============================================================
class Cell {
public:
    Cell() : value_(0), isGiven_(false) {}

    int getValue() const { return value_; }
    void setValue(int v) { value_ = v; }
    bool isEmpty() const { return value_ == 0; }
    bool isGiven() const { return isGiven_; }
    void setGiven(bool g) { isGiven_ = g; }
    std::set<int>& candidates() { return candidates_; }
    const std::set<int>& candidates() const { return candidates_; }

    Cell clone() const {
        Cell c;
        c.value_ = value_;
        c.isGiven_ = isGiven_;
        c.candidates_ = candidates_;
        return c;
    }

private:
    int value_;
    bool isGiven_;
    std::set<int> candidates_;
};

// ============================================================
// Board
// ============================================================
class Board {
public:
    Board(int size) : size_(size), grid_(size, std::vector<Cell>(size)) {
        int b = static_cast<int>(std::sqrt(size));
        while (size % b != 0) --b;
        boxRows_ = b;
        boxCols_ = size / b;
    }

    Board clone() const {
        Board b(size_);
        for (int r = 0; r < size_; ++r)
            for (int c = 0; c < size_; ++c)
                b.grid_[r][c] = grid_[r][c].clone();
        return b;
    }

    int getSize() const { return size_; }
    int getBoxRows() const { return boxRows_; }
    int getBoxCols() const { return boxCols_; }

    Cell& cell(int row, int col) { return grid_[row][col]; }
    const Cell& cell(int row, int col) const { return grid_[row][col]; }

    void setCell(int row, int col, int value) {
        grid_[row][col].setValue(value);
    }

    std::vector<int> getRow(int r) const {
        std::vector<int> vals;
        for (int c = 0; c < size_; ++c) vals.push_back(grid_[r][c].getValue());
        return vals;
    }

    std::vector<int> getCol(int c) const {
        std::vector<int> vals;
        for (int r = 0; r < size_; ++r) vals.push_back(grid_[r][c].getValue());
        return vals;
    }

    std::vector<int> getBox(int row, int col) const {
        std::vector<int> vals;
        int sr = (row / boxRows_) * boxRows_;
        int sc = (col / boxCols_) * boxCols_;
        for (int r = sr; r < sr + boxRows_; ++r)
            for (int c = sc; c < sc + boxCols_; ++c)
                vals.push_back(grid_[r][c].getValue());
        return vals;
    }

    bool isSafe(int row, int col, int num) const {
        for (int c = 0; c < size_; ++c)
            if (grid_[row][c].getValue() == num) return false;
        for (int r = 0; r < size_; ++r)
            if (grid_[r][col].getValue() == num) return false;
        int sr = (row / boxRows_) * boxRows_;
        int sc = (col / boxCols_) * boxCols_;
        for (int r = sr; r < sr + boxRows_; ++r)
            for (int c = sc; c < sc + boxCols_; ++c)
                if (grid_[r][c].getValue() == num) return false;
        return true;
    }

    bool isValid() const {
        for (int r = 0; r < size_; ++r) {
            std::set<int> seen;
            for (int v : getRow(r)) if (v != 0) { if (seen.count(v)) return false; seen.insert(v); }
        }
        for (int c = 0; c < size_; ++c) {
            std::set<int> seen;
            for (int v : getCol(c)) if (v != 0) { if (seen.count(v)) return false; seen.insert(v); }
        }
        for (int r = 0; r < size_; r += boxRows_) {
            for (int c = 0; c < size_; c += boxCols_) {
                std::set<int> seen;
                for (int v : getBox(r, c)) if (v != 0) { if (seen.count(v)) return false; seen.insert(v); }
            }
        }
        return true;
    }

    bool isComplete() const {
        for (int r = 0; r < size_; ++r)
            for (int c = 0; c < size_; ++c)
                if (grid_[r][c].isEmpty()) return false;
        return isValid();
    }

    std::string toString() const {
        std::ostringstream oss;
        for (int r = 0; r < size_; ++r) {
            for (int c = 0; c < size_; ++c) {
                if (grid_[r][c].isEmpty()) oss << ". ";
                else oss << grid_[r][c].getValue() << " ";
                if ((c + 1) % boxCols_ == 0 && c + 1 < size_) oss << "| ";
            }
            oss << "\n";
            if ((r + 1) % boxRows_ == 0 && r + 1 < size_) {
                for (int i = 0; i < size_ * 2 + boxCols_ - 1; ++i) oss << "-";
                oss << "\n";
            }
        }
        return oss.str();
    }

private:
    int size_;
    int boxRows_;
    int boxCols_;
    std::vector<std::vector<Cell>> grid_;
};

// ============================================================
// SolverStrategy (interface)
// ============================================================
class SolverStrategy {
public:
    virtual ~SolverStrategy() = default;
    virtual bool solve(Board& board) = 0;
    virtual std::string getName() const = 0;
};

// ============================================================
// BacktrackingSolver
// ============================================================
class BacktrackingSolver : public SolverStrategy {
public:
    bool solve(Board& board) override {
        return solveImpl(board);
    }

    std::string getName() const override { return "Backtracking"; }

private:
    bool solveImpl(Board& board) {
        int size = board.getSize();
        for (int r = 0; r < size; ++r) {
            for (int c = 0; c < size; ++c) {
                if (board.cell(r, c).isEmpty()) {
                    for (int num = 1; num <= size; ++num) {
                        if (board.isSafe(r, c, num)) {
                            board.setCell(r, c, num);
                            if (solveImpl(board)) return true;
                            board.setCell(r, c, 0);
                        }
                    }
                    return false;
                }
            }
        }
        return true;
    }
};

// ============================================================
// ConstraintPropagationSolver (with backtracking fallback)
// ============================================================
class ConstraintPropagationSolver : public SolverStrategy {
public:
    bool solve(Board& board) override {
        // Build candidate lists
        for (int r = 0; r < board.getSize(); ++r)
            for (int c = 0; c < board.getSize(); ++c)
                if (board.cell(r, c).isEmpty())
                    updateCandidates(board, r, c);

        return propagate(board);
    }

    std::string getName() const override { return "Constraint Propagation"; }

private:
    void updateCandidates(Board& board, int row, int col) {
        int size = board.getSize();
        board.cell(row, col).candidates().clear();
        if (!board.cell(row, col).isEmpty()) return;
        for (int num = 1; num <= size; ++num)
            if (board.isSafe(row, col, num))
                board.cell(row, col).candidates().insert(num);
    }

    bool propagate(Board& board) {
        bool changed;
        do {
            changed = false;
            // Naked single: only one candidate
            for (int r = 0; r < board.getSize(); ++r) {
                for (int c = 0; c < board.getSize(); ++c) {
                    if (board.cell(r, c).isEmpty() && board.cell(r, c).candidates().size() == 1) {
                        int val = *board.cell(r, c).candidates().begin();
                        board.setCell(r, c, val);
                        changed = true;
                        // Update peers
                        for (int rr = 0; rr < board.getSize(); ++rr) updateCandidates(board, rr, c);
                        for (int cc = 0; cc < board.getSize(); ++cc) updateCandidates(board, r, cc);
                        int sr = (r / board.getBoxRows()) * board.getBoxRows();
                        int sc = (c / board.getBoxCols()) * board.getBoxCols();
                        for (int rr = sr; rr < sr + board.getBoxRows(); ++rr)
                            for (int cc = sc; cc < sc + board.getBoxCols(); ++cc)
                                updateCandidates(board, rr, cc);
                    }
                }
            }
        } while (changed);

        // Check if solved
        if (board.isComplete()) return true;

        // Fallback to backtracking on remaining
        return backtrackingFallback(board);
    }

    bool backtrackingFallback(Board& board) {
        int size = board.getSize();
        // Find cell with fewest candidates
        int minR = -1, minC = -1;
        size_t minCount = size + 1;
        for (int r = 0; r < size; ++r) {
            for (int c = 0; c < size; ++c) {
                if (board.cell(r, c).isEmpty()) {
                    updateCandidates(board, r, c);
                    size_t cnt = board.cell(r, c).candidates().size();
                    if (cnt < minCount) {
                        minCount = cnt;
                        minR = r;
                        minC = c;
                    }
                }
            }
        }
        if (minR == -1) return board.isComplete();

        std::vector<int> cands(board.cell(minR, minC).candidates().begin(),
                               board.cell(minR, minC).candidates().end());
        for (int num : cands) {
            if (board.isSafe(minR, minC, num)) {
                board.setCell(minR, minC, num);
                if (propagate(board)) return true;
                board.setCell(minR, minC, 0);
            }
        }
        return false;
    }
};

// ============================================================
// Difficulty
// ============================================================
enum class Difficulty { Easy, Medium, Hard, Expert };

int cellsToRemove(Difficulty d, int size) {
    int total = size * size;
    switch (d) {
        case Difficulty::Easy:   return static_cast<int>(total * 0.30);
        case Difficulty::Medium: return static_cast<int>(total * 0.45);
        case Difficulty::Hard:   return static_cast<int>(total * 0.55);
        case Difficulty::Expert: return static_cast<int>(total * 0.65);
    }
    return 0;
}

// ============================================================
// PuzzleGenerator
// ============================================================
class PuzzleGenerator {
public:
    PuzzleGenerator(std::shared_ptr<SolverStrategy> solver)
        : solver_(std::move(solver)), rng_(std::random_device{}()) {}

    Board generate(int size, Difficulty difficulty) {
        Board board(size);
        fillDiagonalBoxes(board);

        solver_->solve(board);
        Board solved = board.clone();

        int toRemove = cellsToRemove(difficulty, size);
        std::vector<std::pair<int,int>> cells;
        for (int r = 0; r < size; ++r)
            for (int c = 0; c < size; ++c)
                cells.emplace_back(r, c);

        std::shuffle(cells.begin(), cells.end(), rng_);

        int removed = 0;
        for (auto [r, c] : cells) {
            if (removed >= toRemove) break;
            int saved = board.cell(r, c).getValue();
            board.setCell(r, c, 0);
            board.cell(r, c).setGiven(false);

            // Verify unique solution
            Board test = board.clone();
            if (hasUniqueSolution(test)) {
                ++removed;
            } else {
                board.setCell(r, c, saved);
                board.cell(r, c).setGiven(true);
            }
        }

        return board;
    }

private:
    std::shared_ptr<SolverStrategy> solver_;
    std::mt19937 rng_;

    void fillDiagonalBoxes(Board& board) {
        int size = board.getSize();
        for (int box = 0; box < size; box += board.getBoxRows()) {
            std::vector<int> nums(size);
            std::iota(nums.begin(), nums.end(), 1);
            std::shuffle(nums.begin(), nums.end(), rng_);
            int idx = 0;
            for (int r = box; r < box + board.getBoxRows(); ++r)
                for (int c = box; c < box + board.getBoxCols(); ++c)
                    board.setCell(r, c, nums[idx++]);
        }
    }

    bool hasUniqueSolution(Board& board) {
        int solutions = 0;
        countSolutions(board, solutions);
        return solutions == 1;
    }

    void countSolutions(Board& board, int& count) {
        if (count > 1) return;
        int size = board.getSize();
        for (int r = 0; r < size; ++r) {
            for (int c = 0; c < size; ++c) {
                if (board.cell(r, c).isEmpty()) {
                    for (int num = 1; num <= size; ++num) {
                        if (board.isSafe(r, c, num)) {
                            board.setCell(r, c, num);
                            countSolutions(board, count);
                            board.setCell(r, c, 0);
                        }
                    }
                    return;
                }
            }
        }
        ++count;
    }
};

// ============================================================
// Move (Command)
// ============================================================
class Move {
public:
    Move(int row, int col, int oldVal, int newVal)
        : row_(row), col_(col), oldValue_(oldVal), newValue_(newVal) {}
    int getRow() const { return row_; }
    int getCol() const { return col_; }
    int getOldValue() const { return oldValue_; }
    int getNewValue() const { return newValue_; }

private:
    int row_, col_, oldValue_, newValue_;
};

// ============================================================
// Observer (interface)
// ============================================================
class Observer {
public:
    virtual ~Observer() = default;
    virtual void update() = 0;
};

// ============================================================
// Timer
// ============================================================
class Timer {
public:
    void start() {
        if (!running_) {
            running_ = true;
            startTime_ = std::chrono::steady_clock::now();
        }
    }

    void stop() {
        if (running_) {
            elapsed_ += std::chrono::duration_cast<std::chrono::seconds>(
                std::chrono::steady_clock::now() - startTime_).count();
            running_ = false;
        }
    }

    void reset() {
        running_ = false;
        elapsed_ = 0;
        notify();
    }

    int getElapsed() const {
        if (running_) {
            return elapsed_ + std::chrono::duration_cast<std::chrono::seconds>(
                std::chrono::steady_clock::now() - startTime_).count();
        }
        return elapsed_;
    }

    void addObserver(std::shared_ptr<Observer> obs) { observers_.push_back(std::move(obs)); }

private:
    bool running_ = false;
    int elapsed_ = 0;
    std::chrono::steady_clock::time_point startTime_;
    std::vector<std::shared_ptr<Observer>> observers_;

    void notify() { for (auto& o : observers_) o->update(); }
};

// ============================================================
// Scorer
// ============================================================
class Scorer {
public:
    int calculate(Difficulty d, int timeSeconds, int hintsUsed) const {
        double base = 0;
        switch (d) {
            case Difficulty::Easy:   base = 1000; break;
            case Difficulty::Medium: base = 2500; break;
            case Difficulty::Hard:   base = 5000; break;
            case Difficulty::Expert: base = 10000; break;
        }
        double timePenalty = std::max(0.0, timeSeconds * 2.0);
        double hintPenalty = hintsUsed * 500.0;
        return std::max(0, static_cast<int>(base - timePenalty - hintPenalty));
    }
};

// ============================================================
// BoardSnapshot (Memento)
// ============================================================
class BoardSnapshot {
public:
    BoardSnapshot(const Board& board) : size_(board.getSize()) {
        for (int r = 0; r < size_; ++r)
            for (int c = 0; c < size_; ++c)
                grid_[r][c] = board.cell(r, c).getValue();
    }

    void restore(Board& board) const {
        for (int r = 0; r < size_; ++r)
            for (int c = 0; c < size_; ++c)
                board.setCell(r, c, grid_.at(r).at(c));
    }

private:
    int size_;
    std::array<std::array<int, 16>, 16> grid_{};
};

// ============================================================
// GameSession
// ============================================================
class GameSession {
public:
    GameSession(std::shared_ptr<SolverStrategy> solver, int size, Difficulty diff)
        : solver_(std::move(solver)) {
        PuzzleGenerator gen(solver_);
        board_ = gen.generate(size, diff);
        solution_ = board_.clone();
        solver_->solve(solution_);
        difficulty_ = diff;
        timer_ = std::make_unique<Timer>();
        scorer_ = std::make_unique<Scorer>();
        hintsUsed_ = 0;
    }

    Board& getBoard() { return board_; }
    const Board& getBoard() const { return board_; }
    Timer& getTimer() { return *timer_; }

    bool setCell(int row, int col, int value) {
        if (board_.cell(row, col).isGiven()) return false;
        int old = board_.cell(row, col).getValue();
        undoStack_.push(Move(row, col, old, value));
        while (!redoStack_.empty()) redoStack_.pop();
        board_.setCell(row, col, value);
        return true;
    }

    std::optional<int> getHint() {
        for (int r = 0; r < board_.getSize(); ++r) {
            for (int c = 0; c < board_.getSize(); ++c) {
                if (board_.cell(r, c).isEmpty()) {
                    board_.setCell(r, c, solution_.cell(r, c).getValue());
                    board_.cell(r, c).setGiven(true);
                    ++hintsUsed_;
                    return solution_.cell(r, c).getValue();
                }
            }
        }
        return std::nullopt;
    }

    void undo() {
        if (undoStack_.empty()) return;
        Move m = undoStack_.top(); undoStack_.pop();
        board_.setCell(m.getRow(), m.getCol(), m.getOldValue());
        redoStack_.push(m);
    }

    void redo() {
        if (redoStack_.empty()) return;
        Move m = redoStack_.top(); redoStack_.pop();
        board_.setCell(m.getRow(), m.getCol(), m.getNewValue());
        undoStack_.push(m);
    }

    BoardSnapshot saveSnapshot() const {
        return BoardSnapshot(board_);
    }

    void restoreSnapshot(const BoardSnapshot& snap) {
        snap.restore(board_);
    }

    int getScore() const {
        return scorer_->calculate(difficulty_, timer_->getElapsed(), hintsUsed_);
    }

    bool isSolved() const { return board_.isComplete(); }

private:
    Board board_;
    Board solution_;
    Difficulty difficulty_;
    std::shared_ptr<SolverStrategy> solver_;
    std::unique_ptr<Timer> timer_;
    std::unique_ptr<Scorer> scorer_;
    std::stack<Move> undoStack_;
    std::stack<Move> redoStack_;
    int hintsUsed_;
};

// ============================================================
// Demo
// ============================================================
int main() {
    auto solver = std::make_shared<BacktrackingSolver>();

    // Generate and solve a 9x9 puzzle
    GameSession game(solver, 9, Difficulty::Medium);
    std::cout << "=== Generated Puzzle (Medium) ===\n";
    std::cout << game.getBoard().toString() << "\n";

    // Player makes a move
    game.setCell(0, 3, 5);
    std::cout << "After player move at (0,3)=5:\n";
    std::cout << game.getBoard().toString() << "\n";

    // Undo
    game.undo();
    std::cout << "After undo:\n";
    std::cout << game.getBoard().toString() << "\n";

    // Hint
    auto hint = game.getHint();
    if (hint) {
        std::cout << "Hint given: " << *hint << "\n";
        std::cout << game.getBoard().toString() << "\n";
    }

    // Snapshot
    auto snap = game.saveSnapshot();
    game.setCell(0, 4, 3);
    game.restoreSnapshot(snap);
    std::cout << "After save/restore snapshot:\n";
    std::cout << game.getBoard().toString() << "\n";

    // Solve the board via solver directly to show completion
    Board copy = game.getBoard().clone();
    solver->solve(copy);
    std::cout << "=== Solved Board ===\n";
    std::cout << copy.toString() << "\n";
    std::cout << "Validation: " << (copy.isValid() ? "valid" : "invalid") << "\n";
    std::cout << "Complete: " << (copy.isComplete() ? "yes" : "no") << "\n";

    // Test different board sizes
    for (int size : {4, 6, 9}) {
        PuzzleGenerator gen(solver);
        Board b = gen.generate(size, Difficulty::Easy);
        std::cout << "=== " << size << "x" << size << " Puzzle ===\n";
        std::cout << b.toString() << "\n";
        std::cout << "Valid: " << (b.isValid() ? "yes" : "no") << "\n";
    }

    return 0;
}
```

### JavaScript

```js
// ============================================================
// Cell
// ============================================================
class Cell {
    constructor() {
        this.value = 0;
        this.isGiven = false;
        this.candidates = new Set();
    }

    isEmpty() { return this.value === 0; }
    isFilled() { return this.value !== 0; }
    clone() {
        const c = new Cell();
        c.value = this.value;
        c.isGiven = this.isGiven;
        this.candidates.forEach(v => c.candidates.add(v));
        return c;
    }
}

// ============================================================
// Board
// ============================================================
class Board {
    constructor(size) {
        this.size = size;
        // Compute sub-grid dimensions
        this.boxRows = Math.floor(Math.sqrt(size));
        while (size % this.boxRows !== 0) this.boxRows--;
        this.boxCols = size / this.boxRows;
        this.grid = Array.from({ length: size }, () =>
            Array.from({ length: size }, () => new Cell())
        );
    }

    clone() {
        const b = new Board(this.size);
        for (let r = 0; r < this.size; r++)
            for (let c = 0; c < this.size; c++)
                b.grid[r][c] = this.grid[r][c].clone();
        return b;
    }

    getRow(r) {
        return this.grid[r].map(cell => cell.value);
    }

    getCol(c) {
        return this.grid.map(row => row[c].value);
    }

    getBox(row, col) {
        const vals = [];
        const sr = Math.floor(row / this.boxRows) * this.boxRows;
        const sc = Math.floor(col / this.boxCols) * this.boxCols;
        for (let r = sr; r < sr + this.boxRows; r++)
            for (let c = sc; c < sc + this.boxCols; c++)
                vals.push(this.grid[r][c].value);
        return vals;
    }

    isSafe(row, col, num) {
        for (let c = 0; c < this.size; c++)
            if (this.grid[row][c].value === num) return false;
        for (let r = 0; r < this.size; r++)
            if (this.grid[r][col].value === num) return false;
        const sr = Math.floor(row / this.boxRows) * this.boxRows;
        const sc = Math.floor(col / this.boxCols) * this.boxCols;
        for (let r = sr; r < sr + this.boxRows; r++)
            for (let c = sc; c < sc + this.boxCols; c++)
                if (this.grid[r][c].value === num) return false;
        return true;
    }

    isValid() {
        const hasDupes = arr => {
            const seen = new Set();
            for (const v of arr) {
                if (v !== 0) { if (seen.has(v)) return true; seen.add(v); }
            }
            return false;
        };
        for (let i = 0; i < this.size; i++) {
            if (hasDupes(this.getRow(i))) return false;
            if (hasDupes(this.getCol(i))) return false;
        }
        for (let r = 0; r < this.size; r += this.boxRows)
            for (let c = 0; c < this.size; c += this.boxCols)
                if (hasDupes(this.getBox(r, c))) return false;
        return true;
    }

    isComplete() {
        for (let r = 0; r < this.size; r++)
            for (let c = 0; c < this.size; c++)
                if (this.grid[r][c].isEmpty()) return false;
        return true;
    }

    toString() {
        let s = '';
        for (let r = 0; r < this.size; r++) {
            for (let c = 0; c < this.size; c++) {
                s += this.grid[r][c].isEmpty() ? '. ' : this.grid[r][c].value + ' ';
                if ((c + 1) % this.boxCols === 0 && c + 1 < this.size) s += '| ';
            }
            s += '\n';
            if ((r + 1) % this.boxRows === 0 && r + 1 < this.size) {
                s += '-'.repeat(this.size * 2 + this.boxCols - 1) + '\n';
            }
        }
        return s;
    }
}

// ============================================================
// BacktrackingSolver
// ============================================================
class BacktrackingSolver {
    getName() { return 'Backtracking'; }

    solve(board) {
        return this._solve(board);
    }

    _solve(board) {
        for (let r = 0; r < board.size; r++) {
            for (let c = 0; c < board.size; c++) {
                if (board.grid[r][c].isEmpty()) {
                    for (let num = 1; num <= board.size; num++) {
                        if (board.isSafe(r, c, num)) {
                            board.grid[r][c].value = num;
                            if (this._solve(board)) return true;
                            board.grid[r][c].value = 0;
                        }
                    }
                    return false;
                }
            }
        }
        return true;
    }
}

// ============================================================
// ConstraintPropagationSolver
// ============================================================
class ConstraintPropagationSolver {
    getName() { return 'Constraint Propagation'; }

    solve(board) {
        for (let r = 0; r < board.size; r++)
            for (let c = 0; c < board.size; c++)
                if (board.grid[r][c].isEmpty())
                    this._updateCandidates(board, r, c);
        return this._propagate(board);
    }

    _updateCandidates(board, row, col) {
        const cell = board.grid[row][col];
        cell.candidates.clear();
        if (!cell.isEmpty()) return;
        for (let num = 1; num <= board.size; num++)
            if (board.isSafe(row, col, num))
                cell.candidates.add(num);
    }

    _propagate(board) {
        let changed;
        do {
            changed = false;
            for (let r = 0; r < board.size; r++) {
                for (let c = 0; c < board.size; c++) {
                    const cell = board.grid[r][c];
                    if (cell.isEmpty() && cell.candidates.size === 1) {
                        const val = [...cell.candidates][0];
                        cell.value = val;
                        changed = true;
                        for (let rr = 0; rr < board.size; rr++) this._updateCandidates(board, rr, c);
                        for (let cc = 0; cc < board.size; cc++) this._updateCandidates(board, r, cc);
                        const sr = Math.floor(r / board.boxRows) * board.boxRows;
                        const sc = Math.floor(c / board.boxCols) * board.boxCols;
                        for (let rr = sr; rr < sr + board.boxRows; rr++)
                            for (let cc = sc; cc < sc + board.boxCols; cc++)
                                this._updateCandidates(board, rr, cc);
                    }
                }
            }
        } while (changed);

        if (board.isComplete()) return true;
        return this._backtrackingFallback(board);
    }

    _backtrackingFallback(board) {
        let minR = -1, minC = -1;
        let minCount = board.size + 1;
        for (let r = 0; r < board.size; r++) {
            for (let c = 0; c < board.size; c++) {
                if (board.grid[r][c].isEmpty()) {
                    this._updateCandidates(board, r, c);
                    if (board.grid[r][c].candidates.size < minCount) {
                        minCount = board.grid[r][c].candidates.size;
                        minR = r;
                        minC = c;
                    }
                }
            }
        }
        if (minR === -1) return board.isComplete();

        const cands = [...board.grid[minR][minC].candidates];
        for (const num of cands) {
            if (board.isSafe(minR, minC, num)) {
                board.grid[minR][minC].value = num;
                if (this._propagate(board)) return true;
                board.grid[minR][minC].value = 0;
            }
        }
        return false;
    }
}

// ============================================================
// Difficulty
// ============================================================
const Difficulty = Object.freeze({
    EASY:   { name: 'Easy',   removalFactor: 0.30 },
    MEDIUM: { name: 'Medium', removalFactor: 0.45 },
    HARD:   { name: 'Hard',   removalFactor: 0.55 },
    EXPERT: { name: 'Expert', removalFactor: 0.65 },
});

function cellsToRemove(difficulty, size) {
    return Math.floor(size * size * difficulty.removalFactor);
}

// ============================================================
// PuzzleGenerator
// ============================================================
class PuzzleGenerator {
    constructor(solver) {
        this.solver = solver;
    }

    generate(size, difficulty) {
        const board = new Board(size);
        this._fillDiagonalBoxes(board);

        this.solver.solve(board);
        const solved = board.clone();

        const toRemove = cellsToRemove(difficulty, size);
        const cells = [];
        for (let r = 0; r < size; r++)
            for (let c = 0; c < size; c++)
                cells.push([r, c]);
        this._shuffle(cells);

        let removed = 0;
        for (const [r, c] of cells) {
            if (removed >= toRemove) break;
            const saved = board.grid[r][c].value;
            board.grid[r][c].value = 0;
            board.grid[r][c].isGiven = false;

            const test = board.clone();
            if (this._hasUniqueSolution(test)) {
                removed++;
            } else {
                board.grid[r][c].value = saved;
                board.grid[r][c].isGiven = true;
            }
        }

        return board;
    }

    _fillDiagonalBoxes(board) {
        for (let box = 0; box < board.size; box += board.boxRows) {
            const nums = Array.from({ length: board.size }, (_, i) => i + 1);
            this._shuffle(nums);
            let idx = 0;
            for (let r = box; r < box + board.boxRows; r++)
                for (let c = box; c < box + board.boxCols; c++)
                    board.grid[r][c].value = nums[idx++];
        }
    }

    _hasUniqueSolution(board) {
        let count = 0;
        this._countSolutions(board, count);
        return count === 1;
    }

    _countSolutions(board, count) {
        if (count > 1) return;
        for (let r = 0; r < board.size; r++) {
            for (let c = 0; c < board.size; c++) {
                if (board.grid[r][c].isEmpty()) {
                    for (let num = 1; num <= board.size; num++) {
                        if (board.isSafe(r, c, num)) {
                            board.grid[r][c].value = num;
                            this._countSolutions(board, count);
                            board.grid[r][c].value = 0;
                        }
                    }
                    return;
                }
            }
        }
        count++;
    }

    _shuffle(arr) {
        for (let i = arr.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
    }
}

// ============================================================
// GameSession
// ============================================================
class GameSession {
    constructor(solver, size, difficulty) {
        this.solver = solver;
        this.difficulty = difficulty;
        this.hintsUsed = 0;
        this.undoStack = [];
        this.redoStack = [];
        this.timer = { elapsed: 0, running: false, startTime: null };

        const gen = new PuzzleGenerator(solver);
        this.board = gen.generate(size, difficulty);
        this.solution = this.board.clone();
        this.solver.solve(this.solution);
    }

    setCell(row, col, value) {
        if (this.board.grid[row][col].isGiven) return false;
        const old = this.board.grid[row][col].value;
        this.undoStack.push({ row, col, oldValue: old, newValue: value });
        this.redoStack = [];
        this.board.grid[row][col].value = value;
        return true;
    }

    getHint() {
        for (let r = 0; r < this.board.size; r++) {
            for (let c = 0; c < this.board.size; c++) {
                if (this.board.grid[r][c].isEmpty()) {
                    const val = this.solution.grid[r][c].value;
                    this.board.grid[r][c].value = val;
                    this.board.grid[r][c].isGiven = true;
                    this.hintsUsed++;
                    return val;
                }
            }
        }
        return null;
    }

    undo() {
        if (this.undoStack.length === 0) return;
        const m = this.undoStack.pop();
        this.board.grid[m.row][m.col].value = m.oldValue;
        this.redoStack.push(m);
    }

    redo() {
        if (this.redoStack.length === 0) return;
        const m = this.redoStack.pop();
        this.board.grid[m.row][m.col].value = m.newValue;
        this.undoStack.push(m);
    }

    saveSnapshot() {
        return JSON.parse(JSON.stringify(this.board.grid.map(row =>
            row.map(cell => ({ value: cell.value, isGiven: cell.isGiven }))
        )));
    }

    restoreSnapshot(snap) {
        for (let r = 0; r < this.board.size; r++)
            for (let c = 0; c < this.board.size; c++) {
                this.board.grid[r][c].value = snap[r][c].value;
                this.board.grid[r][c].isGiven = snap[r][c].isGiven;
            }
    }

    getScore() {
        const base = { EASY: 1000, MEDIUM: 2500, HARD: 5000, EXPERT: 10000 };
        const b = base[this.difficulty.name];
        const timePenalty = Math.max(0, this.timer.elapsed * 2);
        const hintPenalty = this.hintsUsed * 500;
        return Math.max(0, b - timePenalty - hintPenalty);
    }

    isSolved() { return this.board.isComplete(); }
}

// ============================================================
// Demo
// ============================================================
function main() {
    const solver = new BacktrackingSolver();

    // Generate and display a 9x9 puzzle
    const game = new GameSession(solver, 9, Difficulty.MEDIUM);
    console.log('=== Generated Puzzle (Medium) ===');
    console.log(game.board.toString());

    // Player makes a move
    game.setCell(0, 3, 5);
    console.log('After player move at (0,3)=5:');
    console.log(game.board.toString());

    // Undo
    game.undo();
    console.log('After undo:');
    console.log(game.board.toString());

    // Hint
    const hint = game.getHint();
    if (hint !== null) {
        console.log(`Hint given: ${hint}`);
        console.log(game.board.toString());
    }

    // Snapshot
    const snap = game.saveSnapshot();
    game.setCell(0, 4, 3);
    game.restoreSnapshot(snap);
    console.log('After save/restore snapshot:');
    console.log(game.board.toString());

    // Solve
    const copy = game.board.clone();
    solver.solve(copy);
    console.log('=== Solved Board ===');
    console.log(copy.toString());
    console.log(`Validation: ${copy.isValid() ? 'valid' : 'invalid'}`);
    console.log(`Complete: ${copy.isComplete() ? 'yes' : 'no'}`);

    // Test different board sizes
    for (const size of [4, 6, 9]) {
        const gen = new PuzzleGenerator(solver);
        const b = gen.generate(size, Difficulty.EASY);
        console.log(`=== ${size}x${size} Puzzle ===`);
        console.log(b.toString());
        console.log(`Valid: ${b.isValid() ? 'yes' : 'no'}`);
    }
}

main();
```

### TypeScript

```ts
// ============================================================
// Cell
// ============================================================
class Cell {
    value: number = 0;
    isGiven: boolean = false;
    candidates: Set<number> = new Set();

    isEmpty(): boolean { return this.value === 0; }
    isFilled(): boolean { return this.value !== 0; }

    clone(): Cell {
        const c = new Cell();
        c.value = this.value;
        c.isGiven = this.isGiven;
        this.candidates.forEach(v => c.candidates.add(v));
        return c;
    }
}

// ============================================================
// Board
// ============================================================
class Board {
    readonly size: number;
    readonly boxRows: number;
    readonly boxCols: number;
    grid: Cell[][];

    constructor(size: number) {
        this.size = size;
        this.boxRows = Math.floor(Math.sqrt(size));
        while (size % this.boxRows !== 0) this.boxRows--;
        this.boxCols = size / this.boxRows;
        this.grid = Array.from({ length: size }, () =>
            Array.from({ length: size }, () => new Cell())
        );
    }

    clone(): Board {
        const b = new Board(this.size);
        for (let r = 0; r < this.size; r++)
            for (let c = 0; c < this.size; c++)
                b.grid[r][c] = this.grid[r][c].clone();
        return b;
    }

    getRow(r: number): number[] {
        return this.grid[r].map(cell => cell.value);
    }

    getCol(c: number): number[] {
        return this.grid.map(row => row[c].value);
    }

    getBox(row: number, col: number): number[] {
        const vals: number[] = [];
        const sr = Math.floor(row / this.boxRows) * this.boxRows;
        const sc = Math.floor(col / this.boxCols) * this.boxCols;
        for (let r = sr; r < sr + this.boxRows; r++)
            for (let c = sc; c < sc + this.boxCols; c++)
                vals.push(this.grid[r][c].value);
        return vals;
    }

    isSafe(row: number, col: number, num: number): boolean {
        for (let c = 0; c < this.size; c++)
            if (this.grid[row][c].value === num) return false;
        for (let r = 0; r < this.size; r++)
            if (this.grid[r][col].value === num) return false;
        const sr = Math.floor(row / this.boxRows) * this.boxRows;
        const sc = Math.floor(col / this.boxCols) * this.boxCols;
        for (let r = sr; r < sr + this.boxRows; r++)
            for (let c = sc; c < sc + this.boxCols; c++)
                if (this.grid[r][c].value === num) return false;
        return true;
    }

    isValid(): boolean {
        const hasDupes = (arr: number[]): boolean => {
            const seen = new Set<number>();
            for (const v of arr) {
                if (v !== 0) { if (seen.has(v)) return true; seen.add(v); }
            }
            return false;
        };
        for (let i = 0; i < this.size; i++) {
            if (hasDupes(this.getRow(i))) return false;
            if (hasDupes(this.getCol(i))) return false;
        }
        for (let r = 0; r < this.size; r += this.boxRows)
            for (let c = 0; c < this.size; c += this.boxCols)
                if (hasDupes(this.getBox(r, c))) return false;
        return true;
    }

    isComplete(): boolean {
        for (let r = 0; r < this.size; r++)
            for (let c = 0; c < this.size; c++)
                if (this.grid[r][c].isEmpty()) return false;
        return true;
    }

    toString(): string {
        let s = '';
        for (let r = 0; r < this.size; r++) {
            for (let c = 0; c < this.size; c++) {
                s += this.grid[r][c].isEmpty() ? '. ' : `${this.grid[r][c].value} `;
                if ((c + 1) % this.boxCols === 0 && c + 1 < this.size) s += '| ';
            }
            s += '\n';
            if ((r + 1) % this.boxRows === 0 && r + 1 < this.size) {
                s += '-'.repeat(this.size * 2 + this.boxCols - 1) + '\n';
            }
        }
        return s;
    }
}

// ============================================================
// SolverStrategy (interface)
// ============================================================
interface SolverStrategy {
    getName(): string;
    solve(board: Board): boolean;
}

// ============================================================
// BacktrackingSolver
// ============================================================
class BacktrackingSolver implements SolverStrategy {
    getName(): string { return 'Backtracking'; }

    solve(board: Board): boolean {
        return this.solveImpl(board);
    }

    private solveImpl(board: Board): boolean {
        for (let r = 0; r < board.size; r++) {
            for (let c = 0; c < board.size; c++) {
                if (board.grid[r][c].isEmpty()) {
                    for (let num = 1; num <= board.size; num++) {
                        if (board.isSafe(r, c, num)) {
                            board.grid[r][c].value = num;
                            if (this.solveImpl(board)) return true;
                            board.grid[r][c].value = 0;
                        }
                    }
                    return false;
                }
            }
        }
        return true;
    }
}

// ============================================================
// ConstraintPropagationSolver
// ============================================================
class ConstraintPropagationSolver implements SolverStrategy {
    getName(): string { return 'Constraint Propagation'; }

    solve(board: Board): boolean {
        for (let r = 0; r < board.size; r++)
            for (let c = 0; c < board.size; c++)
                if (board.grid[r][c].isEmpty())
                    this.updateCandidates(board, r, c);
        return this.propagate(board);
    }

    private updateCandidates(board: Board, row: number, col: number): void {
        const cell = board.grid[row][col];
        cell.candidates.clear();
        if (!cell.isEmpty()) return;
        for (let num = 1; num <= board.size; num++)
            if (board.isSafe(row, col, num))
                cell.candidates.add(num);
    }

    private propagate(board: Board): boolean {
        let changed: boolean;
        do {
            changed = false;
            for (let r = 0; r < board.size; r++) {
                for (let c = 0; c < board.size; c++) {
                    const cell = board.grid[r][c];
                    if (cell.isEmpty() && cell.candidates.size === 1) {
                        const val = [...cell.candidates][0];
                        cell.value = val;
                        changed = true;
                        for (let rr = 0; rr < board.size; rr++) this.updateCandidates(board, rr, c);
                        for (let cc = 0; cc < board.size; cc++) this.updateCandidates(board, r, cc);
                        const sr = Math.floor(r / board.boxRows) * board.boxRows;
                        const sc = Math.floor(c / board.boxCols) * board.boxCols;
                        for (let rr = sr; rr < sr + board.boxRows; rr++)
                            for (let cc = sc; cc < sc + board.boxCols; cc++)
                                this.updateCandidates(board, rr, cc);
                    }
                }
            }
        } while (changed);

        if (board.isComplete()) return true;
        return this.backtrackingFallback(board);
    }

    private backtrackingFallback(board: Board): boolean {
        let minR = -1, minC = -1;
        let minCount = board.size + 1;
        for (let r = 0; r < board.size; r++) {
            for (let c = 0; c < board.size; c++) {
                if (board.grid[r][c].isEmpty()) {
                    this.updateCandidates(board, r, c);
                    if (board.grid[r][c].candidates.size < minCount) {
                        minCount = board.grid[r][c].candidates.size;
                        minR = r;
                        minC = c;
                    }
                }
            }
        }
        if (minR === -1) return board.isComplete();

        const cands = [...board.grid[minR][minC].candidates];
        for (const num of cands) {
            if (board.isSafe(minR, minC, num)) {
                board.grid[minR][minC].value = num;
                if (this.propagate(board)) return true;
                board.grid[minR][minC].value = 0;
            }
        }
        return false;
    }
}

// ============================================================
// Difficulty
// ============================================================
enum Difficulty {
    EASY = 'EASY',
    MEDIUM = 'MEDIUM',
    HARD = 'HARD',
    EXPERT = 'EXPERT',
}

const DIFFICULTY_REMOVAL: Record<Difficulty, number> = {
    [Difficulty.EASY]: 0.30,
    [Difficulty.MEDIUM]: 0.45,
    [Difficulty.HARD]: 0.55,
    [Difficulty.EXPERT]: 0.65,
};

function cellsToRemove(difficulty: Difficulty, size: number): number {
    return Math.floor(size * size * DIFFICULTY_REMOVAL[difficulty]);
}

// ============================================================
// PuzzleGenerator
// ============================================================
class PuzzleGenerator {
    constructor(private solver: SolverStrategy) {}

    generate(size: number, difficulty: Difficulty): Board {
        const board = new Board(size);
        this.fillDiagonalBoxes(board);

        this.solver.solve(board);
        const solved = board.clone();

        const toRemove = cellsToRemove(difficulty, size);
        const cells: [number, number][] = [];
        for (let r = 0; r < size; r++)
            for (let c = 0; c < size; c++)
                cells.push([r, c]);
        this.shuffle(cells);

        let removed = 0;
        for (const [r, c] of cells) {
            if (removed >= toRemove) break;
            const saved = board.grid[r][c].value;
            board.grid[r][c].value = 0;
            board.grid[r][c].isGiven = false;

            const test = board.clone();
            if (this.hasUniqueSolution(test)) {
                removed++;
            } else {
                board.grid[r][c].value = saved;
                board.grid[r][c].isGiven = true;
            }
        }

        return board;
    }

    private fillDiagonalBoxes(board: Board): void {
        for (let box = 0; box < board.size; box += board.boxRows) {
            const nums = Array.from({ length: board.size }, (_, i) => i + 1);
            this.shuffle(nums);
            let idx = 0;
            for (let r = box; r < box + board.boxRows; r++)
                for (let c = box; c < box + board.boxCols; c++)
                    board.grid[r][c].value = nums[idx++];
        }
    }

    private hasUniqueSolution(board: Board): boolean {
        let count = 0;
        this.countSolutions(board, count);
        return count === 1;
    }

    private countSolutions(board: Board, count: { value: number }): void {
        if (count.value > 1) return;
        for (let r = 0; r < board.size; r++) {
            for (let c = 0; c < board.size; c++) {
                if (board.grid[r][c].isEmpty()) {
                    for (let num = 1; num <= board.size; num++) {
                        if (board.isSafe(r, c, num)) {
                            board.grid[r][c].value = num;
                            this.countSolutions(board, count);
                            board.grid[r][c].value = 0;
                        }
                    }
                    return;
                }
            }
        }
        count.value++;
    }

    private shuffle<T>(arr: T[]): void {
        for (let i = arr.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
    }
}

// ============================================================
// Move (Command)
// ============================================================
interface Move {
    readonly row: number;
    readonly col: number;
    readonly oldValue: number;
    readonly newValue: number;
}

// ============================================================
// Observer (interface)
// ============================================================
interface Observer {
    update(): void;
}

// ============================================================
// Timer
// ============================================================
class Timer {
    private elapsed: number = 0;
    private running: boolean = false;
    private startTime: number = 0;
    private observers: Observer[] = [];

    start(): void {
        if (!this.running) {
            this.running = true;
            this.startTime = Date.now();
        }
    }

    stop(): void {
        if (this.running) {
            this.elapsed += Math.floor((Date.now() - this.startTime) / 1000);
            this.running = false;
        }
    }

    reset(): void {
        this.running = false;
        this.elapsed = 0;
        this.notify();
    }

    getElapsed(): number {
        if (this.running) {
            return this.elapsed + Math.floor((Date.now() - this.startTime) / 1000);
        }
        return this.elapsed;
    }

    addObserver(obs: Observer): void {
        this.observers.push(obs);
    }

    private notify(): void {
        for (const o of this.observers) o.update();
    }
}

// ============================================================
// Scorer
// ============================================================
class Scorer {
    calculate(difficulty: Difficulty, timeSeconds: number, hintsUsed: number): number {
        const base: Record<Difficulty, number> = {
            [Difficulty.EASY]: 1000,
            [Difficulty.MEDIUM]: 2500,
            [Difficulty.HARD]: 5000,
            [Difficulty.EXPERT]: 10000,
        };
        const timePenalty = Math.max(0, timeSeconds * 2);
        const hintPenalty = hintsUsed * 500;
        return Math.max(0, base[difficulty] - timePenalty - hintPenalty);
    }
}

// ============================================================
// BoardSnapshot (Memento)
// ============================================================
interface CellSnapshot {
    value: number;
    isGiven: boolean;
}

type BoardSnapshot = CellSnapshot[][];

// ============================================================
// GameSession
// ============================================================
class GameSession {
    readonly board: Board;
    private solution: Board;
    private difficulty: Difficulty;
    private hintsUsed: number = 0;
    private undoStack: Move[] = [];
    private redoStack: Move[] = [];
    readonly timer: Timer = new Timer();
    private scorer: Scorer = new Scorer();

    constructor(
        private solver: SolverStrategy,
        size: number,
        difficulty: Difficulty
    ) {
        this.difficulty = difficulty;
        const gen = new PuzzleGenerator(solver);
        this.board = gen.generate(size, difficulty);
        this.solution = this.board.clone();
        this.solver.solve(this.solution);
    }

    setCell(row: number, col: number, value: number): boolean {
        if (this.board.grid[row][col].isGiven) return false;
        const old = this.board.grid[row][col].value;
        this.undoStack.push({ row, col, oldValue: old, newValue: value });
        this.redoStack = [];
        this.board.grid[row][col].value = value;
        return true;
    }

    getHint(): number | null {
        for (let r = 0; r < this.board.size; r++) {
            for (let c = 0; c < this.board.size; c++) {
                if (this.board.grid[r][c].isEmpty()) {
                    const val = this.solution.grid[r][c].value;
                    this.board.grid[r][c].value = val;
                    this.board.grid[r][c].isGiven = true;
                    this.hintsUsed++;
                    return val;
                }
            }
        }
        return null;
    }

    undo(): void {
        const m = this.undoStack.pop();
        if (!m) return;
        this.board.grid[m.row][m.col].value = m.oldValue;
        this.redoStack.push(m);
    }

    redo(): void {
        const m = this.redoStack.pop();
        if (!m) return;
        this.board.grid[m.row][m.col].value = m.newValue;
        this.undoStack.push(m);
    }

    saveSnapshot(): BoardSnapshot {
        return this.board.grid.map(row =>
            row.map(cell => ({ value: cell.value, isGiven: cell.isGiven }))
        );
    }

    restoreSnapshot(snap: BoardSnapshot): void {
        for (let r = 0; r < this.board.size; r++)
            for (let c = 0; c < this.board.size; c++) {
                this.board.grid[r][c].value = snap[r][c].value;
                this.board.grid[r][c].isGiven = snap[r][c].isGiven;
            }
    }

    getScore(): number {
        return this.scorer.calculate(this.difficulty, this.timer.getElapsed(), this.hintsUsed);
    }

    isSolved(): boolean { return this.board.isComplete(); }
}

// ============================================================
// Observer Implementations
// ============================================================
class TimerDisplay implements Observer {
    constructor(private timer: Timer) {}

    update(): void {
        console.log(`Timer: ${this.timer.getElapsed()}s`);
    }
}

class ScoreDisplay implements Observer {
    constructor(private game: GameSession) {}

    update(): void {
        console.log(`Score: ${this.game.getScore()}`);
    }
}

// ============================================================
// Demo
// ============================================================
function main(): void {
    const solver = new BacktrackingSolver();

    // Generate and display a 9x9 puzzle
    const game = new GameSession(solver, 9, Difficulty.MEDIUM);
    console.log('=== Generated Puzzle (Medium) ===');
    console.log(game.board.toString());

    // Wire up observers
    const timerDisplay = new TimerDisplay(game.timer);
    game.timer.addObserver(timerDisplay);

    // Player makes a move
    game.setCell(0, 3, 5);
    console.log('After player move at (0,3)=5:');
    console.log(game.board.toString());

    // Undo
    game.undo();
    console.log('After undo:');
    console.log(game.board.toString());

    // Redo
    game.redo();
    console.log('After redo:');
    console.log(game.board.toString());

    // Hint
    const hint = game.getHint();
    if (hint !== null) {
        console.log(`Hint given: ${hint}`);
        console.log(game.board.toString());
    }

    // Snapshot
    const snap = game.saveSnapshot();
    game.setCell(0, 4, 3);
    game.restoreSnapshot(snap);
    console.log('After save/restore snapshot:');
    console.log(game.board.toString());

    // Solve
    const copy = game.board.clone();
    solver.solve(copy);
    console.log('=== Solved Board ===');
    console.log(copy.toString());
    console.log(`Validation: ${copy.isValid() ? 'valid' : 'invalid'}`);
    console.log(`Complete: ${copy.isComplete() ? 'yes' : 'no'}`);

    // Test different board sizes
    for (const size of [4, 6, 9] as const) {
        const gen = new PuzzleGenerator(solver);
        const b = gen.generate(size, Difficulty.EASY);
        console.log(`=== ${size}x${size} Puzzle ===`);
        console.log(b.toString());
        console.log(`Valid: ${b.isValid() ? 'yes' : 'no'}`);
    }
}

main();
```

## 7. Sequence Diagram

```mermaid
sequenceDiagram
    participant Player
    participant GameSession
    participant Board
    participant SolverStrategy
    participant PuzzleGenerator
    participant Timer
    participant Scorer

    Note over GameSession, PuzzleGenerator: Initialization
    GameSession->>PuzzleGenerator: generate(size, difficulty)
    PuzzleGenerator->>SolverStrategy: solve(fullBoard)
    SolverStrategy-->>PuzzleGenerator: solved board
    PuzzleGenerator->>PuzzleGenerator: remove cells (verify uniqueness)
    PuzzleGenerator-->>GameSession: puzzle board
    GameSession->>SolverStrategy: solve(puzzle)
    SolverStrategy-->>GameSession: solution board
    GameSession->>Timer: start()

    Note over Player, Scorer: Gameplay
    Player->>GameSession: setCell(row, col, value)
    GameSession->>Board: validate move
    Board-->>GameSession: safe/unsafe
    GameSession->>GameSession: push to undoStack
    GameSession-->>Player: accepted/rejected

    Player->>GameSession: getHint()
    GameSession->>GameSession: find empty cell
    GameSession->>Board: fill from solution
    GameSession-->>Player: hint value

    Player->>GameSession: undo()
    GameSession->>GameSession: pop from undoStack
    GameSession->>Board: restore old value

    Player->>GameSession: saveSnapshot()
    GameSession-->>Player: BoardSnapshot

    Note over Player, Scorer: Completion
    Player->>GameSession: isSolved()
    GameSession->>Board: isComplete()
    Board-->>GameSession: true
    GameSession->>Timer: stop()
    GameSession->>Scorer: calculate(difficulty, elapsed, hints)
    Scorer-->>GameSession: score
    GameSession-->>Player: score + solved
```

## 8. Extensibility

### Adding a New Solving Algorithm

Implement `SolverStrategy` interface and plug it into `GameSession`:

```cpp
class DancingLinksSolver : public SolverStrategy {
public:
    bool solve(Board& board) override {
        // DLX algorithm implementation
        return true;
    }
    std::string getName() const override { return "Dancing Links"; }
};

// Usage
auto game = GameSession(std::make_shared<DancingLinksSolver>(), 9, Difficulty::Hard);
```

### Adding a New Board Size

The board size must be a composite number (factors determine sub-grid dimensions). The current `Board` constructor auto-computes `boxRows` and `boxCols` from any size, so 12×12, 25×25, etc. work without code changes. For validation, ensure the size has at least two factors:

- **4×4** → 2×2 regions
- **6×6** → 2×3 regions
- **9×9** → 3×3 regions
- **16×16** → 4×4 regions
- **12×12** → 3×4 regions (automatic)
- **25×25** → 5×5 regions (automatic)

### Adding a New Difficulty Level

Add a new enum value and configure its removal factor:

```cpp
enum class Difficulty { Easy, Medium, Hard, Expert, Insane };

const std::map<Difficulty, double> removalFactors = {
    // ...
    { Difficulty::Insane, 0.75 },
};
```

### Adding a New Generator Heuristic

Extend via Template Method — create a subclass of an abstract generator that overrides the cell removal order:

```cpp
class AbstractGenerator {
public:
    Board generate(int size, Difficulty d) {
        Board board(size);
        fillDiagonalBoxes(board);
        solver_->solve(board);
        Board solved = board.clone();
        removeCells(board, solved, d);
        return board;
    }

protected:
    virtual std::vector<std::pair<int,int>> removalOrder(int size) = 0;
    void fillDiagonalBoxes(Board& board) { /* ... */ }
    // ...
};

class SymmetricGenerator : public AbstractGenerator {
protected:
    std::vector<std::pair<int,int>> removalOrder(int size) override {
        // Remove symmetric pairs for aesthetic symmetry
    }
};
```

### Adding New Scoring Rules

The `Scorer` class can be made a strategy itself, or extended with bonuses:

```cpp
class StreakScorer : public Scorer {
public:
    int calculate(Difficulty d, int time, int hints) const override {
        int base = Scorer::calculate(d, time, hints);
        return base + (hints == 0 ? 1000 : 0);  // No-hint bonus
    }
};
```
