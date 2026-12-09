# Rod Cutting Algorithm Analysis

## Overview

A C++ academic project that implements and compares Greedy and Dynamic Programming approaches to solving the Rod Cutting Problem.

The project focuses on revenue optimization, algorithm design, computational complexity, and execution time measurement.

## Problem Statement

Given a rod of length `n` and a price associated with each possible piece length, the objective is to determine the maximum revenue obtainable by cutting the rod into smaller pieces.

## Implemented Algorithms

### Greedy Algorithm

The greedy approach selects the available piece with the highest individual price and repeats the process until the remaining rod length reaches zero.

Although this approach makes locally optimal decisions, it does not guarantee a globally optimal solution for every price configuration.

### Dynamic Programming

The dynamic programming approach uses a bottom-up strategy to calculate the maximum obtainable revenue for each possible rod length.

Previously calculated results are stored and reused to determine the optimal solution and avoid redundant computations.

## Key Features

- User-defined rod length.
- Custom price input for each possible piece length.
- Greedy algorithm implementation.
- Bottom-up dynamic programming implementation.
- Revenue optimization.
- Execution time measurement in microseconds.
- Comparison of algorithm results.

## Technologies Used

- C++
- C++ Standard Library
- Chrono Library
- Microsoft Visual Studio
- Greedy Algorithms
- Dynamic Programming

## Experimental Results

Both algorithms were tested using the same input data.

### Test Input

Rod length: 4

| Piece Length | Price |
|---|---:|
| 1 | 1 |
| 2 | 5 |
| 3 | 8 |
| 4 | 9 |

### Greedy Algorithm Output

The greedy algorithm selects the entire rod of length 4, resulting in a revenue of 9.

![Greedy Algorithm Output](greedy-output.png)

### Dynamic Programming Output

The dynamic programming algorithm achieves the optimal revenue of 10, corresponding to two pieces of length 2.

![Dynamic Programming Output](dynamic-programming-output.png)

### Performance Comparison

| Metric | Greedy | Dynamic Programming |
|---|---:|---:|
| Rod Length | 4 | 4 |
| Obtained Revenue | 9 | 10 |
| Recorded Execution Time | 0 µs | 7 µs |
| Optimal Result for This Input | No | Yes |
| Execution Status | Successful | Successful |

For the tested input, Dynamic Programming achieved approximately 11.11% higher revenue than the Greedy approach.

The recorded execution times represent individual runs on a small input and should not be considered a comprehensive performance benchmark. A recorded time of zero microseconds reflects measurement resolution rather than zero computational cost.

## Project Structure

```text
rod-cutting-algorithm-analysis/
├── greedy.cpp
├── dynamic_programming.cpp
├── greedy-output.png
├── dynamic-programming-output.png
├── .gitignore
└── README.md
```

## How to Run

Each implementation is a standalone C++ program and should be compiled separately.

### Greedy Algorithm

```bash
g++ greedy.cpp -o greedy
```

### Dynamic Programming

```bash
g++ dynamic_programming.cpp -o dynamic_programming
```

Run the generated executable and enter the rod length followed by the prices for each possible piece length.

Alternatively, each source file can be opened and executed separately using Microsoft Visual Studio.

### Sample Input

```text
4
1 5 8 9
```

## Skills Demonstrated

- Algorithm design and analysis
- Dynamic programming
- Greedy optimization
- Problem-solving
- Revenue optimization
- Computational complexity analysis
- Execution time measurement
- C++ programming

## Limitations

- The Greedy approach does not guarantee an optimal solution for all input configurations.
- Execution time depends on hardware, compiler settings, and input size.
- Additional test cases are required for comprehensive performance evaluation.
- Input validation is limited.

## Conclusion

The experimental results demonstrate the difference between locally optimal decisions and global optimization.

While the Greedy approach provides a straightforward solution, Dynamic Programming produces the optimal revenue for the tested Rod Cutting Problem.

## Project Purpose

This project was developed as part of an academic Analysis of Algorithms course to explore optimization techniques and evaluate different algorithmic approaches to solving computational problems.
