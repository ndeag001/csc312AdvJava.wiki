Welcome to the csc312AdvJava wiki!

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