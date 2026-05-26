# calc-python

A simple Python calculator with basic arithmetic operations.

## Functions

- `add(a, b)` — returns the sum of a and b
- `subtract(a, b)` — returns the difference of a and b
- `multiply(a, b)` — returns the product of a and b
- `divide(a, b)` — returns the quotient of a and b (raises ValueError if b is 0)

## Usage

```python
from calc import add, subtract, multiply, divide

add(2, 3)       # 5
subtract(10, 4) # 6
multiply(3, 4)  # 12
divide(10, 2)   # 5.0
```

## Tests

```bash
pytest test_calc.py
```
