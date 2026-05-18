# calculator

A simple Python calculator module with basic arithmetic operations.

## Features

- Addition
- Subtraction
- Multiplication
- Division (with zero-division protection)

## Installation

No external dependencies required. Just clone this repository and run:

```bash
python calculator.py
```

## Usage

```python
from calculator import add, subtract, multiply, divide

result = add(2, 3)       # 5
result = subtract(5, 2)  # 3
result = multiply(3, 4)  # 12
result = divide(10, 2)   # 5.0
```

## Running Tests

```bash
pytest test_calculator.py
```
