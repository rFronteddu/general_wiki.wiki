## Step 1: Tic Tac Toe in Java
```
import java.util.Scanner; // for input

public class TicTacToe {
    static char[][] board = {
        {' ', ' ', ' '},
        {' ', ' ', ' '},
        {' ', ' ', ' '}
    };

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        char currPlayer = 'X';
        boolean gameEnded = false;
        
        System.out.println("Welcome to TTT!");
        printBoard();

        while (!gameEnded) {
            System.out.println("Player " + currPlayer + ", enter your move (row and column: 0, 1, or 2): ");
            int row = sc.nextInt();
            int col = sc.nextInt();

            // validate row and col
            if (row < 0 || row > 2 || col < 0 || col > 2) {
                System.out.println("This position is off the board, try again");
                continue;
            }

            if (board[row][col] != ' ') {
                System.out.println("Cell already taken, try again");
                continue;
            }

            board[row][col] = currPlayer;
            printBoard();
            
            // check victory
            if (checkWinner(currPlayer)) {
                System.out.println(currPlayer + " won!");
                gameEnded = true;
            } else if (isBoardFull()) {
                // tie
                gameEnded = true;
            } else {
                // switch player
                currPlayer = (currPlayer == 'X') ? 'O' : 'X';
            }
        }
        sc.close();
    }

    static void printBoard() {
        System.out.println("-------------");
        for (int i = 0; i < 3; i++) {
            System.out.print("| ");
            for (int j = 0; j < 3; j++) {
                System.out.print(board[i][j] + " | ");
            }
            System.out.println();
            System.out.println("-------------");
        }
    }

    static boolean checkWinner(char player) {
        // row and col
        for (int i = 0; i < 3; i++) { 
            if ((board[i][0] == player && board[i][1] == player && board[i][2] == player) ||
               (board[0][i] == player && board[1][i] == player && board[2][i] == player)) return true;
        }
       // diagonal
       if ((board[0][0] == player && board[1][1] == player && board[2][2] == player) ||
               (board[0][2] == player && board[1][1] == player && board[2][0] == player)) return true;

       return false;
    }
 
    static boolean isBoardFull() {
       for (int i = 0; i < 3; i++) {
           for (int j = 0; j < 3; j++) {
               if(board[i][j] == ' ') return false;
           }
       }
       return true;
    }  
}
```

## Step 2: AI with min/max algorithm (opponent never loses!)

```
/**
     * Implements the Minimax algorithm to determine the optimal move in Tic Tac Toe.
     * <p>
     * This recursive function explores all possible future moves and assigns a score to each:
     * <ul>
     *   <li>+10 → Computer (AI) wins</li>
     *   <li>-10 → Human player wins</li>
     *   <li>0 → Draw</li>
     * </ul>
     * The algorithm chooses the move that maximizes the AI’s score and minimizes the human’s.
     * A depth penalty is applied to favor faster wins and slower losses.
     * <p>
     * It loops over all empty positions, simulates a move, recursively evaluates outcomes,
     * and returns the best score based on whether it’s maximizing (AI’s turn) or minimizing (Human’s turn).
     *
     * @param board       The current game board represented as a 2D character array.
     * @param depth       The depth of the recursive call — used to adjust scores for quicker outcomes.
     * @param isMaximizing True if it's the AI’s turn (maximizing player), false if it's the human’s turn.
     * @param ai          The character representing the AI (e.g., 'O').
     * @param human       The character representing the human player (e.g., 'X').
     * @return An integer score representing the evaluated utility of the current game state.
     */
    static int minmax(char[][] board, int depth, boolean isMaximizing, char ai, char human) {
        if (checkWinner(ai)) return 10 - depth;
        if (checkWinner(human)) return depth - 10;
        if (isBoardFull()) return 0;

        int bestScore = isMaximizing ? Integer.MIN_VALUE : Integer.MAX_VALUE;
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (board[i][j] == ' ') {
                    board[i][j] = isMaximizing ? ai : human;
                    int score = minmax(board, depth + 1, !isMaximizing, ai, human);
                    board[i][j] = ' ';
                    if (isMaximizing)
                        bestScore = Math.max(bestScore, score);
                    else
                        bestScore = Math.min(bestScore, score);
                }
            }
        }
        return bestScore;
    }

    static int[] findBestMove(char ai, char human) {
        int bestScore = Integer.MIN_VALUE;
        int[] move = new int[2];
        
        for (int i = 0; i < 3; i++) {
            for(int j = 0; j < 3; j++) {
                if(board[i][j] == ' ') {
                    board[i][j] = ai;
                    int score = minmax(board, 0, false, ai, human);
                    board[i][j] = ' ';
                    if(score > bestScore) {
                        bestScore = score;
                        move[0] = i;
                        move[1] = j;
                    }
                }
            }
        }
        return move;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        char human = 'X';
        char ai = 'O';
        
        System.out.println("Welcome to TTT (you = " + human + ", Computer = " + ai + ")");
        printBoard();

        while (true) {
            System.out.println("Your turn (row and column: 0, 1, or 2): ");
            int row = sc.nextInt();
            int col = sc.nextInt();

            // validate row and col
            if (row < 0 || row > 2 || col < 0 || col > 2) {
                System.out.println("This position is off the board, try again");
                continue;
            }

            if (board[row][col] != ' ') {
                System.out.println("Cell already taken, try again");
                continue;
            }

            board[row][col] = human;
            printBoard();
            
            // check victory
            if (checkWinner(human)) {
                System.out.println(human + " won!");
                break;
            } else if (isBoardFull()) {
                System.out.println("It's a draw!");
                break;
            } 
            // ai turn
            System.out.println("Computer's turn...");
            int[] bestMove = findBestMove(ai, human);
            board[bestMove[0]][bestMove[1]] = ai;
            printBoard();
           
            // check victory
            if (checkWinner(ai)) {
                System.out.println("AI won!");
                break;
            } else if (isBoardFull()) {
                System.out.println("It's a draw!");
                break;
            } 
        }
        sc.close();
    }
```
