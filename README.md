
# NumPy

## Beginner exam study guide

These notebooks continue the first three lessons with small, runnable examples,
plain explanations, practice questions and answers. Study them in order. Each
notebook imports NumPy itself and can run independently from top to bottom.

| Order | Notebook | What to study |
|---|---|---|
| 01 | [Array creation](01_array_creation.ipynb) | `array`, `zeros`, `ones`, `identity`, `arange`, `linspace`, copying |
| 02 | [Array properties](02_properties.ipynb) | `shape`, `ndim`, `size`, `itemsize`, `dtype`, `astype` |
| 03 | [Lists and arrays](03_list_arrays.ipynb) | Existing memory and timing exploration; see the notes below |
| 04 | [Indexing, slicing and filtering](04_indexing_slicing_filtering.ipynb) | Select and update values; Boolean masks; views and copies |
| 05 | [Operations and statistics](05_operations_statistics.ipynb) | Arithmetic, scalar broadcasting, totals, means and axes |
| 06 | [Reshaping and combining](06_reshape_combine.ipynb) | `reshape`, transpose, `flatten`, `concatenate`, `split` |
| 07 | [Exam practice](07_exam_practice.ipynb) | Short answers, output prediction, coding and error correction, with solutions |

Lessons 01-03 retain your original code cells and now include beginner notes,
practice questions and answers, matching the teaching style of lessons 04-07.
The exercises focus on basic 1D and 2D arrays; lesson 02 also explains the original
small 3D example. No advanced linear algebra or calculus is required.
All lessons live in this folder, so there are no additional lesson folders to set up.

### How to run

Open a terminal in this project folder. Use a Python installation available on
your computer (`python` below; some Windows installations use `py` instead).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install jupyterlab ipykernel
.\.venv\Scripts\python.exe -m jupyterlab
```

In JupyterLab, open a notebook and choose **Run > Run All Cells**. To practise,
run individual cells with **Shift+Enter**, predict each output first, and attempt
the exercises before reading their solutions. Use **Restart Kernel and Run All
Cells** when checking that a notebook works from a clean start.

Alternatively, open this folder in VS Code with the Python and Jupyter extensions,
open an `.ipynb` file and select the `.venv` Python interpreter as the kernel.
`requirements.txt` contains the NumPy dependency; JupyterLab and ipykernel are
installed separately above as tools for opening and running the notebooks.

### A short revision plan

- **Day 1:** Review 01-03, then study 04. Practise indexing without looking at answers.
- **Day 2:** Study 05 and 06. Pay special attention to row/column axes and reshape sizes.
- **Day 3 or the final revision session:** Attempt 07 in about 30-40 minutes,
  check the solutions, then repeat the questions you missed.

Adjust this to your available days and your teacher's syllabus. If time is short,
prioritize indexing, arithmetic, array properties, reshape and basic statistics.

### Notes when revising the original examples

These clarifications also appear beside the examples in lessons 01-03.

- In lesson 01, `np.linspace(10, 20, 10)` means **start, stop, number of values**.
  Its third argument is not a middle value or a step size. It includes both endpoints
  by default; `arange` excludes its stop value.
- Lesson 03 uses `range`, which stores a compact range description, rather than
  an actual Python list. Its `getsizeof` calculation is an illustration, not a
  measurement of a complete list's memory usage. For an array, `arr.nbytes` or
  `arr.itemsize * arr.size` gives the element data buffer size, excluding object overhead.
- Lesson 03 times creation of Python pairs versus NumPy addition. Those are
  different tasks, so the timings do not provide a fair speed comparison.
  For equivalent addition, compare `[x + y for x, y in zip(xs, ys)]` with
  `a + b`, using the same values; timings still depend on the machine and setup.
- Default integer dtype and item size can depend on the NumPy version and platform.
  Check `arr.dtype` on your system rather than memorizing the `int64` output below.

The introduction below is retained for reference; its list of applications is
background information, not additional topics to learn for these lessons.

## Introduction to NumPy

NumPy (Numerical Python) is a fundamental Python library used for numerical and scientific computing. It is implemented primarily in C, with some components written in other languages, and provides high-level mathematical functions.

NumPy overcomes the performance limitations of regular Python loops by using efficient multidimensional arrays and functions that operate directly on entire arrays.

With NumPy, many algorithms can be expressed as operations on arrays rather than using explicit Python loops. This makes numerical computations faster, more efficient, and easier to write.

## Why NumPy?

- **Speed:** Performs numerical operations faster than regular Python loops in many cases.
- **Multidimensional Arrays:** Provides powerful arrays for storing and manipulating data.
- **Mathematical Functions:** Offers built-in functions for mathematical operations.
- **Memory Efficiency:** Stores numerical data efficiently.
- **Vectorization:** Allows operations on entire arrays without writing explicit loops.

## Applications and Features of NumPy

1. **N-dimensional Array:** Provides a powerful N-dimensional array object called `ndarray`.
2. **Mathematical Functions:** Provides a wide range of mathematical and statistical functions.
3. **Integration:** Provides tools to integrate code written in C, C++, and Fortran.
4. **Linear Algebra:** Supports matrix operations and linear algebra.
5. **Fourier Transform:** Provides functions for Fourier transformations.
6. **Random Number Generation:** Provides tools for generating random numbers.

## NumPy's Main Data Structure

NumPy mainly uses the `ndarray` (N-dimensional array) data structure to store and manipulate data efficiently.

### Characteristics of NumPy ndarray

1. **Homogeneous:** All elements generally have the same data type (`dtype`).
2. **Data Types:** Supports integers, floating-point numbers, complex numbers, Boolean values, strings, and other data types.
3. **Fixed Item Size:** Each element in an array has a fixed memory size determined by its data type.
4. **Multidimensional:** Supports 1D, 2D, 3D, and higher-dimensional arrays.
5. **Efficient:** Provides fast mathematical and numerical operations.

### Example

```python
import numpy as np

arr = np.array([10, 20, 30, 40])

print(arr)
print(arr.ndim)   # Number of dimensions
print(arr.shape)  # Shape of array
print(arr.dtype)  # Data type of elements
```

**Output:**
```text
[10 20 30 40]
1
(4,)
int64
```




## NumPy Array vs Python List

| Feature | Python List | NumPy Array |
|---|---|---|
| Data Type | Heterogeneous | Homogeneous |
| Dimensions | Nested lists | N-dimensional |
| Memory | More memory usage | Memory efficient |
| Speed | Slower for numerical operations | Faster for numerical operations |
| Mathematical Operations | Requires loops | Supports vectorization |
| Broadcasting | Not directly supported | Supported |

### Example

**Python List**
```python
a = [1, 2, 3]
b = [4, 5, 6]

print(a + b)  # Concatenation
```
Output: `[1, 2, 3, 4, 5, 6]`

**NumPy Array**
```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(a + b)  # Element-wise addition
```
Output: `[5 7 9]`

### Conclusion
- Python lists are flexible and support different data types.
- NumPy arrays generally store elements of the same data type.
- NumPy arrays are optimized for numerical computations.
- NumPy supports vectorization and broadcasting.

