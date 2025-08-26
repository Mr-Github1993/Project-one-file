"""
project-onefile
---------------

A fully self-contained Python project in ONE file.

Includes:
- Project metadata (acts as README)
- Core logic
- CLI interface
- Built-in test
- MIT License (as string)
"""

__version__ = "0.1.0"
__license__ = "MIT"
__author__ = "YOUR NAME"

# =========================
# Core Logic
# =========================
def add(a: int, b: int) -> int:
    """Return the sum of two integers."""
    return a + b


# =========================
# CLI
# =========================
import argparse

def main():
    parser = argparse.ArgumentParser(description="project-onefile: simple calculator")
    parser.add_argument("a", type=int, help="First number")
    parser.add_argument("b", type=int, help="Second number")
    args = parser.parse_args()
    print(f"Result: {add(args.a, args.b)}")

if __name__ == "__main__":
    main()


# =========================
# Test (can run with pytest)
# =========================
def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
    assert add(0, 0) == 0


# =========================
# MIT License (string only)
# =========================
__license_text__ = """
MIT License

Copyright (c) 2025 YOUR NAME

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

[Full MIT license text]
"""
