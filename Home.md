Welcome to the csc312AdvJava wiki!

Pseudo code 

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
        hmap = ... hmap thing for the board ...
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

Concurrent URL downloads. Download all 25 positions x 3 games at once (75 requests).
```
# https://stackoverflow.com/questions/1842734/how-to-asynchronously-call-a-method-in-java#24110327
new Thread(new Runnable() {
    public void run() {
        //Do whatever
    }
}).start();
# Or...
new Thread(() -> {
    //Do whatever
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