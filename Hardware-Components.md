CTS-Guard is designed as a compact, low-power wearable system that integrates sensing, processing, feedback, communication, and power-management components. The selected hardware components balance accuracy, power efficiency, size, and suitability for continuous daily use.

### Microcontroller Unit (MCU)

**ESP32-C3** is used as the main controller of the system. It was selected due to its ultra-low power consumption, integrated Bluetooth Low Energy (BLE) support, and sufficient processing capability to perform real-time sensor fusion and filtering. The ESP32-C3 manages IMU data acquisition, posture analysis, vibration motor control, and wireless communication with the mobile application.

### Inertial Measurement Unit (IMU)

The system employs the **BMI160 IMU**, which integrates a 3-axis accelerometer and a 3-axis gyroscope. Two BMI160 sensors are used in the prototype—one mounted on the wrist and one on the finger—to capture both wrist orientation and finger movement. The BMI160 was chosen for its high sensitivity, low power consumption, and better noise characteristics after filtering, making it suitable for continuous motion tracking in wearable applications.

During the initial development phase, the **MPU6050 IMU** was evaluated as a candidate sensor due to its widespread availability and ease of use. While the MPU6050 provided stable readings, it exhibited significant DC offsets and lower sensitivity. This caused the Kalman filter to focus mainly on correcting bias rather than improving signal quality. Based on comparative testing, the BMI160 was selected as the final IMU due to its superior performance and power efficiency.

### Haptic Feedback Actuator

A **coin cell vibration motor** is used to provide haptic feedback to the user. When prolonged risky wrist postures or inactivity patterns are detected, the ESP32-C3 activates the motor to alert the user. The vibration stops once corrective wrist movement is detected, enabling immediate and intuitive feedback without visual distraction.

### Wireless Communication

**Bluetooth Low Energy (BLE)** is used for communication between the wearable device and the mobile application. BLE allows posture data to be transmitted with minimal power consumption, enabling continuous operation throughout the day. The mobile application logs this data and forwards it to a backend time-series database for further analysis.

### Power Supply and Charging

The system is powered by a **3.7 V LiPo battery**, chosen for its high energy density and compact size, making it suitable for wearable form factors. Battery charging is handled using a **TP4056 charging module**, which provides safe and reliable charging via USB. This configuration supports extended usage while maintaining user convenience.

### System Integration

All components are integrated to minimize size and weight, ensuring comfort during prolonged use. The wrist-mounted components are designed to be consolidated onto a compact PCB, further reducing bulk and improving wearability. This hardware architecture enables continuous monitoring, real-time feedback, and reliable wireless data transmission while maintaining low power consumption.



<img width="356" height="272" alt="CTSdiag" src="https://github.com/user-attachments/assets/8ae0353d-a472-4984-aefb-f0cd8f6210e5" />