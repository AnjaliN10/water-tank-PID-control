# Water Tank Level Control using PID (Simulink)

## Overview

A water tank level control system has been modeled and simulated in Simulink. The main aim of this project is to understand how the level of water in a tank can be controlled using a feedback control system. A PID controller has been used to regulate the inflow so that the tank level reaches and maintains a desired value (setpoint).

This is a simple and commonly used control problem, and it helps in understanding basic control system concepts like feedback, stability, and steady-state behavior.

---

## System Description

In this system, water enters the tank as inflow and leaves the tank as outflow. The level of water inside the tank changes depending on the difference between inflow and outflow.

The system is based on the following idea:

* If inflow > outflow → level increases
* If inflow < outflow → level decreases
* If inflow = outflow → level remains constant

The outflow is assumed to be proportional to the tank level:

* Qout = k × h


The rate of change of level is given by:

* dh/dt = (1/A) × (Qin − Qout)

---

## Industrial Relevance

Such tank level control systems are widely used in industries, for example:

* Water storage and distribution systems
* Chemical processing plants
* Oil and gas storage tanks
* Boiler drum level control in power plants

In all these systems, it is important to maintain a required liquid level to ensure safety and proper operation.

---

## Simulink Model Description

The model has been implemented using standard Simulink blocks. It is divided into two main parts: controller and plant.

### Controller Section

* A **Step block** has been used to provide the desired level (setpoint).
* A **Sum block** has been used to calculate the error between setpoint and actual level.
* A **PID Controller block** has been used to generate the control signal based on the error.
* A **Saturation block** has been added to limit the inflow within practical bounds.

### Plant (Tank System)

* A **Sum block** has been used to calculate net flow (inflow − outflow).
* A **Gain block (1/A)** has been used to represent the tank area effect.
* An **Integrator block** has been used to obtain the tank level from flow.
* Another **Gain block (k)** has been used to model the outflow proportional to level.

### Feedback

* The tank level (output of integrator) has been fed back to:

  * the error calculation block
  * the outflow calculation block

This forms a closed-loop control system.

---

## Parameters Used

The following values have been used in the simulation:

* Tank area, ( A = 1 )
* Outflow constant, ( k = 0.5 )
* PID gains:

  * Proportional (P) = 2
  * Integral (I) = 1
  * Derivative (D) = 0
* Saturation limits:

  * Minimum = 0
  * Maximum = 3
* Setpoint (desired level) = 2

These values were selected to obtain a stable and smooth response.

---

## Simulation Result

The output plot shows the variation of tank level with time.

* The level starts from zero
* It increases as water enters the tank
* A small overshoot is observed initially
* The level then settles at the desired value (setpoint = 2)

This behavior shows that the PID controller is able to:

* drive the system towards the desired level
* reduce steady-state error
* maintain stability

---

## Conclusion

A water tank level control system has been successfully modeled and simulated using Simulink. A PID controller has been applied to control the inflow based on the error between desired and actual level. The system shows stable behavior and achieves the required setpoint with a small transient overshoot.

This project helps in understanding basic feedback control systems and can be extended further for more complex industrial applications.

---

## Author
Anjali

[Your Name]
