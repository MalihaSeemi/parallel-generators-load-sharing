# Parallel Operation of Two DC Generators and Load Sharing

**Course:** Electrical Machines (EE-346) — Section A  
**Institution:** Department of Electrical Engineering, NED University of Engineering and Technology (NEDUET), Karachi  
**Semester:** Fall 2026 | **Batch:** 2024 | **Group:** 8  
**Submitted to:** Sir Muhammad Hammad Uddin

## Overview

This repository documents the Open-Ended Lab (OEL) hardware setup, paralleling procedure, and analytical calculations for running two 12 V DC generators in parallel on a common DC bus-bar.

> **Note:** No measured current/voltage sweep readings were recorded on the hardware board. The hardware section documents the physical two-set motor–generator setup and paralleling procedure, while the load-sharing and load-shifting results are verified analytically using assumed machine ratings.

## Objectives

* Carry out the polarity test and connect the second generator ($G_2$) in parallel with the first ($G_1$).
* Show, by calculation, that two generators share a load in proportion to their ratings.
* Show, by calculation, how load shifts from one generator to the other while total load current ($I_L$) and bus voltage ($V$) remain constant.

## Equipment & Hardware Setup

| Component | Specification | Purpose |
| :--- | :--- | :--- |
| Generators ($G_1, G_2$) | Small DC machines, 12 V (ratings assumed below) | Parallel operation |
| Prime movers ($M_1, M_2$) | Small 12 V DC motors, coupled to each generator | Drive the generators |
| DC supply | 12 V DC | Supplies the prime movers |
| Load | LEDs on the bus, with a load switch | Common load |
| Switches ($S_1, S_2$) | Rocker switch in each generator branch | Connect / disconnect |
| Meters | Voltmeter (bus), ammeters $A_1$ and $A_2$ | Polarity test and currents |

## Experimental Procedure

1. **Polarity Check:** Run $G_1$ alone with $S_1$ closed to feed the bus. Start $G_2$ with $S_2$ open and connect a voltmeter across $S_2$. A reading near zero confirms correct polarity; about 24 V indicates reversed connections that must be swapped.
2. **Voltage Matching:** Adjust the speed of $G_2$ (via its prime-mover supply) until the voltmeter across $S_2$ reads approximately zero.
3. **Parallel Connection:** Close $S_2$. $G_2$ now floats on the bus carrying minimal current.
4. **Apply Load:** Switch on LEDs with the load switch so both generators supply current.
5. **Load Sharing & Shifting:** Compare $I_1 : I_2$ against the rating ratio, and adjust EMFs oppositely to observe load transfer while maintaining $I_1 + I_2 = I_L$.
6. **Disconnection:** Bring a machine's current close to zero before opening its switch.

## Working Equations

Each generator is modeled as an EMF $E$ in series with its armature resistance $R_a$ (neglecting brush drop, armature reaction, and field current):

$$V = E - I_a R_a \qquad I_L = I_1 + I_2$$

$$I_1 = \frac{E_1 - V}{R_{a1}}, \qquad I_2 = \frac{E_2 - V}{R_{a2}}$$

With equal EMFs and $R_a$ inversely proportional to rated power:

$$\frac{I_1}{I_2} = \frac{R_{a2}}{R_{a1}} = \frac{P_1}{P_2}$$

## Analytical Verification (Assumed Values)

* **Assumed Ratings:** $V = 12\text{ V}$; $G_1$ rated $6\text{ W}$ ($0.50\text{ A}$, $R_{a1} = 2\ \Omega$); $G_2$ rated $3\text{ W}$ ($0.25\text{ A}$, $R_{a2} = 4\ \Omega$) — a $2 : 1$ ratio.

### Proportional Load Sharing ($E_1 = E_2 = 13\text{ V}$, $V = 12\text{ V}$)

$$I_1 = \frac{13 - 12}{2} = 0.50\text{ A}, \qquad I_2 = \frac{13 - 12}{4} = 0.25\text{ A}, \qquad I_L = 0.75\text{ A}$$

The load divides $I_1 : I_2 = 2 : 1$, matching the $6\text{ W} : 3\text{ W}$ rating ratio.

### Load Shifting at Constant Load ($I_L = 0.30\text{ A}$, $V = 12\text{ V}$)

| Step | $E_1$ (V) | $E_2$ (V) | $V$ (V) | $I_1$ (A) | $I_2$ (A) | $I_1 + I_2$ (A) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| G2 floating | 12.60 | 12.00 | 12.00 | 0.30 | 0.00 | 0.30 |
| $E_1 = E_2$ | 12.40 | 12.40 | 12.00 | 0.20 | 0.10 | 0.30 |
| $E_2$ raised | 12.20 | 12.80 | 12.00 | 0.10 | 0.20 | 0.30 |
| G2 at rating | 12.10 | 13.00 | 12.00 | 0.05 | 0.25 | 0.30 |

## Limitations

* **Non-linear LED load:** Current varies steeply with voltage, so $I_L$ does not stay constant on its own as EMFs change.
* **Brush drop:** Comparable to the assumed 1 V armature voltage drop.
* **Armature reaction:** Weakens flux and reduces EMF under load.
* **Prime-mover speed variation:** Speed changes under load directly affect generated EMF and load sharing.
* **Assumed parameters:** Ratings and armature resistances are assumed rather than measured.

## References

1. B. L. Theraja and A. K. Theraja, *A Textbook of Electrical Technology, Vol. II: AC and DC Machines*, S. Chand, 2005.
2. S. J. Chapman, *Electric Machinery Fundamentals*, 5th ed., McGraw-Hill, 2012.
3. *Electrical Machines-I Laboratory Manual, Lab Session 11: Guidelines for Open Ended Lab*, Dept. of Electrical Engineering, NEDUET, Karachi.

## Group Members (Group 8)

* **Maliha Seemi Anwar** (`EE-24004`) — Load-sharing and load-shifting calculations, equipment identification
* **Maha Tariq** (`EE-24023`) — Hardware setup, operation of the board
* **Fareena Khan** (`EE-24002`) — Report preparation, purchase of components
* **Sania Tariq** (`EE-24027`) — Hardware setup, measurements
