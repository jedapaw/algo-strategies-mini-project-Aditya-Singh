# Design and Analysis of Algorithms Lab - Assignment 2

This project, for the "Design and Analysis of Algorithms Lab" (ENCA351), explores the application of four core algorithmic strategies to solve real-world problems.

## 🚀 Overview

The goal is to implement, profile, and analyze solutions for four distinct scenarios, each mapping to a specific algorithmic technique:

1.  **Greedy:** Scheduling TV Commercials
2.  **Dynamic Programming:** 0/1 Knapsack for Budget Planning
3.  **Backtracking:** Sudoku Solver
4.  **Brute-Force:** Naive Password Cracker

The complete implementation, along with detailed profiling (time and memory), plots, and analysis, can be found in the `algo_strategies_notebook.ipynb` file.

## Problems Implemented: Summary Table

This table provides a high-level comparison of the implemented algorithms, as required by the assignment.

| Problem | Strategy | Time Complexity | Domain | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **TV Commercial Scheduling** | Greedy | $O(N \log N + N \times M)$ | Media & Advertisement | Schedule ads to maximize revenue before deadline. (N=ads, M=max deadline) |
| **Knapsack** | Dynamic Programming | $O(N \times W)$ | Budget Planning | Maximize value without exceeding budget. (N=items, W=budget) |
| **Sudoku Solver** | Backtracking | $O(9^m)$ | Gaming | Fill grid under constraint satisfaction. (m=empty cells) |
| **Password Cracking** | Brute-Force | $O(C^L)$ | Cybersecurity | Try all combinations to guess password. (C=charset size, L=length) |

*For detailed insights on observed vs. theoretical performance, please see the final section of the `algo_strategies_notebook.ipynb` notebook.*

## 🔧 How to Run

Follow these steps to set up the environment and run the notebook.

### 1. Setup

**Clone the repository:**

```bash
git clone https://github.com/your-username/algo-strategies-mini-project-yourname.git
cd algo-strategies-mini-project-yourname
```

**Create and activate a virtual environment:**

```bash
# Create the environment
python3 -m venv .venv

# Activate the environment
# On macOS/Linux:
source .venv/bin/activate

# On Windows:
.\.venv\Scripts\activate
```

**Install requirements:**

The required packages are listed in `requirements.txt`.

```bash
pip install -r requirements.txt
```

### 2. Execution

1.  With your virtual environment active, start the Jupyter Notebook server:
    ```bash
    jupyter notebook
    ```
2.  Open the `algo_strategies_notebook.ipynb` file in your browser.
3.  You can run all cells to see the output, plots, and analysis for each problem.

## 📚 Citations and Resources

This project was completed by consulting the following support resources as recommended by the assignment:

* CLRS - Introduction to Algorithms
* Python `time` and `memory_profiler` official documentation
* `matplotlib` and `memory_profiler` tutorials
