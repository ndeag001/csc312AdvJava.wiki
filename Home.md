Welcome to the csc312AdvJava wiki!

Pseudo code.
```
words <- getWords()
WordsHashMap <- words // Holds all words.
wordPartsHashMap <- words // Holds permutations of all words.
PriorityQueue.compare <- function(BoardPosition p1, BoardPosition p2) {
 int score_p1 <- p1.numWordCombos + p1.twoThirdsHeuristic
 int score_p2 <- p2.numWordCombos + p2.twoThirdsHeuristic
 return (score_p1 > score_p2) ? -1 : 1
}

# Game loop
for numGame in range(1, 3):
 board <- BoardPosition[5][5] // Empty. Array to hold board positions.
 boardPositionsQueue <- new PriorityQueue<BoardPosition>(25) // Empty. Size = 25.
 boardWordCombos <- Array<BoardWordCombo> // Empty. Holds all BoardWordCombos.
 solved <- false; // Set game over to false.

 # Initialize the board.
 for each position:
  # Add board position.
  n <- new BoardPosition(row, col)
  # Initialize a heuristic to use when this board position is the final letter missing in a three-letter word.
  n.twoThirdsHeuristic <- 0
  # Initialize BoardPosition BoardWordCombos list.
  # Each board position will have between two and six BoardWordCombo elements in its list.
  n.boardWordCombos <- []
  # Add BoardPosition to board list.
  board[row][col].add(n)
 
 # Initialize boardWordCombos global variable.
 # For each new BoardWordCombo, add three BoardPositions.
 # For each added BoardPosition, add the BoardWordCombo instance to BoardPosition's boardWordCombos array.
 # Each position has up to six word combinations that may be formed.
 outerloop: # Define an outer loop to break out to.
 for each row=0-4:
  for each col=0-4:
   if row >= 3 and col >= 3:
    break outerloop # There are no BWCs to be formed in the bottom-left corner of board.
   newBoardWordCombos <- [] # Initialize empty list.
   if row < 3: // Rows 0-2 have down-facing combos.
    threeBoardPositions[] <- getThreeBoardPositions(row, col, "down")
    bwc <- new BoardWordCombo(threeBoardPositions) # Generate BWC with three positions.
    newBoardWordCombos.add(bwc)
   if col < 3: // Cols 0-2 have across-facing combos.
    threeBoardPositions[] <- getThreeBoardPositions(row, col, "across")
    bwc <- new BoardWordCombo(threeBoardPositions) # Generate BWC with three positions.
    newBoardWordCombos.add(bwc)
   for each bwc in newBoardWordCombos:
    boardWordCombos.add(bwc) # Add to global list of BWCs.
    for each bp in newBoardPositions:
     bp.boardWordCombos.add(bwc) # For each position instance, add bwc to position's internal bwc list.

 # Fill priority queue with the 25 board positions.
 for BoardPosition bp in board:
  boardPositionsQueue.add(bp)
 
 # Solve loop
 outerloop:
 while !solved && boardPositionsQueue.size() != 0:
   TopBp <- boardPositionsQueue.remove()
   TopBp.getLetter()
   ChangedBp <- [] # Unique list.
   for bwc in TopBp.boardWordCombos:
     # Check each bwc in board position's boardWordCombos list.
     solved <- bwc.isSolved()
     if solved:
      endGame()
      break outerloop
     if !bwc.isLegitimateWordPart()
      for bp in bwc.letters:
       bp.boardWordCombos.remove(bp)
       ChangedBp.add(bp) # Add bp needing to be re-sorted in queue.
     if bwc.oneLetterRemaining():
      bwc.lastLetter.twoThirdsHeuristic <- 5
      ChangedBp.add(bwc.lastLetter) # Add bp needing to be re-sorted in queue.
   # Re-sort any board positions needing to be updated in queue.
   boardPositionsQueue.re_sort(ChangedBp)


```
Sample final output of a game that is complete.
Numbers represent remaining # of board word combos that may be formed for a given position. "o6" is 1 bwc + 5 bonus points for being the last letter missing in the word "zoo".
```
game3 word:zoo location:b2-b4
_1 B0 a1 _1 _2 
_3 z2 _1 E0 _2 
c3 o1 c0 _1 e2 
_2 o6 B0 _1 _1 
_2 _2 _3 _3 _1 
```
=== Previous scratchwork ===
```
WordHashMap <- words
WordPartsHashMap <- words # Forms all permutations of words, e.g. "j _ _", "j o _", "j o b", etc.
List <BoardPosition> Board[][]
```
Note: Each spot on the board has a maximum of six combinations: horiz_1, horiz_2, horiz_3, vert_1, vert_2, vert_3.

