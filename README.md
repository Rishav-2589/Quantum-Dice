# Quantum Dice

A 3-qubit random number generator (0 to 7) built with Qiskit, made for the IBM Quantum Computing Virtual Internship.

## How it works
1. Apply a Hadamard gate to 3 qubits
2. Measure all qubits
3. Repeat 8000 times and plot the counts

## Run it
```
pip install qiskit matplotlib
```
Then open `Quantum_Dice.ipynb` in Jupyter or Google Colab and run all cells.

## Results
![Bar chart](results.png)

## Limitation
It runs on a simulator, which only imitates quantum randomness.

## Acknowledgement
Based on Project 2 of the internship handbook. AI tools (Claude, Gemini) helped with explanations, code and slides.
