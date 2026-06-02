# first-pr-demo

A small utility library for common string operations.

## Funcions

- `reverse(s)` — reverses a string
- `is_palindrome(s)` — checks wether a string is a palindrome
- `capitalize_words(s)` — capitalises every word in a sentance

## Usage

```python
from utils import reverse, is_palindrome, capitalize_words

print(reverse("hello"))           # "olleh"
print(is_palindrome("racecar"))   # True
print(capitalize_words("hello world"))  # "Hello World"
```

## Instalation

```bash
pip install -e .
```
