# PALINDROME-NUMBER
class Solution(object):     def isPalindrome(self, x):         if x &lt; 0:             return False                  # Convert the number to string and check if it reads the same backward         return str(x) == str(x)[::-1]                  
