# exp_8_design_and_simulation_of_dipole_antenna

# Experiment 8 — Design and Simulation of a Half-Wave Dipole Antenna Using Ansys HFSS

---

## Aim

To design and simulate a half-wave dipole antenna at a specified resonant frequency using Ansys HFSS, and to study its return loss, VSWR, gain and radiation pattern.

## Software Used

Ansys HFSS (High Frequency Structure Simulator)

---

## Theory

A **dipole antenna** is one of the simplest and most widely used radiating structures, consisting of two straight conductors fed at the centre. When the total length of the dipole is half a wavelength (λ/2) at the operating frequency, it is called a **half-wave dipole**.

For a thin half-wave dipole:

$$
L = \frac{\lambda}{2} = \frac{c}{2f}
$$

where:

- c = Velocity of light (3 × 10⁸ m/s)
- f = Operating frequency
- λ = Wavelength

Each arm of the dipole is approximately λ/4 long. In practice, the physical length is slightly less than the calculated free-space value due to end effects.

Therefore:

$$
L_{\text{effective}} = k \times \frac{\lambda}{2}
$$

where k is the length reduction factor, typically 0.95.

**Key Characteristics of a Half-Wave Dipole:**

| Parameter | Typical Value |
|---|---|
| Input Impedance | Approximately 73 + j42.5 Ω |
| Directivity | 2.15 dBi |
| E-plane Radiation Pattern | Figure-of-eight |
| H-plane Radiation Pattern | Omnidirectional |
| Bandwidth | Narrow |

The antenna is fed at the centre using a lumped port or wave port. Its performance is evaluated using S11, VSWR, gain, directivity and radiation patterns.

---

## Design Specifications

| Parameter | Value |
|---|---|
| Operating Frequency (f) | 2.4 GHz |
| Wavelength (λ = c/f) | 125 mm |
| Dipole Length (L = λ/2) | 62.5 mm |
| Effective Dipole Length (0.95 × λ/2) | 59.375 mm |
| Arm Length (L/2) | 29.6875 mm |
| Conductor Radius | 0.5 mm |
| Feed Gap | 1 mm |
| Substrate / Boundary | Radiation Box (λ/4 air buffer) |

---

## Procedure

1. Launch Ansys HFSS and create a new project. Insert an HFSS Design with solution type Driven Modal.
2. Set the model units to millimetres (mm).
3. Draw the dipole antenna using two cylindrical conductors placed along the Z-axis, separated by a small feed gap.
4. Assign the material as Perfect Electric Conductor (PEC) or copper.
5. Create a lumped port at the feed gap with an appropriate impedance of 50 Ω.
6. Create an air box around the dipole, maintaining a minimum λ/4 distance from the antenna structure.
7. Assign a Radiation Boundary to the outer surface of the air box.
8. Add a solution setup with the operating frequency of 2.4 GHz.
9. Add a frequency sweep over the required frequency range.
10. Create a Far Field Setup using an Infinite Sphere.
11. Perform validation and run the simulation.
12. Plot S11, VSWR, 2-D radiation patterns and 3-D radiation patterns.
13. Observe and record the gain and radiation characteristics of the antenna.

---

## Observations
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/4b760851-0b88-4348-802b-8fdb937a44ab" />
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/665eb2f1-2872-43d1-aae6-aa1f5c734597" />


The half-wave dipole antenna was modelled and simulated using Ansys HFSS at an operating frequency of 2.4 GHz.

### Simulation Results

| Parameter | Observed Value |
|---|---|
| Resonant Frequency | 2.4 GHz |
| Return Loss (S11) | -20 dB |
| VSWR | 1.22 |
| Gain | 2.15 dBi |
| Directivity | Approximately 2.15 dBi (ideal reference) |

### Graphs


**1. S11 vs Frequency**
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/58f20c74-7426-44d2-b4c7-4a8a8110662d" />
The return loss graph shows the reflection coefficient of the antenna over the operating frequency range.

**2. VSWR vs Frequency**
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/e298d1f2-ed60-4bcd-8783-786df58d295f" />

The VSWR graph indicates the impedance matching characteristics of the antenna.

**3. 2-D E-plane and H-plane Radiation Patterns**
<img width="1623" height="666" alt="image" src="https://github.com/user-attachments/assets/afc578ad-cfca-4ecf-a97e-13321546a9f4" />

The E-plane shows a figure-of-eight radiation pattern, while the H-plane shows an approximately omnidirectional radiation pattern.

**4. 3-D Radiation Pattern**

The 3-D radiation pattern represents the radiation distribution of the antenna in different directions.

---

## Precautions

1. Ensure the radiation boundary is at least λ/4 away from the antenna structure on all sides to reduce reflection errors.
2. Mesh the model finely, especially near the feed gap, for accurate convergence.
3. Verify that the port impedance matches the intended feed impedance before analysing S11 and VSWR.
4. Check for geometry validation errors before running the simulation.
5. Ensure the correct operating frequency and material properties are assigned.

---

## Result

The half-wave dipole antenna was designed and simulated successfully using Ansys HFSS at a resonant frequency of **2.4 GHz**.

The observed return loss was **-20 dB**, VSWR was **1.22**, and gain was **2.15 dBi**.

---

## Conclusion

A half-wave dipole antenna was successfully designed and simulated at 2.4 GHz using Ansys HFSS. The antenna characteristics were studied through return loss, VSWR, gain and radiation patterns. The obtained results indicate good impedance matching and the expected radiation characteristics of a half-wave dipole antenna.
