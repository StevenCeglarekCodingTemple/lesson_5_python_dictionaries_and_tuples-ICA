# Lesson 5: Dictionaries, Sets, and Tuples - Student Exercises

## 📋 Instructions for Students

**How to use this file:**
1. Create a new Python file (e.g., `lesson5_practice.py`) for your work
2. Copy the starter code from each exercise into your Python file
3. Complete the tasks as instructed
4. Test your code and compare with expected outputs
5. Ask questions if you get stuck!

**Tip:** Work through the exercises in order - they build on each other!

---

## 🏗️ Exercise 1: Dictionary Looping Practice
**Topic:** Basic dictionary operations and looping methods  
**Time:** 5 minutes  
**Learning Goal:** Master different ways to loop through dictionaries

### Starter Code:
```python
# Copy this into your Python file
student_scores = {"Alice": 85, "Bob": 92, "Charlie": 78, "Diana": 96}

# Task 1: Loop through and print all student names
print("=== Student Names ===")
# Your code here

# Task 2: Loop through and print all scores
print("\n=== All Scores ===")
# Your code here

# Task 3: Loop through and print "Name: Score" for each student
print("\n=== Name and Score ===")
# Your code here

# Task 4: Use .get() to safely check scores for students who might not exist
students_to_check = ["Alice", "Bob", "Charlie", "David", "Eve"]
print("\n=== Safe Score Checking ===")
# Your code here - use .get() with a default message
```

### Expected Output:
```
=== Student Names ===
Alice
Bob
Charlie
Diana

=== All Scores ===
85
92
78
96

=== Name and Score ===
Alice: 85
Bob: 92
Charlie: 78
Diana: 96

=== Safe Score Checking ===
Alice: 85
Bob: 92
Charlie: 78
David: No score recorded
Eve: No score recorded
```

---

## 🏗️ Exercise 2: Nested Dictionary Building
**Topic:** Creating and working with nested dictionary structures  
**Time:** 8 minutes  
**Learning Goal:** Build confidence with multi-level dictionaries

### Starter Code:
```python
# Copy this into your Python file

# Task 1: Build this inventory structure
inventory = {
    "electronics": {
        "laptop": {"price": 999, "stock": 5},
        "phone": {"price": 699, "stock": 12}
    },
    "books": {
        "python_guide": {"price": 49, "stock": 8}
    }
}

# Task 2: Access and print the laptop price
print("Laptop price:", )  # Fill in the access code

# Task 3: Update the phone stock to 10
# Your code here

# Task 4: Add a new book: "web_development" with price 39 and stock 15
# Your code here

# Task 5: Add a new category "clothing" with item "t_shirt" (price: 25, stock: 20)
# Your code here

# Task 6: Print the entire updated inventory
print("\nFull inventory:")
# Your code here (hint: you can just print the whole dictionary)

# Bonus: Calculate total value of all laptop inventory (price × stock)
# Your code here
```

### Tasks Checklist:
- [ ] Access nested values correctly
- [ ] Update existing nested values
- [ ] Add new items to existing categories
- [ ] Add completely new categories
- [ ] Navigate the nested structure confidently

---

## 🏗️ Exercise 3: Restaurant Menu System
**Topic:** Complex nested dictionary application  
**Time:** 10 minutes  
**Learning Goal:** Apply nested dictionaries to solve real-world problems

### Starter Code:
```python
# Copy this into your Python file
menu = {
    "appetizers": {
        "nachos": {"price": 8.99, "ingredients": ["chips", "cheese", "jalapeños"]},
        "wings": {"price": 12.99, "ingredients": ["chicken", "sauce", "celery"]}
    },
    "entrees": {
        "burger": {"price": 14.99, "ingredients": ["beef", "bun", "lettuce"]},
        "pasta": {"price": 16.99, "ingredients": ["noodles", "sauce", "cheese"]}
    }
}

# Task 1: Print all appetizer names
print("=== Appetizers ===")
# Your code here

# Task 2: Find and print the most expensive item
print("\n=== Most Expensive Item ===")
most_expensive_price = 0
most_expensive_item = ""
# Your code here - loop through all categories and items

print(f"Most expensive: {most_expensive_item} at ${most_expensive_price}")

# Task 3: Add a new dessert category with two items
print("\n=== Adding Desserts ===")
# Add: "ice_cream" (price: 5.99, ingredients: ["vanilla", "chocolate"])
# Add: "cake" (price: 7.99, ingredients: ["flour", "sugar", "eggs"])
# Your code here

# Task 4: Update pasta price to 15.99
print("\n=== Updating Pasta Price ===")
# Your code here

# Task 5: Find all items that contain "cheese" in their ingredients
print("\n=== Items with Cheese ===")
# Your code here

# Bonus: Calculate the average price across all menu items
print("\n=== Average Price ===")
# Your code here
```

### Challenge Questions:
1. How would you add a "dietary_info" field to each item?
2. How would you find all vegetarian options?
3. How would you create a "chef's special" discount category?

