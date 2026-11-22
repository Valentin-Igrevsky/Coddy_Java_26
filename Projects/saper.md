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