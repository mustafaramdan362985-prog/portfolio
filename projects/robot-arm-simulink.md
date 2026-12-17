# Robot arm control model (Simulink)

A mechatronics coursework project: an Arduino-driven arm modelled in Simulink and deployed to the board.

What the model does:

- Four joystick axes (A0-A5 analog inputs) feed the motion commands for the arm axes.
- An object-selection block picks the target class (apple, bottle, cake, cup, other).
- An IR sensor and an FSR grip sensor provide position and grip feedback.
- A PID controller compares desired and actual pressure and outputs direction and step signals to the steppers.

Files: `simulink_robot_arm_system.png` (full model), plus the per-axis subsystem views in the portfolio page.

Status: student project, built and tested on hardware during the course.
