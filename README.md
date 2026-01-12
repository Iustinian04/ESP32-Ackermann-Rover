# Smart Ackermann Steering Rover

## 1. General Description
This project involves designing and building an autonomous rover that utilizes **Ackermann steering geometry** (similar to a real car) rather than the standard differential (tank-style) steering found in most hobby robots. 

The robot uses a dedicated Servo Motor for directional control and a DC Motor for rear-wheel traction. The system is designed to navigate an environment, detect obstacles using ultrasonic sensors, and execute complex maneuvers (such as a 3-point turn or curved avoidance) since it cannot rotate on its axis. The project combines 3D printed mechanical parts for the steering mechanism with a breadboard-based electronics circuit.

## 2. Bill of Materials (BOM)

### Electronics
* **Microcontroller:** ESP32  or Arduino Uno.
* **Steering Actuator:** 1x SG90 Micro Servo.
* **Traction:** 1x DC Gearbox Motor (Yellow TT Motor) or equivalent.
* **Motor Driver:** L298N or L9110S H-Bridge Driver.
* **Sensors:** 1x HC-SR04 Ultrasonic Sensor .
* **Power Supply:** 2x 18650 Li-Ion Batteries (7.4V) with holder + Switch.
* **Prototyping:** Breadboard and Jumper wires.

### Mechanical / 3D Printed Parts
* Custom 3D printed Steering Knuckles (Left/Right).
* Steering Linkage arm.
* Chassis base (3D printed or laser-cut acrylic/wood).
* Rubber wheels (x4).

## 3. Project Reality Check (Q&A)

### Q1 - What is the system boundary?
The system boundary is defined by the physical chassis of the rover.
* **Inputs:** Environmental data via distance sensors (Time-of-Flight or Ultrasonic) and optional user commands via Wi-Fi/Bluetooth.
* **Outputs:** PWM signals to the Servo (steering angle) and the Motor Driver (traction speed/direction).
* **Environment:** The robot operates on flat indoor surfaces with static obstacles (walls, boxes). All processing is done locally on the MCU.

### Q2 - Where does intelligence live?
The intelligence resides in the **Microcontroller (ESP32)**. Unlike a simple "bump-and-go" robot, the logic must handle non-holonomic constraints. The code calculates trajectories based on available space; it cannot simply spin 90 degrees to avoid a wall. The "intelligence" is the algorithm that coordinates the servo angle with motor speed to execute smooth curved turns or multi-step reversing maneuvers.

### Q3 - What is the hardest technical problem?
**Handling Steering Geometry & Kinematics.**
1.  **Mechanical:** Calibrating the servo linkage so the robot travels perfectly straight when the servo is centered is physically difficult and requires software "trim" adjustments.
2.  **Software:** Programming the navigation logic is harder than for a tank-robot because the turning radius is not zero. The robot must predict if it has enough space to complete a turn without hitting the obstacle with its side.

### Q4 - What is the minimum demo?
The robot starts from a stationary position, drives forward until it detects a wall at a specific distance (e.g., 30cm). It smoothly decelerates, calculates a steering angle, reverses (if necessary to clear space), and executes a turn to continue in a new direction without making contact with the obstacle. This demonstrates functional Ackermann steering and sensor integration.

### Q5 - Why is this not just a tutorial?
Most entry-level robotics tutorials focus on Differential Drive robots (2 motors, tank steering) because the code is simple (turn left = motor A forward, motor B back).
This project requires implementing **Ackermann steering**, which changes the fundamental movement logic. I must integrate specific mechanical constraints (limited steering angle) into the software loop. Standard "obstacle avoidance" code will not work here; I must write custom logic to handle the turning radius.

---

## 4. Hardware Requirement Check
**Do you need an ESP32?**
**YES.** We are proceeding with an ESP32 (DevKit V1) for three reasons:
1.  **Debugging:** It allows for Over-The-Air (OTA) updates and sending sensor data to a web dashboard via Wi-Fi, which is crucial for tuning the steering without running after the robot with a USB cable.
2.  **Performance:** The dual-core processor allows running the motor control loop on one core and sensor reading on the other (FreeRTOS), preventing servo "jitter."
3.  **Future-proofing:** It supports adding more sensors or a camera later if time permits.