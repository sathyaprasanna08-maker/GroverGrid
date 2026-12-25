# GroverGrid: Grover's Search and Mini-Sudoku (Qiskit)

Simulates Grover's algorithm for (1) finding the state `1011` among 16 states and (2) solving a 2x2 binary Mini-Sudoku.

| Experiment | Best iterations | Ideal success | With 2% CX noise |
|---|---|---|---|
| Search | 3 | 96.16% | 27.58% |
| Mini-Sudoku | 2 | 94.52% | 28.85% |

Noisy values come from a separate 20,000-shot comparison (ideal there: 96.21% and 94.55%).

## How to run
1. Open `GroverGrid.ipynb` in Google Colab (File > Open notebook > GitHub, or upload it).
2. Choose Runtime > Run all. The first cell installs the libraries.
3. The last cell prints a temporary Colab link to the web page. It works only for your own active session.

Tested versions: Python 3.13.18, Qiskit 2.6.3, Qiskit Aer 0.18.4.

## Limitations
Simulator only; noise is applied to CX gates only; 16 states shows no practical speedup. The web page's results are entered from earlier runs.

## Acknowledgements
- 1M1B Quantum Computing Virtual Internship
- Quantum Computing Projects Handbook, Project 17
- Qiskit, Qiskit Aer, Google Colab, NumPy, Matplotlib, pandas, Chart.js
- ChatGPT and Claude (AI assistance, including error fixing and documentation)

Author: Sathya Prasanna R, Easwari Engineering College