---

## 🏗️ Exercise 4: Social Network and Inventory Analysis
**Topic:** Set operations for real-world scenarios  
**Time:** 10 minutes  
**Learning Goal:** Apply set operations to solve business problems

### Starter Code:
```python
# Copy this into your Python file

# === Scenario 1: Social Network Analysis ===
print("=== SOCIAL NETWORK ANALYSIS ===")

# Given: Friend lists for Alice and Bob
alice_friends = {"Bob", "Charlie", "David", "Eve"}
bob_friends = {"Alice", "Charlie", "Frank", "Grace"}

print(f"Alice's friends: {alice_friends}")
print(f"Bob's friends: {bob_friends}")

# Task 1: Find mutual friends between Alice and Bob
mutual_friends = # Your code here
print(f"Mutual friends: {mutual_friends}")

# Task 2: Find friend suggestions for Alice (Bob's friends who aren't Alice's friends, excluding Alice herself)
suggestions_for_alice = # Your code here
print(f"Friend suggestions for Alice: {suggestions_for_alice}")

# Task 3: Calculate the total size of their combined social network (including Alice and Bob)
total_network = # Your code here
total_network_size = len(total_network)
print(f"Total network size: {total_network_size}")

# Task 4: Find people who are friends with exactly one of them
exclusive_friends = # Your code here
print(f"Exclusive friends: {exclusive_friends}")

print("\n" + "="*50)

# === Scenario 2: Inventory Management ===
print("=== INVENTORY MANAGEMENT ===")

# Given: Store inventory data
in_stock = {"laptop", "mouse", "keyboard", "monitor", "speakers"}
on_order = {"laptop", "webcam", "headphones", "monitor"}
back_ordered = {"tablet", "smartphone", "laptop"}

print(f"In stock: {in_stock}")
print(f"On order: {on_order}")
print(f"Back ordered: {back_ordered}")

# Task 1: Find items that will be available soon (in stock OR on order)
available_soon = # Your code here
print(f"Available soon: {available_soon}")

# Task 2: Find potentially overstocked items (in stock AND on order)
overstocked = # Your code here
print(f"Potentially overstocked: {overstocked}")

# Task 3: Find items that need to be ordered urgently (back-ordered but NOT on order)
need_to_order = # Your code here
print(f"Need to order urgently: {need_to_order}")

# Task 4: Find items that are completely unavailable (back-ordered but NOT in stock)
unavailable = # Your code here
print(f"Completely unavailable: {unavailable}")

# Bonus: Create a priority ordering list based on back-ordered items
print(f"\n=== PRIORITY ANALYSIS ===")
# Which back-ordered items should we prioritize? (Hint: consider what's not on order)
```

### Expected Results:
```
Mutual friends: {'Charlie'}
Friend suggestions for Alice: {'Frank', 'Grace'}
Total network size: 8
Exclusive friends: {'David', 'Eve', 'Frank', 'Grace'}
Available soon: {'laptop', 'mouse', 'keyboard', 'monitor', 'speakers', 'webcam', 'headphones'}
Overstocked: {'laptop', 'monitor'}
Need to order urgently: {'tablet', 'smartphone'}
Completely unavailable: {'tablet', 'smartphone'}
```

---

## 🏗️ Exercise 5: Spell Checker
**Topic:** Set operations for data processing  
**Time:** 10 minutes  
**Learning Goal:** Use sets for practical text analysis

### Starter Code:
```python
# Copy this into your Python file

# Provided dictionary of correct words
dictionary = {
    "the", "quick", "brown", "fox", "jumps", "over", "lazy", "dog",
    "hello", "world", "python", "programming", "computer", "science"
}

# Text to check
text = "the quik brown fox jumsp over the lazy dog"

print(f"Dictionary: {dictionary}")
print(f"Text to check: '{text}'")
print()

# Task 1: Split text into words and convert to set
words_in_text = # Your code here
print(f"Words in text: {words_in_text}")

# Task 2: Find misspelled words (words not in dictionary)
misspelled = # Your code here
print(f"Misspelled words: {misspelled}")

# Task 3: Find correctly spelled words
correctly_spelled = # Your code here
print(f"Correctly spelled: {correctly_spelled}")

# Task 4: Calculate accuracy percentage
total_words = len(words_in_text)
correct_words = len(correctly_spelled)
accuracy = # Your code here (calculate percentage)
print(f"Accuracy: {accuracy:.1f}%")

# Bonus Task: Suggest corrections for misspelled words
# Hint: For each misspelled word, find dictionary words that are similar
print(f"\n=== BONUS: Spelling Suggestions ===")
for word in misspelled:
    print(f"'{word}' might be:", end=" ")
    # Simple suggestion: find words in dictionary that start with same letter
    suggestions = # Your code here
    print(suggestions)

# Challenge: Can you implement a better suggestion algorithm?
# Ideas: words with same length, words with similar letters, etc.
```

