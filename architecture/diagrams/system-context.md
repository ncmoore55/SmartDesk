# SmartDesk - System Context Diagram

## 1. Overview

This diagram represents the high-level system boundary
of SmartDesk V1 and its interactions with external
users, devices, and infrastructure.

## 2. System Context

```mermaid
flowchart TD
    U[User]
    D[Smartphone or Desktop Browser]
    N[Local Network]
    S[SmartDesk Control System]
    K[Factory Keypad]
    C[Factory Motor Controller]
    M[Desk Motors]

    U --> D
    U --> K
    D <--> N
    N <--> S
    S <--> C
    K <--> C
    C --> M
```

## 3. System Boundary

The SmartDesk control system includes:

- Web-based dashboard
- Java Spring Boot backend
- ESP32-S3 firmware
- Command validation
- Height preset management
- System monitoring
- Software safety mechanisms

## 4. External Entities

| Entity | Responsibility |
|--------|---------------|
| User | Operates and monitors the desk |
| Browser | Provides the user interface |
| Local Network | Enables device communication |
| Factory Keypad | Provides manual desk control |
| Factory Controller | Controls motors and hardware safety |
| Desk Motors | Perform physical height adjustment |

## 5. Architectural Constraints

- Communication remains within the local network.
- Factory safety mechanisms remain operational.
- Manual keypad functionality remains independent.
- The ESP32 does not directly power the motors.
- Software-controlled movement requires local confirmation.
- Hardware communication interfaces must be verified.

## 6. Pending Decisions

- Backend hosting environment
- ESP32 network communication protocol
- Factory controller communication interface
- Local confirmation mechanism

## 7. Document Status

Version: 1.0

Status: Draft - Pending Hardware Validation
