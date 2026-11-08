# Тест простой функции

```python
def add(a, b):
    return a + b


def divide(a, b):
    if b == 0:
        raise ValueError("На ноль делить нельзя")
    return a / b
```

```python
from calc import add, divide
import pytest


def test_add_positive_numbers():
    assert add(2, 3) == 5


def test_add_negative_numbers():
    assert add(-1, -1) == -2


def test_add_zero():
    assert add(5, 0) == 5


def test_divide_returns_correct_result():
    assert divide(10, 2) == 5


def test_divide_by_zero_raises_error():
    with pytest.raises(ValueError, match="На ноль делить нельзя"):
        divide(10, 0)
```

# Тестируем функцию, которая работает со списком

```python
def get_even_numbers(numbers):
    return [n for n in numbers if n % 2 == 0]


def find_max(numbers):
    if not numbers:
        raise ValueError("Список пуст")
    return max(numbers)
```

```python
from list_utils import get_even_numbers, find_max
import pytest


def test_get_even_numbers_returns_only_even():
    assert get_even_numbers([1, 2, 3, 4, 5, 6]) == [2, 4, 6]


def test_get_even_numbers_empty_list():
    assert get_even_numbers([]) == []


def test_get_even_numbers_all_odd():
    assert get_even_numbers([1, 3, 5]) == []


def test_find_max_returns_largest():
    assert find_max([3, 7, 1, 9, 2]) == 9


def test_find_max_single_element():
    assert find_max([42]) == 42


def test_find_max_empty_list_raises_error():
    with pytest.raises(ValueError, match="Список пуст"):
        find_max([])
```

#  Тестируем функцию, которая работает со строками

```python
def is_palindrome(text):
    cleaned = text.lower().replace(" ", "")
    return cleaned == cleaned[::-1]


def count_words(text):
    if not text.strip():
        return 0
    return len(text.split())
```

```python
from text_utils import is_palindrome, count_words


def test_is_palindrome_simple_word():
    assert is_palindrome("шалаш") is True


def test_is_palindrome_with_spaces_and_case():
    assert is_palindrome("А роза упала на лапу Азора") is True


def test_is_palindrome_not_palindrome():
    assert is_palindrome("привет") is False


def test_count_words_regular_sentence():
    assert count_words("привет мир") == 2


def test_count_words_empty_string():
    assert count_words("") == 0


def test_count_words_only_spaces():
    assert count_words("   ") == 0
```