Consider: One approach is to create a class called Combination. Then generate all of the combinations in the game. For example, spot 0,0 has two possible combinations. Each BoardSpot has a score which is the total number of possible words created using the combinations attached to that spot. So 0,0 has two combinations. When empty the combination may be filled with N possible words (N=Number of words in the game). So 0,0 has a score of N+N.
 

The two-dimensional array approach:
1. class BoardSpot, has numRow, numCol, letter="", BoardSpot.calculateOdds(), Boardspot.getLetter()
2. class GameBoard, has a two-dimensional array BoardSpot [][] for its rows and columns.
3.
```
for (i=1;i<4;i++) {
  GameBoard gb = new GameBoard(gameNum);
  gb.solve();
}
```
4.
```
GameBoard: main(gameNum) {
  BoardSpot spots = [][]
  GameBoard.initialize()
}
```
5.
```
GameBoard: initialize() {
  for (i=0;i<6;i++) {
    for (j=0;j<6;j++) {
      addSpot(i, j);
    }
  }
}
```
6.
```
GameBoard: addSpot(row, column) {
  spots[row][column] = new BoardSpot(row, column);
}
```
7. GameBoard.solve()


***
Previous scratchwork
***
```
# Download order of letters: a1, b1, c1, d1, e1, a2, b2, etc.
# i.e. pos=<column a-e><row 1-5>

public TestAll:
	for gameNum 1 to 3:
		Game(gameNum)

public void Game ( Integer gameNum ):
	# Two arrays, each containing 5 string buffers.
	cols <StringBuffer> = array(5);
	rows <StringBuffer> = array(5);
        hmap = ... hmap thing for the game solutions ...
	for row=1 to row=5: # gets a1, b1, c1, d1, e1, then a2, b2, ... e5.
		for col in "abcde":
			L <Character> = getBoardLetter(row, col);
			# Append letter to the respective string buffers.
			cols[col].append(L);
			w = test_success(cols[col], hmap)
			if w:
				do_success(w);
				return; # End
			rows[row].append(L);
			w = test_success(rows[row], hmap);
			if w:
				do_success(w);
				return; # End
	# Still here? Then no word has been found!
	# Print fail string or something.

public Character getBoardLetter(row, column):
	# Makes URL using row and column and then calls getURL(url).

public String test_success(string_to_test, hmap):
	# Test last three letters of the string against HashMap.
	# Return the word if found, otherwise return *null*.
	
	# The word has to have at least three letters in it.	
	if string_to_test.length() < 3: 
		return null;

        # Check if string is in hmap here.

public void do_success( Str word ) {
	System.out.println("Found the word:" + word);
}
```

Concurrent URL downloads. Download all 25 positions for a game at once.
This will reduce the game time as each download takes 2 seconds (success) or 15 seconds+retries (fail).
```
private int numComplete = 0;
private hmap
private array row
private array col
// Since the threads are asynchronous, they will need to thread-safely access numComplete.
// They will be updating the value (+1) then checking if the value==25.
// If 25: All letters are downloaded. Call word-checking function.
// Else: Do nothing.
// "Safely" increment numComplete when done (i.e. public void synchronized processComplete).
// For thread-safe see: https://stackoverflow.com/a/6324145
// Threads: https://stackoverflow.com/a/24110327
new Thread(new Runnable() {
    public void run() {
        // Call: getLetter(String url)
        // Call: synchronized addLetterToArrays(Character letter)
        // Call: synchronized checkLettersDownloaded()
        //       Increments numComplete and checks if numComplete == 25.
    }
}).start();
# Or...
new Thread(() -> {
    // Do ...
}).start();


```


splitString
From Week4Lecture.java

```
public ArrayList<String> splitString( String str ) {
	ArrayList<String> values = new ArrayList<String>();
	StringTokenizer tokenizer = new StringTokenizer( str, "," );
	while ( tokenizer.hasMoreTokens() ) {
		values.add( tokenizer.nextToken() );
	}
	return values;
}
```