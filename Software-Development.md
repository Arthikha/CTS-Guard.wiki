The software component of CTS-Guard is implemented using Flutter. It was chosen for its high-performance UI rendering, rapid development workflow, and strong ecosystem support for Bluetooth Low Energy (BLE) and real-time data visualization.

<img width="240" height="370" alt="image" src="https://github.com/user-attachments/assets/8f60a16a-3cb3-455d-80df-31f7e145773c" />

The mobile application serves as the primary user interface for device interaction, live monitoring, data visualization, and feedback review.

---

## Technology Stack

* Framework: Flutter (Material 3)

* Programming Language: Dart

* BLE Library: flutter_blue_plus

* Data Visualization: fl_chart

* Utilities: collection, intl

* Architecture Style: Lightweight bloc-style separation (BLE handling, session logic, UI)

---

## Bluetooth Low Energy (BLE) Communication

The application establishes a BLE connection with the CTS-Guard wearable using the flutter_blue_plus library. The BLE module is responsible for:
* Scanning for nearby CTS-Guard devices
* Establishing and maintaining a secure BLE connection
* Subscribing to notification characteristics
* Receiving real-time sensor data streams

---

## Dashboard Interface

The Flutter dashboard is designed to be minimal, functional, and real-time, focusing on clarity and immediate feedback.

### Key Dashboard Features
* Live Posture Monitoring
* Displays real-time wrist and finger acceleration magnitudes
* Uses rolling 30-second sparkline graphs for continuous visualization
* Posture Tracking Over Time
* Maintains a session buffer to analyze posture trends
* Visualizes posture state proportions using a donut chart (Normal / At-Risk / Alert)
* Alert History and Feedback

### Posture State Classification

Classifies posture into:
* Normal
* Warning (wrist stationary)
* Alert (wrist stationary with finger movement after crossing the set threshold)