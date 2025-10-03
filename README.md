# Title: Improving Python Code Readability with AI Prompts

## Task
The task was to take messy Python code and refine it to be more readable, Pythonic, and professional while keeping the same logic.

## Role
- AI was asked to act as a **Python tutor**.

## Constraints
- Do not change the logic.
- Improve readability, structure, and best practices.
- Follow PEP8 standards.

## Process (Critique → Refine)
- **Before Code:**

```python
def find_even_numbers(list1):
    result = []
    for i in range(len(list1)):
        if list1[i] % 2 == 0:
            result.append(list1[i])
    return result

numbers = [1,2,3,4,5,6,7,8,9,10]
print(find_even_numbers(numbers))
```

# Iteration 1 (Prompt 1): 
"Act as a Python tutor. Improve readability of this code without changing logic."

# Output: 
Used list comprehension, added docstring.

# Critique:
 Better, but needed type hints and cleaner structure.

# Iteration 2 (Prompt 2):
 "Add type hints and improve code formatting according to PEP8."

Output: Added type hints, proper formatting, and a __main__ block.


- **Before Code:**
```python
from typing import List

def find_even_numbers(numbers: List[int]) -> List[int]:
    """Return a list of even numbers from the given list."""
    return [num for num in numbers if num % 2 == 0]

if __name__ == "__main__":
    numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    print(find_even_numbers(numbers))
```


Before → After Note

The before code was functional but messy and less Pythonic.

The after code is concise, readable, follows best practices, and includes type hints.



