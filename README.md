# Tractor Telemetry System (C++17 / Embedded Architecture Sim)

An embedded-oriented software prototype built in **C++17** that simulates agricultural tractor telemetry. It implements a **Finite State Machine (FSM)** for real-time fault detection, sensory ingestion, and command processing via a simulated **CAN (Controller Area Network)** bus.

## 🛠 Architecture & Features

- **Event-Driven State Machine:** Manages operational states (`Idle`, `Operating`, `Alert`) ensuring deterministic behavior based on engine thresholds (RPM, coolant temperature, speed).
- **CAN Bus Emulation:** Processes simulated CAN frames (e.g., `CAN_ID_CMD_RESET`) to trigger state transitions externally, mimicking ISO 11783 (ISOBUS) primitives.
- **Robust Testing Suite:** Features automated Unit Testing using **GoogleTest** to validate state transition edge cases and safety boundaries.
- **Modern Build Pipeline:** Out-of-source builds managed via **CMake**.

## 📊 State Machine Diagram

```text
       [ Speed > 0 ]           [ Over-threshold Event ]
(Idle) -------------> (Operating) --------------------> (Alert)
  ^                                                       |
  |_______________________________________________________|
                   [ CAN_ID_CMD_RESET Frame ]

```

## 🚀 Getting Started

### Prerequisites
- CMake 3.15+
- C++17 compliant compiler (GCC / Clang / MSVC)

### Build & Run
```bash
cmake -S . -B build -D CMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/tractor_telemetry
