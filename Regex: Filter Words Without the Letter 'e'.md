# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="587" height="305" alt="image" src="https://github.com/user-attachments/assets/66bbb696-4891-4c09-8dc3-d084821bb3d5" />

## Output <img width="522" height="270" alt="image" src="https://github.com/user-attachments/assets/fd61a1e7-97e1-442e-a08f-ed890e65e578" />


## Result 
The program filters out every word containing 'e' ('new', 'user', 'dinner') using re.search and returns ['goal', 'sit', 'eat'].
