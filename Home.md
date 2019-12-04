# Screen Viewer

Screen Viewer is an Android to Android Screen Casting Apllication using Wifi Hotspot. No need of external network connection, because this app uses Wifi Hotspot as a medium to establish conenction to viewers. The main idea of this app is to show your device screen during presentations, demo and collaborations. It uses MJPEG to encode screen images and send them through the network. Application uses Android Cast feature and requires at least Android 5.0 to run.

This wiki page contains UML diagrams for this project.

## Class Diagram

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/screenViewerClassDiagram.png)

## USER STORIES

### US1: As host, I want to cast my screen to other devices using only my device's Wifi Hotspot as a medium of communication

### US2: As host, I want to stop screen casting with out errors

### US3: As viewer, I want to access screen casting session created by the host

### US4: As viewer, I want to properly exit screen casting session

## USE CASES

### UC1. Starting Screen Casting

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/startScreenCastUseCase.png)

### UC2. Stoping Screen Casting

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/stopScreenCastUseCase.png)

### UC3. Accesing Screen Casting

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/startAccessScreenCastUseCase.png)

### UC4. Disconnecting from Screen Casting

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/stopAccessScreenCastUC.png)

### Reference Use Cases : Connection Between Server and Client

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/connectionServerClientUC.png)

### Reference Use Cases : Sending Message from Server to Client

![class diagram](docs/diagrams/out/__WorkspaceFolder__/diagrams/sendingMessageUC.png)