
# SmartDesk - System Architecture

## 1. Project Overview

SmartDesk is a scalable IoT platform designed to control,
monitor, and automate a smart workspace through integrated
hardware, embedded firmware, and full-stack software.

## 2. Project Objectives

- Build a custom motorized standing desk.
- Control desk movement through a mobile-friendly application.
- Support additional smart devices and accessories.
- Enable configurable workspace automation.
- Maintain a secure, modular, and scalable architecture.
- Preserve hardware safety mechanisms.

## 3. Technology Stack

| Component | Technology |
|-----------|------------|
| Backend | Java 21 / Spring Boot |
| Frontend | Angular / TypeScript |
| Firmware | C++ / PlatformIO |
| Microcontroller | ESP32 |
| Communication | MQTT |
| Database | PostgreSQL |
| Containerization | Docker |
| Version Control | Git / GitHub |
| CI/CD | GitHub Actions |
| Testing | JUnit / PlatformIO |

## 4. Architecture Principles

- Separation of concerns
- Modular design
- Event-driven communication
- Hardware abstraction
- Security by design
- Scalability
- Testability
- Maintainability

## 5. System Components

### Mechanical System
Custom L-shaped motorized standing desk that I am building myself.

### Embedded System
ESP32-based controller responsible for device communication,
hardware interaction, and local safety checks.

### Backend System
Spring Boot application responsible for device management,
authentication, command processing, and automation.

### Frontend System
Angular progressive web application responsible for user
interaction, device monitoring, and configuration.

### Communication System
MQTT-based messaging between the backend and connected devices.

### Database System
PostgreSQL for future persistent storage of device configurations,
user preferences, automation rules, and event history.

## 6. Safety Requirements

- Preserve factory motor controller safety features.
- Maintain manual desk controls.
- Stop movement when communication is lost.
- Require appropriate local confirmation for desk movement.
- Prevent unauthorized hardware commands.

## 7. Future Expansion

- Desk height presets
- RGB lighting control
- Computer power management
- Workspace profiles
- Scheduled automation
- Environmental sensors
- Presence detection
- Voice control
- Smart home integration
- AI-assisted automation

## 8. Architecture Status

Status: Planning

The physical desk will be constructed and tested before
embedded firmware and application development begin.

The specific motor controller and hardware interface
remain to be determined.
