
# SmartDesk - Network Architecture

## 1. Overview

SmartDesk will use a secure, event-driven network
architecture to communicate between the frontend,
backend, and connected IoT devices.

## 2. Communication Technologies

| Connection | Protocol |
|------------|----------|
| Frontend to Backend | HTTPS / REST API |
| Backend to MQTT Broker | MQTT over TLS |
| ESP32 to MQTT Broker | MQTT over TLS |
| ESP32 to Local Network | Wi-Fi |
| Backend to Database | PostgreSQL / TCP |

## 3. Network Components

- Wireless network
- Angular frontend
- Spring Boot backend
- MQTT broker
- ESP32 controllers
- PostgreSQL database (future)

## 4. MQTT Broker

Eclipse Mosquitto is the proposed MQTT broker.

Responsibilities:

- Receive device messages
- Distribute commands
- Manage subscriptions
- Authenticate connected devices
- Monitor device connectivity

## 5. MQTT Topic Structure

The topic structure will support multiple devices
and future hardware integrations.

Proposed structure:

smartdesk/v1/devices/{deviceId}/commands
smartdesk/v1/devices/{deviceId}/status
smartdesk/v1/devices/{deviceId}/telemetry
smartdesk/v1/devices/{deviceId}/events
smartdesk/v1/devices/{deviceId}/ack

Each device will have a unique identifier.

## 6. Device Communication

Devices will publish:

- Connection status
- Device health
- Command acknowledgments
- Error messages
- Sensor readings

Devices will receive:

- Authorized commands
- Configuration updates
- Device-specific instructions

## 7. Command Lifecycle

1. User submits a command.
2. Backend authenticates the user.
3. Backend validates the command.
4. Backend publishes the MQTT message.
5. Device receives and validates the command.
6. Device checks local safety requirements.
7. Device executes or rejects the command.
8. Device publishes an acknowledgment.
9. Backend updates the application status.

## 8. Network Security

- Encrypted communication
- Unique device credentials
- MQTT topic access controls
- Authenticated API requests
- Command expiration
- Replay protection
- Secure credential storage
- Network segmentation where appropriate
- No direct public exposure of IoT devices

## 9. Connection Failure Handling

- Detect disconnected devices.
- Report connection status.
- Reject expired commands.
- Stop desk movement using a local watchdog.
- Prevent automatic movement after reconnection.
- Never retain motor movement commands.
- Reject duplicate movement commands.
- Preserve manual desk controls.

## 10. Deployment Strategy

Initial development will use a local network.

Future deployment may include:

- Dedicated local server
- Raspberry Pi
- Docker containers
- Secure remote access
- Smart home integration

Remote access will only be introduced after
security and hardware safety testing.

## 11. Network Status

Status: Planning

Pending decisions:

- MQTT broker configuration
- Backend hosting environment
- Device authentication method
- Certificate management
- Network configuration
- Remote access strategy
