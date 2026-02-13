# 1DOF_Helicobter

This project focuses on the design, implementation, and experimental validation of a **closed-loop control system for a 1-Degree-of-Freedom (1-DOF) helicopter** using **LabVIEW and Arduino**. The helicopter beam is mounted on a pivot and driven by a motor-propeller system, allowing motion along a single rotational axis. The main objective of the project is to maintain the beam at a desired angular position (horizontal equilibrium) despite disturbances and the inherently unstable dynamics of the system.

To achieve this objective, a **PID (Proportional-Integral-Derivative) controller** was implemented in LabVIEW. The system continuously reads the beam angle using a **potentiometer sensor**, processes the measurement as feedback, and computes a control signal that adjusts the motor thrust through PWM signals generated via the Arduino interface. Communication between LabVIEW and Arduino is performed using the **LINX toolkit**, enabling real-time data acquisition, monitoring, and control.

The controller gains were tuned experimentally to obtain stable performance with minimal oscillations, reduced steady-state error, and improved disturbance rejection. The final system successfully demonstrated reliable stabilization of the helicopter beam around the desired position, validating the effectiveness of PID control for real-time electromechanical systems .

This project demonstrates practical applications of feedback control theory, real-time system interfacing, sensor-based measurement, and controller tuning in an embedded mechatronics platform.
