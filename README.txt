QUANTUM KERNEL SVC FOR CREDIT CARD FRAUD DETECTION
==================================================

Final project, Cloud Computing Lab (Mississippi State University)
Author: Claire Venable
Co-author: Sthefanie Passo


OVERVIEW
--------
This project compares a tuned classical RBF Support Vector Classifier with a
Quantum Support Vector Classifier (QSVC, fidelity quantum kernel) on the
Kaggle simulated credit card fraud dataset. The quantum kernel is also
evaluated on four testbeds: an exact noiseless simulator, a noiseless sampled
simulator, a noisy simulator (FakeFez), and the real IBM quantum computer
ibm_fez.


CONTENTS (folder "Final Project")
---------------------------------
qsvc_fraud_notebook_v2.ipynb
    Main benchmark: classical SVC vs. QSVC (Z and ZZ feature maps) at 4, 6 and
    8 qubits, tuned by 5-fold cross-validation on training data only. Exact
    noiseless simulation. The ZZ feature map uses Qiskit's default (full)
    entanglement.

qsvc_testbeds_notebook.ipynb
    Testbeds: the same quantum kernel on four backends (exact, sampled,
    FakeFez noisy simulator, real ibm_fez). Reports classification metrics,
    kernel error, wall time and QPU time. The ZZ feature map uses linear
    entanglement (shorter circuits for the hardware).

results.csv, tuning_log.csv
    Benchmark results per random subsample and the cross-validation log.

runs_log.csv
    Every testbed run (settings, metrics, times).

hardware_run_*.json
    IBM job IDs, QPU seconds and wall time for the real-hardware run.

kcache_*.npz
    Cached kernel matrices, so the testbed notebook can be rerun without
    resubmitting hardware jobs.

*.png
    Figures saved by the notebooks.

Venable_Computing_Lab_Final_Project.pdf
    Final presentation slides.


DATA
----
Download fraudTrain.csv and fraudTest.csv from Kaggle:
https://www.kaggle.com/datasets/kartik2112/fraud-detection

Place both files in the same folder as the notebooks (they are not included
in this repository because of their size).


HOW TO RUN
----------
1. Create an environment and install the requirements:
       pip install -r requirements.txt
2. Open qsvc_fraud_notebook_v2.ipynb and run all cells (exact simulation, no
   IBM account needed).
3. Open qsvc_testbeds_notebook.ipynb.
   - Without IBM access, set RUN_HARDWARE = False in the settings cell. The
     simulator experiments (A and C) still run.
   - With IBM access, save your API key in a file named ibm_api_key.txt next
     to the notebook (never paste it into a cell or upload it) and set
     RUN_HARDWARE = True.


MAIN RESULTS
------------
Balanced subsets, 200 train / 200 test transactions, mean over 3 random
subsamples. F1 score:

  Qubits   Classical SVC   QSVC ZZ      QSVC ZZ     QSVC Z
           (RBF)           default      tuned       tuned
  ------   -------------   ---------    --------    ------
    4         0.877          0.737        0.884      0.859
    6         0.834          0.608        0.843      0.831
    8         0.815          0.620        0.794      0.830

Quantum kernel error versus the exact kernel (10 train / 10 test
transactions, 145 circuits, 1024 shots):

  Testbed                       Mean absolute kernel error
  ---------------------------   --------------------------
  Noiseless, sampled                      0.013
  Noisy simulator (FakeFez)               0.035
  Real hardware (ibm_fez)                 0.115

A tuned quantum kernel is comparable to the classical baseline at 4 and 6
qubits, an untuned default kernel is much worse, and no quantum advantage was
observed. The hardware experiment is small (a single run), so the kernel
comparison is more meaningful than its classification metrics. See the paper
for details and limitations.
