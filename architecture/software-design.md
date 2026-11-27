
# SmartDesk - Software Architecture

## 1. Overview

SmartDesk will use a modular, event-driven software
architecture designed to support device management,
hardware control, monitoring, and workspace automation.

## 2. Technology Stack

| Component | Technology |
|-----------|------------|
| Backend Language | Java 21 |
| Backend Framework | Spring Boot |
| Frontend Language | TypeScript |
| Frontend Framework | Angular |
| Database | PostgreSQL |
| Messaging | MQTT |
| Build Tool | Maven |
| Backend Testing | JUnit |
| API Testing | Postman |
| Deployment | Docker |
| CI/CD | GitHub Actions |

## 3. Architectural Approach

The backend will initially follow a modular monolith
architecture.

Each functional module will have clearly defined
responsibilities and interfaces.

Modules should remain loosely coupled to support
future expansion and independent testing.

## 4. Backend Modules

### Authentication
- User authentication
- Authorization
- Access control

### Device Management
- Device registration
- Device identification
- Device capabilities
- Connection status
- Device configuration

### Command Management
- Command validation
- Command dispatch
- Command expiration
- Command acknowledgments
- Execution status

### Desk Management
- Raise desk
- Lower desk
- Stop movement
- Height monitoring (future)
- Height presets (future)

### Automation
- Event-driven rules
- Scheduled tasks
- Conditional actions
- Workspace routines

### Communication
- MQTT integration
- Message publishing
- Message subscriptions
- Connection monitoring

### Monitoring
- Device health
- System logs
- Error handling
- Event history

## 5. Frontend Architecture

The Angular application will be designed as a
mobile-friendly Progressive Web Application (PWA).

Planned features:

- Dashboard
- Device controls
- Connection status
- Device configuration
- Automation management
- Workspace profiles
- User settings

## 6. Automation Architecture

Automation rules will follow a trigger, condition,
and action model.

Trigger:
An event or scheduled time initiates a rule.

Condition:
The system evaluates whether the rule should execute.

Action:
The system performs an authorized device operation.

All automation commands must pass through the same
validation and safety requirements as manual commands.

Desk movement requires local confirmation and
must not bypass hardware safety mechanisms.

## 7. Database Architecture

PostgreSQL will eventually store:

- Users
- Devices
- Device capabilities
- Device configurations
- Automation rules
- Workspace profiles
- Command history
- Event logs

Persistent storage will be introduced when required.

## 8. Security

- Authenticated API requests
- Device authentication
- Role-based authorization
- Input validation
- Secure communication
- Protected credentials
- Command expiration
- Replay protection

## 9. Testing Strategy

- Unit testing
- Integration testing
- API testing
- Hardware simulation
- End-to-end testing
- Failure recovery testing
- Automated regression testing

## 10. Scalability

The system should support additional device types
without modifying existing device implementations.

Future integrations may include:

- Smart lighting
- Computer controls
- Environmental sensors
- Smart outlets
- Presence detection
- Voice assistants
- AI-assisted automation

## 11. Development Status

Status: Planning

Software development will begin after the physical
desk has been assembled and tested.

Only modules required for the MVP will be
implemented initially.
