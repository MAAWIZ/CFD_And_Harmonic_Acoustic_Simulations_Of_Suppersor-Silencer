# Exhaust Silencer CFD & CAD Analysis

## Overview
This repository contains the computer-aided design (CAD) assembly and Computational Fluid Dynamics (CFD) simulation files for a multi-baffle exhaust silencer (muffler). The project evaluates internal flow patterns, velocity distribution, and pressure drop characteristics using Creo Parametric and ANSYS Fluent. I did not create threads to keep meshing under Ansys student license limit.

---

## Project Structure & Components
The CAD assembly (`1ST_ASM_ASM`) is composed of the following parametric parts:
* **`TUBE`**: The main outer cylindrical shell housing the internal flow domain.
* **`BAFFLE`**: Perforated and partition plates designed to redirect airflow, create expansion chambers, and attenuate acoustic waves.
* **`CAP`**: Inlet and outlet end caps securing the assembly and defining the flow ports.

---

## Simulation Setup (ANSYS Fluent / CFD-Post)
* **Software:** ANSYS 2026 R1 Student
* **Analysis Type:** Steady-state / Transient Fluid Flow (CFD)
* **Visualizations:** Velocity streamlines (`Streamline 1`) showing flow recirculation, expansion, and contraction across the internal baffle stages.
* **Key Metrics Monitored:** 
  * Velocity magnitude ($[m\cdot s^{-1}]$)
  * Pressure drop across inlet and outlet ports
  * Flow separation and recirculation zones within the expansion chambers

---

## Results & Observations
* The velocity streamlines indicate effective flow redirection through the baffle apertures.
* Expansion chambers successfully lower peak flow velocities, contributing to acoustic attenuation.


---



# Harmonic Acoustics Analysis of an Exhaust Silencer (Muffler)

This repository contains the finite element acoustic simulation setup and results for an exhaust silencer (muffler) analyzed using **Ansys Mechanical (Harmonic Acoustics) 2026 R1**. The study evaluates the acoustic attenuation performance—specifically Transmission Loss, Absorption Coefficient, Return Loss, and Sound Pressure Level (SPL)—across a frequency range of $0\text{ kHz}$ to $0.8\text{ kHz}$ ($80\text{ Hz}$ to $800\text{ Hz}$).

---

