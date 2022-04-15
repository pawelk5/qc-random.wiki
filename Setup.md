# Setup
## Dependencies
* Python >= 3.9.7, [Getting started with Python](https://www.python.org/about/gettingstarted/)
* Qiskit >= 0.36.0, [Qiskit page](https://qiskit.org)

## Initial configuration
In order to use IMBQ devices you need to execute this line in Python on your device
`IBMQ.save_account('YOUR TOKEN')`. 

You can get the token at [Quantum Computing IBM](https://quantum-computing.ibm.com/)

Without the token, qcrandom will use local simulator (qasm_simulator).
## Importing library
To use this library you need to copy qclibrary.py to your project directory and then simply use `import qcrandom` in your source file to import it.