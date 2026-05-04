# Digit to Word Converter (Python)

#Overview
This is a simple Python program that converts digits from a user input into their corresponding word format.

Example:
- Input: "236"
- Output: "two three !"

# How It Works
- Takes a number as input (treated as a string)
- Uses a dictionary to map digits → words
- Iterates through each digit
- Builds a result string
- Prints the final converted output

#Tech Used

- Python
- Concepts:
  - Strings
  - Loops ("for")
  - Dictionaries
  - ".get()" method

#Code Logic
1. Store digit-word mappings in a dictionary
2. Loop through each character in input
3. Fetch word using dictionary
4. If digit not found → return ""!""
5. Append result to output string
6. Print final output

#Example Run
Enter phone: 236
Output: two three !

---

# What I Learned
- How to use dictionaries effectively
- Iterating through strings
- Handling missing keys using ".get()"
- Building output step-by-step

