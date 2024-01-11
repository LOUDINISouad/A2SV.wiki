Welcome to the A2SV wiki!
## General informations:
- Array: An array is an ordered collection of elements. Elements are stored in sequential order and accessed by their index, which starts from 0. 
- Dictionary: A dictionary is an unordered collection of key-value pairs. Elements are stored with a unique key, and values are accessed by their corresponding keys. 
- A list is a data structure in Python that is a mutable, or changeable, ordered sequence of elements. Each element or value that is inside of a list is called an item. Just as strings are defined as characters between quotes, lists are defined by having values between square brackets [ ] .
- The round function in Python is a built-in function that rounds a number to the nearest even number.

- A palindrome is a word, number, phrase, or other sequence of symbols that reads the same backwards as forwards, such as madam or racecar. 
- A prime number is a number that can only be divided by itself and 1 without remainders.
- In Python, strings are sequences of characters, and you can access individual characters in a string using indexing. The line s = s[1:] is a way of updating the string s by removing the first character from it.

### Steps to shuffle an array : 
1.  Initialize an Empty List:
2.  Create an empty list named shuffled_array to store the shuffled elements.
 . Iterate Over the Range of n:
3.  Use a for loop to iterate over the range of n. This is because you have pairs of elements, and n represents the half-length of the array.
 . Append xi and yi to the Shuffled Array:
4.  For each iteration, append nums[i] (xi) and nums[i + n] (yi) to the shuffled_array.
 . In the example, nums[i] corresponds to the x elements, and nums[i + n] corresponds to the y elements.
5. Return the Shuffled Array:
6. After the loop completes, the shuffled_array will contain all the shuffled elements.
 . Return the shuffled_array as the final result.

### Steps to find Palindrome Number : 
 step-by-step breakdown of the logic
1. Check if the given number x is negative. If it is, return False because negative numbers cannot be palindromes.
2. Convert the number to a string to make it iterable.
3. Reverse the string using slicing [::-1].
4. Convert the reversed string back to an integer.
5. Compare the original number with the reversed number. If they are the same, return True; otherwise, return False.
