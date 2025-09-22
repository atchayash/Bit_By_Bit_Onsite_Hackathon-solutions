# Bit-by-Bit: Side-Channel Attack Solutions

This repository contains our solutions and supporting files for the **Bit-by-Bit: The Side Channel Hackathon (Sept 2025)**.  
It includes solutions to all three challenges, datasets of traces, trained models, and reports.

---

## 📂 Repository Contents

### 🔹 Challenge 1 (RSA Key Recovery via SCA)
- **`Sol_1_final.pdf`** – Final solution write-up for Challenge 1.  
- **`Solution_onsite_1.ipynb`** – Jupyter notebook with all experimental trials for Problem 1; includes the final working solution at the end.

### 🔹 Challenge 2 (DLSCA on AES with Cloud-Collected Traces)
- **`PROBLEM_2_REPORT.pdf`** – Methodology, justification, and results for Challenge 2.  
- **CSV Trace Files** (collected from the cloud and used in analysis):
  - `branches_traces.csv`  
  - `branches_traces_1.csv`  
  - `cache-misses_traces.csv`  
  - `counts_traces.csv`  
  - `cycles_traces.csv`  
  - `instructions_traces.csv`

### 🔹 Challenge 3 (Neural Network Key Recovery with Clone Device)
- **`solution_3_final.pdf`** – Final solution write-up for Challenge 3.  
- **`mlp_hw_sbox_model.h5`** – Trained neural network model (MLP classifier using HW(Sbox(P⊕K))).  
- **`key_ranking.npy`** – Numpy array containing the ranking of key byte candidates (0–255).  
- **`side_channel_report.txt`** – Report documenting the recovered key byte and methodology.

---

## 🧠 Methodology Summary
- **Challenge 1**: RSA side-channel attack using timing/power traces, key guessed via leakage analysis.  
- **Challenge 2**: Deep Learning Side-Channel Attack (DLSCA) on AES, analyzing cloud-collected traces for leakage patterns.  
- **Challenge 3**: Profiling-based attack using a clone device (Dataset B, 25k traces) to train a neural network, then applying the model to target device traces (Dataset A, 25 traces). The key was successfully recovered with **rank 1 (most likely)**.

---

