# Usage

This repository is an index. Use it to find existing implementations of programming exercises in your preferred language.

Find a solution
1. Open `README.md`
2. Navigate to a category (e.g., Numbers, Classic Algorithms)
3. Click a problem (e.g., "Fibonacci Sequence")
4. Choose a language link that matches your need

Search quickly
- In GitHub UI: press `/` and type a problem name (e.g., "Sieve of Eratosthenes")
- Locally after cloning:
  - List all occurrences of a problem title:
    ```bash
    grep -n "Fibonacci Sequence" README.md
    ```
  - Search for a language tag next to a problem:
    ```bash
    grep -n "(Python)" README.md | head
    ```

Evaluate a linked solution
- Check repo activity (stars, last commit date)
- Read README and license of the linked project
- Run the project’s tests or sample commands (if provided)

Examples
- Find Python implementations for prime factorization:
  ```bash
  grep -n "Prime Factorization" README.md -n
  # Then click Python links from the matching section
  ```
- Bookmark multiple language variants for one problem to compare approaches

Questions and support
- File issues or PRs here only for fixes to links or formatting
- For code problems in a linked solution, open issues in that solution’s repository