```java
import java.util.Random;

public class Board {
    private final int rows;
    private final int cols;
    private final int minesCounts;
    private final Cell[][] cells;
    private final Random random = new Random();

    Board(int rows, int cols, int minesCounts) {
        this.rows = rows;
        this.cols = cols;
        this.minesCounts = minesCounts;
        this.cells = new Cell[rows][cols];

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                cells[r][c] = new Cell();
            }
        }

        placeMines();
        countNeighbors();
    }

    private void placeMines() {
        int placed = 0;
        while (placed < minesCounts) {
            int r = random.nextInt(rows);
            int c = random.nextInt(cols);

            if (cells[r][c].isMine()) {
                continue;
            }

            cells[r][c].setMine(true);
            placed++;
        }
    }

    public boolean isInside(int row, int col) {
        return row >= 0 && row < rows && col >= 0 && col < cols;
    }

    private void countNeighbors() {
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                int count = 0;

                for (int dr = -1; dr <= 1; dr++) {
                    for (int dc = -1; dc <= 1; dc++) {
                        if (dr == 0 && dc == 0) {
                            continue;
                        }
                        int nr = r + dr;
                        int nc = c + dc;
                        if (isInside(nr, nc) && cells[nr][nc].isMine()) {
                            count++;
                        }
                    }
                }
                cells[r][c].setNeighbors(count);
            }
        }
    }

    public boolean isWon() {
        for (Cell[] line: cells) {
            for (Cell cell: line) {
                if (!cell.isMine() && !cell.isOpen()) return false;
            }
        }
        return true;
    }

    public void toggleFlag(int row, int col) {
        Cell cell = cells[row][col];
        cell.setFlagged(!cell.isFlagged());
    }

    public int minesLeft() {
        int flag = 0;
        for (Cell[] line: cells) {
            for (Cell cell: line) {
                if (cell.isFlagged()) {
                    flag++;
                }
            }
        }
        return minesCounts - flag;
    }

    private char symbol(int row, int col, boolean showMines) {
        Cell cell = cells[row][col];

        if (cell.isOpen()) {
            if (cell.isMine()) return '*';
            if (cell.getNeighbors() == 0) return '.';
            return (char) ('0' + cell.getNeighbors());
        }

        if (showMines) {
            if (cell.isMine()) return '*';
            if (cell.isFlagged()) return  'x';
        }

        if (cell.isFlagged()) return 'F';
        return '#';
    }
}
```

```java
    private void expandZeros() {
        boolean changed = true;

        while (changed) {
            changed = false;

            for (int r = 0; r < rows; r++) {
                for (int c = 0; c < cols; c++) {
                    Cell cell = cells[r][c];
                    if (!cell.isOpen() || cell.isMine() || cell.getNeighborMines() != 0) {
                        continue;
                    }

                    for (int dr = -1; dr <= 1; dr++) {
                        for (int dc = -1; dc <= 1; dc++) {
                            int nr = r + dr;
                            int nc = c + dc;
                            if (isInside(nr, nc) && !cells[nr][nc].isOpen()) {
                                cells[nr][nc].setFlagged(false);
                                cells[nr][nc].setOpen(true);
                                changed = true;
                            }
                        }
                    }
                }
            }
        }
    }
```

```java
    public void print(boolean showMines) {
        System.out.println();
        System.out.print("    ");
        for (int c = 0; c < cols; c++) {
            System.out.print(pad(c + 1) + " ");
        }
        System.out.println();

        for (int r = 0; r < rows; r++) {
            System.out.print(pad(r + 1) + " |");
            for (int c = 0; c < cols; c++) {
                System.out.print(" " + symbolAt(r, c, showMines) + " ");
            }
            System.out.println();
        }
        System.out.println();
    }
    
    private String pad(int number) {
        return number < 10 ? " " + number : "" + number;
    }

    public boolean isOpen(int row, int col) {
        return cells[row][col].isOpen();
    }
    
    public boolean isFlagged(int row, int col) {
        return cells[row][col].isFlagged();
    }
```

```java
public class Cell {
    private boolean mine;
    private boolean open;
    private boolean flagged;
    private int neighbors;

    public boolean isMine() { return mine; }

    public void setMine(boolean mine) {
        this.mine = mine;
    }

    public boolean isOpen() {
        return open;
    }

    public void setOpen(boolean open) {
        this.open = open;
    }

    public boolean isFlagged() {
        return flagged;
    }

    public void setFlagged(boolean flagged) {
        this.flagged = flagged;
    }

    public int getNeighbors() {
        return neighbors;
    }

    public void setNeighbors(int neighbors) {
        this.neighbors = neighbors;
    }
}
```