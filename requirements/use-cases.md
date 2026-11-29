# SmartDesk - Use Cases

## 1. Overview

This document describes the primary interactions between users and the SmartDesk V1 system.

Each use case defines an actor, objective, preconditions, main flow, alternative flow, postconditions, and related requirements.

## 2. Actors

| Actor | Description |
|---|---|
| User | Person operating the SmartDesk |
| Java Backend | Processes requests and manages application logic |
| ESP32-S3 | Handles embedded communication and command execution |
| Factory Controller | Manages motor operation and hardware safety |
| Developer | Develops, tests, and maintains the system |

## 3. UC-001 - Raise Desk

**Primary Actor:** User

**Preconditions:**
- The system is operational.
- The user is authenticated.
- The desk is below its maximum height.

**Main Flow:**
1. The user opens the control dashboard.
2. The user selects the raise control.
3. The system validates the command.
4. The user confirms movement locally.
5. The ESP32 communicates with the factory controller.
6. The desk moves upward.
7. The desk stops when the control is released, a stop command is received, or a factory limit is reached.

**Alternative Flow:**
- Invalid commands are rejected.
- Communication failure causes movement to stop safely.

**Postcondition:** The desk is stationary at its adjusted height.

**Related Requirements:** FR-001, FR-003, FR-005, FR-006, FR-022, NFR-017.

## 4. UC-002 - Lower Desk

**Primary Actor:** User

**Preconditions:**
- The system is operational.
- The user is authenticated.
- The desk is above its minimum height.

**Main Flow:**
1. The user selects the lower control.
2. The system validates the command.
3. The user confirms movement locally.
4. The factory controller lowers the desk.
5. Movement stops when requested or when the minimum height is reached.

**Alternative Flow:**
- An obstruction or communication failure causes movement to stop safely.

**Postcondition:** The desk is stationary at its adjusted height.

**Related Requirements:** FR-002, FR-003, FR-005, FR-006, FR-021, FR-022.

## 5. UC-003 - Stop Desk Movement

**Primary Actor:** User

**Precondition:** The desk is moving.

**Main Flow:**
1. The user releases the movement control or selects stop.
2. The system processes the stop request.
3. The factory controller stops movement.
4. The system updates the operating status when supported.

**Alternative Flow:**
- If communication fails, the embedded controller activates its independent timeout mechanism.

**Postcondition:** The desk is stationary.

**Related Requirements:** FR-003, FR-022, NFR-017, NFR-018.

## 6. UC-004 - Save Height Preset

**Primary Actor:** User

**Preconditions:**
- The user is authenticated.
- Reliable height feedback is available.
- The desk is stationary.

**Main Flow:**
1. The user adjusts the desk to a desired height.
2. The user selects the save preset option.
3. The user enters a preset name.
4. The system validates and stores the preset.
5. The dashboard confirms the saved preset.

**Alternative Flow:**
- Invalid or unavailable height values are rejected.

**Postcondition:** The preset is stored persistently.

**Related Requirements:** FR-007, FR-008, FR-026, NFR-013.

## 7. UC-005 - Activate Height Preset

**Primary Actor:** User

**Preconditions:**
- A valid preset exists.
- The system supports reliable preset movement.
- The user is authenticated.

**Main Flow:**
1. The user selects a saved preset.
2. The system validates the requested height.
3. The user confirms movement locally.
4. The desk moves toward the selected height.
5. The factory controller stops movement at the target height.

**Alternative Flow:**
- Movement stops if a safety condition or communication failure occurs.
- Unsupported preset operations are rejected.

**Postcondition:** The desk is stationary at the selected height or has stopped safely.

**Related Requirements:** FR-005, FR-006, FR-010, FR-022.

## 8. UC-006 - Manage Height Presets

**Primary Actor:** User

**Precondition:** The user is authenticated.

**Main Flow:**
1. The user opens the preset management interface.
2. The user selects an existing preset.
3. The user modifies or deletes the preset.
4. The system validates and saves the changes.

**Alternative Flow:**
- Invalid changes are rejected.

**Postcondition:** Stored presets reflect the requested changes.

**Related Requirements:** FR-009, FR-026.

## 9. UC-007 - View Desk Status

**Primary Actor:** User

**Precondition:** The dashboard is accessible.

**Main Flow:**
1. The user opens the dashboard.
2. The backend requests available desk information.
3. The system displays connection status, supported height information, operating state, and errors.

**Alternative Flow:**
- Unavailable information is clearly identified.
- Disconnected devices are reported to the user.

**Postcondition:** The user receives the latest available system status.

**Related Requirements:** FR-007, FR-013, FR-014, FR-015, NFR-024.

## 10. UC-008 - Operate Desk Manually

**Primary Actor:** User

**Precondition:** The factory desk controller is operational.

**Main Flow:**
1. The user operates the factory keypad.
2. The factory controller processes the command.
3. The desk moves according to the factory controls.
4. Factory safety protections remain active.

**Alternative Flow:**
- Manual operation remains available when the Java backend is unavailable.

**Postcondition:** The desk operates independently of the Java application.

**Related Requirements:** FR-004, FR-021, NFR-012, NFR-016.

## 11. UC-009 - Handle Communication Failure

**Primary Actor:** ESP32-S3

**Precondition:** Software-controlled movement is active.

**Main Flow:**
1. The embedded controller detects a communication timeout.
2. The embedded controller initiates the verified safe-stop mechanism.
3. Further software-controlled movement is prevented.
4. The failure is recorded when possible.
5. The system reports the disconnected state when communication becomes available.

**Alternative Flow:**
- Communication is restored, but previous movement commands are not resumed automatically.

**Postcondition:** The desk remains stationary until a new valid movement request is received.

**Related Requirements:** FR-020, FR-022, FR-028, NFR-015, NFR-017, NFR-018.

## 12. UC-010 - Test Simulated Desk Controller

**Primary Actor:** Developer

**Precondition:** The Java development environment is operational.

**Main Flow:**
1. The developer initializes the simulated controller.
2. The developer issues movement commands.
3. The simulated controller updates its internal state.
4. Automated tests verify movement limits and expected behavior.
5. Simulated failures are introduced and tested.

**Alternative Flow:**
- Failed tests are investigated and corrected before integration.

**Postcondition:** Core software behavior is validated without physical hardware.

