Given a string s, find the length of the longest substring without repeating characters.


```
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Set<Character> chars = new HashSet<>();
        int longest = 0;
        int left = 0;
        
        for (int i = 0; i < s.length(); i++) {   
            char currentChar = s.charAt(i);
            
            if (!chars.add (currentChar)) {
                while (s.charAt (left) != currentChar) {
                    chars.remove (s.charAt(left));
                    left++;
                }
                // we move the pointer to the first instance of the repeated char so we can
                // create the new sequence
                left++;
            }
            
            // array starts from 0 so need to add 1
            longest = Math.max(longest, i - left + 1);
        }
        return longest;
    }
}
```