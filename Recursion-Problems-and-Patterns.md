### RECURSION!!

1. Given an array of strings, find if the given strings can be chained to form a circle. 
A string X can be put before another string Y in circle if the last character of X is same as first character of Y

>    
Input: {"for", "geek", "rig", "kaf"}   
Output: Yes    

```
public boolean wordCircle(String [] words) {
		int index = 1;
		char prev = words[0].charAt(words[0].length()-1);
		return wordCircle(words, index, prev);
	}
	
	private boolean wordCircle(String [] words, int index, char prev) { 
		if (index == words.length) {
			System.out.println(Arrays.toString(words));
			return prev == words[0].charAt(0);
		}
		
		for (int i=index; i<words.length; i++) {
			if(words[i].charAt(0) == prev) {
				String tmp = words[index];
				words[index] = words[i];
				words[i] = tmp;
				
				boolean result = wordCircle(words, index+1, words[index].charAt(words[index].length()-1));
				if (result) {
					return true;
				}
			}
		}
		
		return false;
	}
```