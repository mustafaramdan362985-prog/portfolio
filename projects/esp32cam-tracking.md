# ESP32-CAM tracking (MATLAB)

The vision part of the same arm project.

What it does:

- An ESP32-CAM stream is read into MATLAB.
- Each frame is searched for the target object and the object is boxed.
- The offset between the object and the frame centre (ErrX, ErrY) is what the arm uses to correct its position.

File: `matlab_esp32cam_tracking.png`.

Status: student project. Simple detection, first time closing the loop between a camera and a mechanical system.
