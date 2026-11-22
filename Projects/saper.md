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

        // метод установки мин
        // метод подсчета соседних мин для клетки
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
}
```

```java
public class Cell {
    private boolean mine;    // Если ли мина? true - есть, false - нету
    private boolean open;    // Открыта ли клетка? true - да, false - нет
    private boolean flagged; // Стоит ли флаг? true - да, false - нет
    private int neighbors;   // Количество мин в соседних клетках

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