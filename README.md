# ⚡ Smart Grids Transient Stability & Fault Analysis Project

This folder contains my Smart Grids project, where I performed a complete transient stability study on a multi-machine system using MATLAB/Simulink and Y-Bus calculations.

## 📌 Course

- Course: Smart Grids  
- University: University of Science and Technology – Zewail City  
- Supervisor: Dr. Mohammed Morgan  
- Student: Phelopater Ramsis (202001171)  

---

## 🧾 Project Overview

The goal of this project was to analyze the transient stability of a two-generator power system connected to an infinite bus.  
The analysis includes:

- Building the **Ybus matrix** before, during, and after a fault  
- Performing **Kron reduction**  
- Using the **power angle equation** to compute electrical power during all stages  
- Implementing a full **MATLAB/Simulink transient stability model**  
- Studying generator angles (delta₁ and delta₂)  
- Plotting swing curves for both generators  
- Determining **critical clearing time (CCT)**  

All data, matrices, and results come directly from the model shown in the report.  
:contentReference[oaicite:0]{index=0}

---

## 🧮 Y-Bus Calculations

### 1️⃣ Y-Bus Before Fault  
Computed from all line and transformer data (page 2).  
The full numeric matrix is included in the report.

### 2️⃣ Kron Reduction (Pre-Fault)  
A reduced Ybus was computed to eliminate non-generator buses.

### 3️⃣ Y-Bus During the Fault  
Fault applied at Bus 4 (from diagram on page 2).  
A new Ybus was assembled reflecting the short-circuit.

### 4️⃣ Kron Reduction (Faulted System)  
The reduced system admittance used in the power-angle equation was computed.

### 5️⃣ Y-Bus After Fault  
After clearing the fault, the network returns to a new steady configuration.

All Ybus matrices (full and reduced) are shown in the images on page 2–3 of the report.  
:contentReference[oaicite:1]{index=1}

---

## 🔌 Power Angle Calculations

Using the reduced Y-bus admittances:

- Electrical output power of Generator 1  
- Electrical output power of Generator 2  
- Infinite bus power levels  

were computed **before**, **during**, and **after** the fault.

### Key Observations (Page 5):

- During the fault, **Pₑ of both generators drops sharply**  
- The infinite bus power increases  
- After clearing the fault, both generators show oscillations around their mechanical input powers  
- δ₁ and δ₂ (rotor angles) continue oscillating, showing post-fault dynamic behavior  

:contentReference[oaicite:2]{index=2}

---

## 🧩 Simulink Model

The full transient stability model is shown on page 4, including:

- Generator 1 block  
- Generator 2 block  
- Infinite bus  
- Mechanical input (Pm)  
- Electrical output (Pe)  
- Integrators to compute delta  
- Fault breaker logic  

The fault is applied at **t = 1 second**, and cleared at **1 + 3/60 seconds** (i.e., at 1.05 s).  
:contentReference[oaicite:3]{index=3}

---

## 📊 Swing Curves

The report includes the following plots (page 4–5):

### ✔️ Generator 1 Swing Curve  
### ✔️ Generator 2 Swing Curve  
### ✔️ Infinite Bus Power Variation  
### ✔️ Delta₁ and Delta₂ Time Responses  

Key insight (Page 5):

- During the fault, both generator powers fall below mechanical input  
- After fault clearing, oscillations appear as the system tries to regain synchronism  

:contentReference[oaicite:4]{index=4}

---

## ⏱️ Critical Clearing Time (CCT)

The final section of the report shows CCT analysis:

- Swing curves for different clearing times (page 6)  
- δ₁ increases without bound when clearing time is too long  
- **System becomes unstable at clearing time > 14 cycles**  
- This means the generator loses synchronism if fault clearing exceeds the CCT  

Quote from page 6:  
“Delta 1 is increasing to infinity which means the system is unstable. This resulted at clearing time after 14 cycles.”  
:contentReference[oaicite:5]{index=5}

---

## 🧠 Final Conclusion

- The system is **stable** if the fault is cleared in less than **14 cycles**  
- If cleared later, the rotor angle δ₁ diverges and generator 1 loses synchronism  
- Y-bus and Kron reduction provide the electrical parameters needed for power-angle equations  
- Simulink validates the analytical results by showing identical oscillation patterns  
- The project demonstrates fundamental smart grid concepts: transient stability, fault impact, and CCT analysis  

---

## 🗂️ Files in This Folder

- `Smart grids project.pdf` — full project report with Ybus matrices, Simulink diagrams, and swing curves  
- `SmartGrids.zip` — model files and scripts (if included)  
- `README.md` — this summary file  

