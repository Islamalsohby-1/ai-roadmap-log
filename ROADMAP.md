# Python, Algorithms & AI Learning Roadmap

A structured path from Python fundamentals to competitive programming and, ultimately, machine learning research. This document is the reference for the daily progress log in this repository.

> **Guiding principle:** being good at Python is not the same as being good at programming. The goal is to receive an unfamiliar problem, analyze it, derive a solution, prove it works, and implement it efficiently. Everything else (libraries, frameworks, ML tooling) becomes easier on top of that foundation.

---

## Table of Contents

1. [Overview](#overview)
2. [Progress Tracker](#progress-tracker)
3. [Part 1: Python Fundamentals](#part-1-python-fundamentals)
4. [Part 2: Competitive Programming and Problem Solving](#part-2-competitive-programming-and-problem-solving)
5. [Part 3: Python for Competitive Programming](#part-3-python-for-competitive-programming)
6. [Part 4: Problem-Solving Patterns](#part-4-problem-solving-patterns)
7. [Part 5: Packages and Libraries](#part-5-packages-and-libraries)
8. [Part 6: Learning Order](#part-6-learning-order)
9. [Part 7: Where to Practice](#part-7-where-to-practice)
10. [Long-Term Direction](#long-term-direction)
11. [Daily Log Template](#daily-log-template)

---

## Overview

### Time allocation (first phase)

| Focus area | Share |
| --- | :---: |
| Competitive programming and algorithms | 45% |
| Python programming | 30% |
| Mathematics | 20% |
| Libraries and packages | 5% |

### Priorities

| Part | Topic | Priority |
| --- | --- | --- |
| 1 | Python fundamentals | Very high |
| 2 | Competitive programming and problem solving | Highest (main focus) |
| 3 | Python for competitive programming | High |
| 4 | Problem-solving patterns | High |
| 5 | Packages and libraries | After foundations |

---

## Progress Tracker

Tick items as they are completed. Time estimates are approximate; understanding matters more than speed.

### Stage 1: Python Fundamentals (2-3 weeks)

- [ ] Syntax, variables and operators
- [ ] Conditions and loops
- [ ] Strings and collections
- [ ] Functions and recursion
- [ ] Exceptions, modules and files
- [ ] Basic OOP

### Stage 2: Problem-Solving Foundations (3-4 weeks)

- [ ] Mathematical reasoning
- [ ] Number theory and combinatorics
- [ ] Complexity analysis
- [ ] Brute force and optimization
- [ ] Sorting and searching
- [ ] Frequency counting and hashing

### Stage 3: Core Competitive Programming (4-6 weeks)

- [ ] Two pointers and sliding windows
- [ ] Prefix sums and difference arrays
- [ ] Greedy algorithms
- [ ] Binary search
- [ ] Stacks and queues
- [ ] Bit manipulation
- [ ] Recursion and backtracking

### Stage 4: Intermediate Algorithms (6-8 weeks)

- [ ] Trees and heaps
- [ ] Graph algorithms
- [ ] Dynamic programming
- [ ] Disjoint Set Union
- [ ] Advanced searching and sorting
- [ ] String algorithms

### Stage 5: Advanced Competitive Programming (ongoing)

- [ ] Segment trees and Fenwick trees
- [ ] Advanced graph algorithms
- [ ] Advanced DP
- [ ] Tries and string matching
- [ ] Advanced optimization techniques
- [ ] Contest strategy

### Stage 6: Python Ecosystem (parallel / after foundations)

- [ ] pip, venv and Git
- [ ] NumPy and Matplotlib
- [ ] Pandas and SciPy
- [ ] Scikit-learn
- [ ] PyTorch
- [ ] APIs, FastAPI and databases

**Total: 0 / 37 completed**

---

## Part 1: Python Fundamentals

**Priority: very high.** These concepts come before serious algorithmic problem solving.

### 1. Syntax and basic programming

- Variables and constants, data types, type conversion and casting
- Input and output, comments
- Operators: arithmetic, comparison, logical, assignment, bitwise, membership, identity
- Operator precedence, expressions and statements
- String formatting (f-strings)

### 2. Conditional statements

- `if`, `elif`, `else`
- Nested and multiple conditions
- Boolean expressions, truthy and falsy values
- Conditional expressions (ternary operator)

### 3. Loops and iteration

- `for` and `while` loops, `range()`, nested loops
- `break`, `continue`, `pass`, loop control
- Iterating over strings and collections
- Loop invariants (important for algorithms)
- Infinite loops
- Time complexity of nested loops

### 4. Data structures in Python

One of the most important sections.

**Strings**
- Indexing, slicing, concatenation, immutability, methods
- Character encoding basics (ASCII, Unicode)
- Character frequency counting, comparison
- Palindromes, substrings and subsequences, manipulation

**Lists**
- Creating, indexing, slicing, updating
- Adding and removing elements, list methods
- Nested lists, copying, comprehensions
- 2D lists and matrices
- Sorting and searching

**Tuples**
- Creating, indexing, slicing, immutability
- Unpacking, returning multiple values
- Using tuples as dictionary keys

**Sets**
- Creating, adding and removing elements
- Union, intersection, difference, symmetric difference
- Subsets, supersets, disjoint sets
- Set comprehensions, membership testing, duplicate elimination

**Dictionaries**
- Key-value pairs, adding, updating and removing elements
- Dictionary methods, iterating over keys and values
- Comprehensions, frequency counting, nested dictionaries
- Hashing concepts and lookup complexity

### 5. Functions

- Defining and calling functions
- Positional, keyword and default arguments
- Return statements, multiple return values
- Local and global scope, variable lifetime
- Recursion, lambda functions, higher-order functions
- `map()`, `filter()`, `zip()`, `enumerate()`, `any()`, `all()`

### 6. Advanced Python fundamentals

- List, set and dictionary comprehensions
- Iterators and iterables, generators and `yield`, generator expressions
- Unpacking (`*` and `**`)
- Exception handling: `try`, `except`, `finally`, `raise`
- Modules, imports, packages, virtual environments
- Python memory model, mutable vs immutable objects
- References and object identity, shallow vs deep copy
- Context managers (`with`)
- File handling and working with JSON
- Basic OOP: classes and objects, attributes and methods, constructors, inheritance, encapsulation, polymorphism, class and static methods

> A deep mastery of OOP is not required before competitive programming, but the fundamentals should be understood.

---

## Part 2: Competitive Programming and Problem Solving

**Main priority.** This is where the ability to solve problems, rather than simply write code, is developed.

### 1. Mathematical foundations

**Priority: extremely high.** These concepts appear constantly in competitive programming.

| Topic | Concepts to master |
| --- | --- |
| Arithmetic | Operations, remainders, integer division |
| Number theory | Prime numbers, divisibility, GCD, LCM |
| Prime factorization | Factors, divisors, sieve |
| Modular arithmetic | Modulo, modular addition and multiplication |
| Powers | Exponents, logarithms, powers of 2 and 10 |
| Factorials | Factorial properties, trailing zeros |
| Number systems | Binary, decimal, hexadecimal, octal |
| Parity | Even/odd properties |
| Counting | Addition and multiplication principles |
| Combinatorics | Permutations, combinations, binomial coefficients |
| Sequences | Arithmetic and geometric progressions |
| Mathematical induction | Proofs and recursive reasoning |
| Probability | Basic probability and counting |

**Mathematical reasoning skills:** recognizing patterns, proving statements, finding counterexamples, deriving formulas, establishing necessary and sufficient conditions, working with inequalities, understanding constraints.

### 2. Algorithmic thinking

Arguably more important than knowing Python syntax.

- Problem decomposition, identifying inputs and outputs
- Understanding constraints, recognizing edge cases
- Brute-force solutions and optimizing them
- Pattern recognition, mathematical observations
- Greedy reasoning, invariants, state representation
- Simulation, constructive algorithms
- Correctness proofs, algorithm design
- Choosing appropriate data structures

**Questions to ask on every problem**

1. What exactly is the problem asking?
2. What information do I have?
3. What are the constraints?
4. Can I solve it manually for small examples?
5. Can I derive a mathematical observation?
6. What is the simplest possible algorithm?
7. Can I optimize it?
8. Does it handle edge cases?

### 3. Complexity analysis

**Essential.** It explains why one solution passes and another gets Time Limit Exceeded (TLE).

- Time and space complexity
- Big O, Big Omega, Big Theta notation
- Best, average and worst cases
- Complexity of loops, nested loops and recursive functions
- Recurrence relations, logarithmic complexity
- Amortized analysis
- Complexity of Python operations

| Complexity | Example |
| --- | --- |
| `O(1)` | Dictionary lookup (average) |
| `O(log n)` | Binary search |
| `O(n)` | Linear traversal |
| `O(n log n)` | Merge sort |
| `O(n^2)` | Nested loops |
| `O(n^3)` | Three nested loops |
| `O(2^n)` | Generating all subsets |
| `O(n!)` | Generating all permutations |

### 4. Data structures and algorithms

The heart of competitive programming.

**Level 1: Fundamental data structures**
Arrays, dynamic arrays, strings, matrices, hash tables, sets, dictionaries, stacks, queues, deques, linked lists.

**Level 2: Searching and sorting**
Linear search, binary search, selection sort, bubble sort, insertion sort, merge sort, quick sort, counting sort, radix sort, custom sorting, sorting with multiple criteria, binary search on the answer.

**Level 3: Fundamental algorithms**
Two pointers, sliding window, prefix sums, difference arrays, frequency counting and maps, Kadane's algorithm, greedy algorithms, interval problems, sweep line basics, bit manipulation, bitmasking, coordinate compression.

**Level 4: Recursion and backtracking**
Recursion fundamentals, recursion trees, base cases, recursive state, backtracking, generating permutations, combinations and subsets, constraint satisfaction, pruning, branch and bound basics.

**Level 5: Trees and graphs**

*Trees:* terminology, binary trees, binary search trees, traversals (preorder, inorder, postorder, level-order), height and depth, binary heaps, priority queues, segment trees, Fenwick trees (BIT), lowest common ancestor.

*Graphs:* representations (adjacency list and matrix), directed/undirected, weighted/unweighted, connected components, BFS, DFS, cycle detection, topological sorting, shortest paths (Dijkstra, Bellman-Ford, Floyd-Warshall), minimum spanning trees (Kruskal, Prim), Disjoint Set Union (DSU), strongly connected components.

**Level 6: Dynamic programming**
One of the most important and challenging topics.

Overlapping subproblems, optimal substructure, memoization, tabulation, state definition, transition equations, base cases, 1D and 2D DP, knapsack, coin change, longest common subsequence, longest increasing subsequence, grid DP, subset sum, bitmask DP, tree DP, DP optimization techniques.

**Level 7: Advanced algorithms**
Monotonic stacks and queues, sparse tables, lazy propagation, heavy-light decomposition, centroid decomposition, trie, KMP, Z-function, Rabin-Karp, suffix arrays, network flow, maximum bipartite matching, convex hull trick, divide and conquer optimization, digit DP, meet in the middle.

> Not all of these are needed immediately. Some are advanced competitive programming topics.

---

## Part 3: Python for Competitive Programming

Knowing algorithms is not enough; they must be implemented efficiently in Python.

| Python feature | Why it matters |
| --- | --- |
| `input()` | Reading input |
| `sys.stdin.readline` | Fast input |
| `sys.stdin.buffer` | Faster input for large data |
| `print()` | Output |
| `map()` | Converting input values |
| `split()` | Parsing input |
| `range()` | Iteration |
| `enumerate()` | Indexed iteration |
| `zip()` | Parallel iteration |
| `sorted()` | Sorting |
| `.sort()` | In-place sorting |
| `set()` | Fast membership testing |
| `dict` | Frequency maps and hashing |
| `collections.Counter` | Frequency counting |
| `collections.defaultdict` | Automatic dictionary initialization |
| `collections.deque` | Efficient queues |
| `heapq` | Priority queues |
| `bisect` | Binary search |
| `itertools` | Combinations and permutations |
| `math` | Mathematical operations |
| `functools.lru_cache` | Memoization |
| `sys.setrecursionlimit()` | Recursion depth management |

**Additional concepts**

- Fast input/output
- Integer precision and Python's arbitrary-precision integers
- Memory consumption, avoiding unnecessary copies
- Avoiding expensive nested operations, understanding the cost of list operations
- Choosing between lists, sets and dictionaries
- Iterative vs recursive implementations
- Writing clean, concise solutions
- Debugging runtime errors and wrong answers

> **Tip:** learn the standard library before searching for external packages. Most competitive programming problems can be solved with built-in functionality.

---

## Part 4: Problem-Solving Patterns

The key skill is recognizing the pattern from the problem statement and constraints.

| Pattern | Typical application |
| --- | --- |
| Frequency counting | Occurrences of elements |
| Prefix sums | Range sum queries |
| Two pointers | Pair and subarray problems |
| Sliding window | Contiguous subarrays |
| Binary search | Searching sorted spaces |
| Greedy | Local optimal decisions |
| Backtracking | Exploring possibilities |
| BFS | Shortest paths in unweighted graphs |
| DFS | Traversal and connectivity |
| Dynamic programming | Optimization and counting |
| Bit manipulation | Binary operations and subsets |
| Hashing | Fast lookups |
| Monotonic stack | Next greater/smaller elements |
| Difference arrays | Range updates |
| Meet in the middle | Reducing exponential search |

---

## Part 5: Packages and Libraries

Start after building foundations.

**Terminology**

- **Standard library:** ships with Python (`math`, `random`, `collections`).
- **External package:** installed separately, usually with `pip`.
- **Library:** functionality you call from your own programs.
- **Framework:** provides a structure for building applications (for example, Django).

### 1. Essential Python ecosystem

| Tool | Purpose |
| --- | --- |
| `pip` | Installing, updating and managing packages |
| `venv` | Isolated environments per project |
| Git and GitHub | Version control, collaboration, project management |
| Jupyter Notebook | Interactive programming and data analysis |
| `pytest` | Testing code and identifying bugs |

Also learn: `requirements.txt`, `pyproject.toml`, the import system, documentation, debugging tools, unit testing, logging.

### 2. Mathematics and scientific computing

*Particularly important for AI, ML and research.*

| Library | Focus |
| --- | --- |
| NumPy | N-dimensional arrays, broadcasting, vectorization, linear algebra, random numbers |
| SciPy | Optimization, integration, statistics, signal processing |
| SymPy | Symbolic algebra, differentiation, integration, limits, equation solving |
| Matplotlib | 2D plots, graphs, mathematical visualization, scientific figures |
| Pandas | DataFrames, cleaning, filtering, manipulation, CSV and Excel |

### 3. Data science and visualization

After NumPy and Pandas: Seaborn, Plotly, Polars, OpenPyXL, BeautifulSoup, Requests.

Topics: data acquisition, cleaning, transformation, exploratory data analysis, visualization, statistical analysis, working with APIs, web scraping.

### 4. Artificial intelligence and machine learning

| Library | Focus |
| --- | --- |
| Scikit-learn | Classification, regression, clustering, evaluation, feature engineering, pipelines |
| PyTorch | Tensors, autograd, neural networks, deep learning, GPU computing, training |
| TensorFlow | Neural networks, model building, training, deployment |
| Hugging Face Transformers | Transformers, LLMs, NLP, pretrained models, fine-tuning |

Other important libraries: XGBoost, LightGBM, OpenCV, spaCy, NLTK, Librosa, Torchaudio, Diffusers.

### 5. Backend and software development

| Package / framework | What to learn |
| --- | --- |
| Flask | Lightweight web applications |
| Django | Full web development |
| FastAPI | APIs and backend services |
| SQLAlchemy | Database interaction |
| Pydantic | Data validation |
| Requests | HTTP requests |
| Pytest | Automated testing |
| Celery | Background tasks |
| Socket.IO | Real-time communication |

Also learn: SQL, database design, REST APIs, HTTP, authentication, networking fundamentals, deployment, Docker, Linux.

---

## Part 6: Learning Order

Learn in sequence; learning everything at once is counterproductive. The checklist for each stage is in the [Progress Tracker](#progress-tracker).

| Stage | Focus | Duration |
| --- | --- | --- |
| 1 | Python fundamentals | 2-3 weeks |
| 2 | Problem-solving foundations | 3-4 weeks |
| 3 | Core competitive programming | 4-6 weeks |
| 4 | Intermediate algorithms | 6-8 weeks |
| 5 | Advanced competitive programming | Ongoing |
| 6 | Python ecosystem | Parallel / after foundations |

---

## Part 7: Where to Practice

| Platform | Best for |
| --- | --- |
| [CSES Problem Set](https://cses.fi/problemset/) | Structured progression through math, sorting, searching, graphs and DP |
| [Codeforces](https://codeforces.com/) | Contests, implementation, mathematical reasoning, algorithmic thinking |
| [AtCoder](https://atcoder.jp/) | Structured contests and progressive algorithm learning |
| [LeetCode](https://leetcode.com/) | Data structures, algorithms, interview-style problems |
| [HackerRank](https://www.hackerrank.com/) | Python syntax, fundamentals and SQL |

---

## Long-Term Direction

1. Become excellent at programming fundamentals.
2. Develop strong algorithmic thinking and competitive programming skills.
3. Master data structures and algorithms.
4. Learn C++ alongside Python for competitive programming, especially when targeting ECPC and ICPC.
5. Learn NumPy, SciPy, Pandas and Matplotlib.
6. Study linear algebra, probability, statistics and calculus.
7. Move into machine learning and deep learning with PyTorch.
8. Build research-oriented AI projects.

**Avoid** jumping into TensorFlow, PyTorch, LangChain or dozens of libraries before understanding the mathematics and programming underneath them.

---

## Daily Log Template

Copy this block for each entry in the log.

```markdown
### YYYY-MM-DD

- **Stage / topic:**
- **Time spent:**
- **What I learned:**
- **Problems solved:** (platform, problem name, link)
- **Difficulties / mistakes:**
- **Next steps:**
```
