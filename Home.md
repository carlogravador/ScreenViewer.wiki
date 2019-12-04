# Screen Viewer

Screen Viewer is an Android to Android Screen Sharing Application using Wifi Hotspot. No need of external network connection, because this app uses Wifi Hotspot as a medium to establish connection to viewers. The main idea of this app is to show your device screen during presentations, demo and collaborations. It uses MJPEG to encode screen images and send them through the network. Application uses Android Cast feature and requires at least Android 5.0 to run. Number of clients depends on the WiFi Hotspot's limit for number of connected device.

This wiki page contains UML diagrams for this project.

## USER STORIES

### US1: As host, I want to cast my screen to other devices using only my device's Wifi Hotspot as a medium of communication

### US2: As host, I want to stop screen Sharing with out errors

### US3: As viewer, I want to access screen Sharing session created by the host

### US4: As viewer, I want to properly exit screen Sharing session

## Class Diagram

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/screenViewerClassDiagram.png)

## USE CASES

### UC1. Starting Screen Sharing

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/startScreenCastUseCase.png)

### UC2. Stopping Screen Sharing

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/stopScreenCastUseCase.png)

### UC3. Access ing Screen Sharing

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/startAccessScreenCastUseCase.png)

### UC4. Disconnecting from Screen Sharing

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/stopAccessScreenCastUC.png)

### Reference Use Cases : Connection Between Server and Client

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/connectionServerClientUC.png)

### Reference Use Cases : Sending Message from Server to Client

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/sendingMessageUC.png)