### Expected Output:
```
Words in text: {'the', 'quik', 'brown', 'fox', 'jumsp', 'over', 'lazy', 'dog'}
Misspelled words: {'quik', 'jumsp'}
Correctly spelled: {'the', 'brown', 'fox', 'over', 'lazy', 'dog'}
Accuracy: 75.0%
```

---

## 🏗️ Exercise 6: Data Structure Integration Challenge
**Topic:** Combining dictionaries, sets, and tuples  
**Time:** 15 minutes  
**Learning Goal:** Apply all three data structures in a comprehensive system

### Starter Code:
```python
# Copy this into your Python file

# Student Library Management System
print("=== STUDENT LIBRARY MANAGEMENT SYSTEM ===")

# Starting data structure
students = {
    "student001": {
        "name": "Alice", 
        "grade": 10,
        "subjects": {"math", "science", "english"},
        "seat": (2, 3)  # row, column tuple
    },
    "student002": {
        "name": "Bob",
        "grade": 10, 
        "subjects": {"math", "history", "art"},
        "seat": (1, 2)
    }
}

print("Initial student data:")
for student_id, data in students.items():
    print(f"{student_id}: {data}")

# Task 1: Add a new student
print(f"\n=== Task 1: Adding New Student ===")
# Add student003: name="Charlie", grade=11, subjects={"science", "english", "history"}, seat=(2, 1)
# Your code here

# Task 2: Find all unique subjects being taught
print(f"\n=== Task 2: All Subjects ===")
all_subjects = # Your code here (combine all student subjects)
print(f"All subjects taught: {all_subjects}")

# Task 3: Find students taking both math and science
print(f"\n=== Task 3: Math AND Science Students ===")
math_and_science_students = []
# Your code here
print(f"Students taking both math and science: {math_and_science_students}")

# Task 4: Calculate average grade
print(f"\n=== Task 4: Average Grade ===")
total_grade = 0
student_count = 0
# Your code here
average_grade = # Calculate average
print(f"Average grade: {average_grade:.1f}")

# Task 5: Find students in the same row
print(f"\n=== Task 5: Students in Same Row ===")
# Group students by row number (first part of seat tuple)
# Your code here
# Print which students share rows

# Bonus Task 6: Subject popularity analysis
print(f"\n=== Bonus: Subject Popularity ===")
# Count how many students take each subject
subject_count = {}
# Your code here
# Print subjects ordered by popularity

# Bonus Task 7: Seating chart
print(f"\n=== Bonus: Seating Chart ===")
# Create a visual representation of where students sit
# Your code here
# Show a simple grid with student names in their positions

# Challenge: Add functionality to:
# - Move a student to a new seat
# - Find available seats
# - Add/remove subjects for a student
# - Find study group recommendations (students with common subjects)
```

### Advanced Challenges:
1. **Study Groups**: Find students who share at least 2 subjects
2. **Seating Optimization**: Suggest seat swaps to put students with common subjects near each other
3. **Grade Tracking**: Add test scores and calculate subject-specific averages
4. **Schedule Conflicts**: Check if students can form study groups based on subject overlap

### Expected Functionality:
- Add/modify student records using dictionaries
- Use sets for subject analysis and finding overlaps
- Use tuples for immutable seat coordinates
- Combine all three for complex queries and analysis

---

## 🎯 Success Criteria

By completing these exercises, you should be able to:

### Dictionaries ✅
- [ ] Create and modify dictionaries
- [ ] Use safe access methods (`.get()`)
- [ ] Loop through dictionaries in different ways
- [ ] Work with nested dictionary structures
- [ ] Choose dictionaries for key-value data

### Sets ✅
- [ ] Create sets and understand uniqueness
- [ ] Use set operations (union, intersection, difference)
- [ ] Apply sets to real-world problems
- [ ] Understand when sets provide performance benefits
- [ ] Use sets for data analysis and filtering

### Tuples ✅
- [ ] Create tuples and understand immutability
- [ ] Use tuple unpacking for multiple assignment
- [ ] Choose tuples for fixed, ordered data
- [ ] Use tuples in function returns
- [ ] Combine tuples with other data structures

### Integration ✅
- [ ] Choose the right data structure for each scenario
- [ ] Combine multiple data structures effectively
- [ ] Solve complex problems using all three types
- [ ] Debug common issues with each data structure

---

## 💡 Tips for Success

1. **Start Simple**: Get basic operations working before adding complexity
2. **Test Frequently**: Run your code often to catch errors early
3. **Use Print Statements**: Debug by printing intermediate results
4. **Read Error Messages**: Python's error messages are usually helpful
5. **Ask Questions**: Don't hesitate to ask for help when stuck!

## 🚀 Next Steps

Once you complete these exercises:
- Review the lesson material for concepts you found challenging
- Try the extension challenges for additional practice
- Apply these data structures to your own projects
- Prepare for the assessment exercises

**Good luck with your practice!** 🎉 
