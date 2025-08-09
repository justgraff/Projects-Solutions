# API Documentation Overview

This repository contains no source code and therefore exposes no public APIs, functions, or components of its own.

If you author a linked solution, we recommend including API documentation in your project. Below is guidance and examples by language to help you document your public surface area.

General checklist
- Overview: short description and features
- Installation: dependencies and setup
- Quickstart: minimal runnable example
- Public API reference: functions, classes, CLI commands
- Examples: practical usage scenarios
- Versioning and compatibility: supported language/runtime versions

Examples by language

Python
```python
"""fibonacci.py
Functions to generate Fibonacci numbers.

Public API
- fibonacci(n): list[int]
- fib_stream(): Iterator[int]
"""
from typing import Iterator, List

def fibonacci(n: int) -> List[int]:
    if n < 0:
        raise ValueError("n must be non-negative")
    a, b = 0, 1
    sequence = []
    for _ in range(n):
        sequence.append(a)
        a, b = b, a + b
    return sequence

def fib_stream() -> Iterator[int]:
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b
```

Node.js
```js
// index.js
// Public API
// - fibonacci(n: number): number[]
export function fibonacci(n) {
  if (!Number.isInteger(n) || n < 0) throw new TypeError("n must be >= 0");
  const out = [];
  let a = 0, b = 1;
  for (let i = 0; i < n; i++) { out.push(a); [a, b] = [b, a + b]; }
  return out;
}
```

Go
```go
// Package mathx exposes classic number utilities.
package mathx

// Fibonacci returns the first n Fibonacci numbers.
func Fibonacci(n int) []int {
    if n < 0 { panic("n must be non-negative") }
    a, b := 0, 1
    out := make([]int, 0, n)
    for i := 0; i < n; i++ {
        out = append(out, a)
        a, b = b, a+b
    }
    return out
}
```

Document expectations
- Use docstrings or comments above exports
- Validate inputs and specify error behavior
- Include time/space complexity where relevant
- Provide small, copy-pasteable examples