## 📋 Table of Contents
- [Overview & Geometry](#overview--geometry)
- [Material Properties](#material-properties)
- [Mesh Details](#mesh-details)
- [Simulation Setup & Boundary Conditions](#simulation-setup--boundary-conditions)
- [Key Results](#key-results)
  - [Summary Metrics](#summary-metrics)
  - [Frequency Sweep Data](#frequency-sweep-data)

---

## 🛠️ Overview & Geometry

The model represents the internal air volume (fluid domain) of a cylindrical reactive/baffled silencer featuring an axial inlet pipe, internal perforated/baffled chambers, and an outlet face.

* **CAD Source:** SpaceClaim (`SYS.scdocx`)
* **Analysis Type:** 3-D Harmonic Response (Acoustics only; rigid wall assumption)
* **Bounding Box Dimensions:** 
  * **X:** $1275.1\text{ mm}$
  * **Y:** $1275.1\text{ mm}$
  * **Z:** $2794.0\text{ mm}$
* **Fluid Volume:** $1.5517 \times 10^9\text{ mm}^3$ ($\approx 1.55\text{ m}^3$)
* **Fluid Mass:** $1.9008\text{ kg}$

---

## 🌬️ Material Properties

The acoustic domain is modeled as compressible **Air** at an ambient environment temperature of $22^\circ\text{C}$ ($25^\circ\text{C}$ reference).

| Property | Value |
| :--- | :--- |
| **Density ($\rho$)** | $1.225 \times 10^{-9}\text{ kg/mm}^3$ ($1.225\text{ kg/m}^3$) |
| **Speed of Sound ($c$)** | $346.25\text{ mm/ms}$ ($346.25\text{ m/s}$) |
| **Dynamic Viscosity ($\mu$)** | $1.7894 \times 10^{-11}\text{ GPa}\cdot\text{ms}$ |
| **Specific Heat ($C_p$)** | $1006.4\text{ J/(kg}\cdot^\circ\text{C)}$ |
| **Thermal Conductivity ($k$)** | $2.42 \times 10^{-8}\text{ kW/(mm}\cdot^\circ\text{C)}$ |
| **Reference Static Pressure** | $1.0132 \times 10^{-4}\text{ GPa}$ ($101.32\text{ kPa}$) |
| **Reference Acoustic Pressure** | $2.0 \times 10^{-14}\text{ GPa}$ ($20\ \mu\text{Pa}$) |

---

## 🕸️ Mesh Details

The fluid volume was discretized using a Patch Conforming Tetrahedral mesh with adaptive sizing.

* **Mesh Method:** Patch Conforming Tetrahedrons
* **Element Size:** $70.0\text{ mm}$ (Adaptive sizing, Coarse span angle center)
* **Total Nodes:** $62,338$
* **Total Elements:** $32,728$
* **Adaptive Mesh Refinement:** Enabled during solve (Max Refinement Loops: $1$, Refinement Depth: $2$)

---

## ⚙️ Simulation Setup & Boundary Conditions

* **Solver Target:** Mechanical APDL
* **Unit System:** Metric ($\text{mm, kg, kN, ms, mV, mA}$)
* **Frequency Sweep:**
  * **Range:** $0\text{ kHz}$ to $0.8\text{ kHz}$ ($0\text{ Hz}$ to $800\text{ Hz}$)
  * **Spacing:** Linear with $10$ solution intervals ($80\text{ Hz}$ increments)
* **Acoustic Ports & Excitation:**
  * **Inlet (`Port` / `Port In Duct`):** Exterior inlet face; Planar wave excitation with a pressure amplitude of $0.41369\text{ GPa}$ and $0^\circ$ phase angle.
  * **Outlet (`Port 2` / `Port In Duct 2`):** Exterior outlet face; Transparent (anechoic/non-reflecting) boundary condition.
  * **Exterior Walls:** Default rigid wall boundary condition (zero normal velocity).
* **Solver Performance:**
  * **Elapsed Time:** $1\text{ m } 5\text{ s}$
  * **Memory Used:** $782\text{ MB}$

---

## 📊 Key Results

### Summary Metrics

| Metric | Minimum | Maximum | Peak Frequency |
| :--- | :--- | :--- | :--- |
| **Transmission Loss (TL)** | $0.5087\text{ dB}$ | $40.719\text{ dB}$ | $0.64\text{ kHz}$ ($640\text{ Hz}$) |
| **Absorption Coefficient ($\alpha$)** | $0.02353$ | $0.88886$ | $0.08\text{ kHz}$ ($80\text{ Hz}$) |
| **Return Loss (RL)** | $0.10341\text{ dB}$ | $9.5413\text{ dB}$ | $0.08\text{ kHz}$ ($80\text{ Hz}$) |
| **Sound Pressure Level (SPL)** | $219.09\text{ dB}$ | $300.03\text{ dB}$ | Evaluated at $0.8\text{ kHz}$ |

> **Performance Highlight:** The silencer achieves strong noise attenuation peaks at **$0.24\text{ kHz}$ ($35.56\text{ dB}$ TL)** and **$0.64\text{ kHz}$ ($40.72\text{ dB}$ TL)**, while experiencing pass-through troughs near $0.08\text{ kHz}$ and $0.32\text{ kHz}$.

### Frequency Sweep Data

| Step | Frequency ($\text{kHz}$) | Frequency ($\text{Hz}$) | Transmission Loss ($\text{dB}$) | Absorption Coefficient | Return Loss ($\text{dB}$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | $0.08$ | $80$ | $0.5087$ | $0.88886$ | $9.5413$ |
| **2** | $0.16$ | $160$ | $28.2550$ | $0.04649$ | $0.2068$ |
| **3** | $0.24$ | $240$ | $35.5640$ | $0.02353$ | $0.1034$ |
| **4** | $0.32$ | $320$ | $4.3192$ | $0.43543$ | $2.4828$ |
| **5** | $0.40$ | $400$ | $9.7651$ | $0.22435$ | $1.1033$ |
| **6** | $0.48$ | $480$ | $21.6450$ | $0.31000$ | $1.6115$ |
| **7** | $0.56$ | $560$ | $5.7357$ | $0.32328$ | $1.6959$ |
| **8** | $0.64$ | $640$ | $40.7190$ | $0.27596$ | $1.4024$ |
| **9** | $0.72$ | $720$ | $33.7010$ | $0.25877$ | $1.3005$ |
| **10** | $0.80$ | $800$ | $7.1507$ | $0.31343$ | $1.6331$ |

---

