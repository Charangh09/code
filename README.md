# code

Explanation:

Create a stack and put -1 in it. This helps calculate the length of valid parentheses.
Go through the string one character at a time.
If the character is '(', store its index in the stack.
If the character is ')', remove the top index from the stack.

If the stack is still not empty, calculate the current valid length using:

current length = current index - top of stack

Update the maximum length if needed.

If the stack becomes empty, add the current index to the stack. This acts as a new starting point for future valid substrings.
After checking all characters, return the maximum length found.

Time Complexity: O(n) because the string is scanned only once.

Space Complexity: O(n) because the stack may store up to n indices in the worst case.
