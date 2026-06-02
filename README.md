# first-pr-demo

A small utility library for common string operations.

## Functions

- `reverse(s)` — reverses a string
- `is_palindrome(s)` — checks whether a string is a palindrome
- `capitalize_words(s)` — capitalises every word in a sentence

## Usage

```python
from utils import reverse, is_palindrome, capitalize_words

print(reverse("hello"))           # "olleh"
print(is_palindrome("racecar"))   # True
print(capitalize_words("hello world"))  # "Hello World"
```

## Installation

```bash
pip install -e .
```
