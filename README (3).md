Surveillance Quadcopter for Land and Aerial Monitoring
Project Overview
This project focuses on designing and assembling a cost-effective surveillance quadcopter for remote monitoring and aerial observation. Built using an <img width="963" height="1280" alt="IMG-20251203-WA0006" src="https://github.com/user-attachments/assets/e3e3ff56-6d8c-45ec-a519-ede63c31b988" />
<img width="963" height="1280" alt="IMG-20251203-WA0002" src="https://github.com/user-attachments/assets/52ec0914-5781-4a33-be0a-591785fd4a96" />
S500 frame and Pixhawk 2.4.8 flight controller , the system integrates propulsion, GPS navigation, remote control, and telemetry communication.

The project demonstrates the practical application of embedded systems, electronics integration, and flight control in unmanned aerial vehicles (UAVs).

Objectives

- Design and assemble an S500-based quadcopter.
- Integrate the Pixhawk 2.4.8 flight controller and propulsion system.
- Configure GPS, compass, and remote-control inputs.
- Establish telemetry communication with a ground control station.
- Test system integration, motor operation, and flight-controller configuration.

Hardware Components

- S500 Quadcopter Frame
- Pixhawk 2.4.8 Flight Controller
- A2212 1000KV Brushless DC Motors
- 30A Electronic Speed Controllers (ESCs)
- 1045 Propellers
- 3S LiPo Battery
- GPS and Compass Module
- FlySky FS-i6 Transmitter and Receiver
- 433 MHz Telemetry Module
- Power Distribution Board and Power Module

Software and Tools

- **Mission Planner** – Flight-controller configuration, calibration, and monitoring.
- **ArduCopter** – Flight-control firmware.
- **MAVLink** – Communication between the drone and ground control station.
- **PID Control** – Feedback-based flight stabilization.

Implementation

1. **Mechanical Assembly:** Assembled the S500 frame and mounted the motors and electronic components.
2. **System Integration:** Connected the motors, ESCs, Pixhawk, GPS, receiver, and telemetry module.
3. **Configuration:** Set up the Quad-X frame configuration using Mission Planner.
4. **Calibration:** Calibrated the compass, onboard sensors, and radio-control channels.
5. **Ground Testing:** Checked motor rotation, electrical connections, sensor responses, and telemetry communication.

Testing and Results

Ground testing verified several key functions:

- Flight-controller sensor responses were observed.
- Motor rotation directions were checked.
- GPS and telemetry functions were tested.
- Radio-control inputs were calibrated using Mission Planner.

During the final lift test, a defective LiPo battery supplied approximately 8.6 V instead of its nominal 11.1 V. The reduced voltage limited the available thrust, preventing take-off. Therefore, successful flight validation remains a pending step.

 Potential Applications

- Industrial and infrastructure inspection
- Agricultural land surveillance
- Remote-area monitoring
- Disaster-site assessment
- Search-and-rescue support

Future Scope

- Replace the defective battery and complete controlled flight testing.
- Explore camera-based object detection using computer vision.
- Investigate waypoint-based autonomous navigation.
- Improve flight endurance and telemetry-based performance monitoring.

👥 Project Team

Institution: Bangalore Institute of Technology, Bengaluru  
Department: Electronics and Telecommunication Engineering  
Academic Year: 2025–2026

Team Members:
- Amruth M Kashyap
- Chiranth B M
- Nihal S Jamakhandi
- Prajwal S

Project Guide:Thyagaraj R

Conclusion
This project provided practical experience in quadcopter assembly, embedded avionics, sensor calibration, GPS integration, telemetry, and flight-controller configuration. Although a battery fault prevented the final take-off test, ground testing helped verify key subsystems and identify the next steps toward a fully operational surveillance drone.
This project provided practical experience in quadcopter assembly, embedded avionics, sensor calibration, GPS integration, telemetry, and flight-controller configuration. Although a battery fault prevented the final take-off test, ground testing helped verify key subsystems and identify the next steps toward a fully operational surveillance drone.
