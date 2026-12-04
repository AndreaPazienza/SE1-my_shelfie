# MyShelfie Networked Board Game

Final project for the Software Engineering course at Politecnico di Milano. The project implements a networked version of the MyShelfie board game with an RMI client-server architecture and a terminal UI, developed in Java. The repository contains the source code, the executables and the project documentation.

---

## Overview

The goal of this project was to develop a distributed implementation of the MyShelfie board game, focusing on correct game rules, turn management and resilience to client disconnections. The application follows the Model-View-Controller pattern, with Java RMI for the communication between the server and the clients.

The game runs in the terminal, using ANSI colors to render the board and the personal shelves, and the game model reaches 91% line coverage with JUnit tests.

---

## Project Structure

- `MyShelfie/`: Contains the source code and the tests.
  - `src/main/java/`: Contains the Java source code.
    - `MODEL/`: Contains the game domain model.
    - `CONTROLLER/`: Contains the classes that manage the game logic and coordinate the model and the view.
    - `VIEW/`: Contains the TUI that renders the game state in the terminal.
    - `Distributed/`: Contains the distributed architecture and the Java RMI communication.
    - `Listeners/` and `Errors/`: Contain the event listeners and the custom exceptions.
    - `App.java`, `AppClient.java` and `AppServer.java`: Start the application, the client and the server.
  - `src/main/resources/PersonalGoals.json`: Personal goal cards of the game.
  - `test/java/`: Contains the JUnit tests of the model, the controller and the view.
- `Deliverables/`: Contains the project documentation and the executables.
  - `MyShelfieServer.jar` and `MyShelfieClient.jar`: Executables of the server and the client.
  - `UML/` and `SequenceDiagrams/`: Contain the UML class diagrams and the sequence diagrams.
  - `JavaDoc/`: Contains the generated Javadoc documentation.
  - `TestCoverage.png`: Test coverage results.
  - `Rulebook.pdf`: Official game rules.
- `pom.xml`: Maven configuration.

---

## How to Run

1. On the server machine, run `java -jar Deliverables/MyShelfieServer.jar` and enter the IP address where the server will be reachable on port 1068.
2. On each client machine, run `java -jar Deliverables/MyShelfieClient.jar`.
3. Enter the server IP address to join the game.

The TUI works best in a terminal that supports ANSI escape codes; otherwise, it falls back to plain text with slot names.

---

## Documentation

- [UML diagrams](Deliverables/UML)
- [Sequence diagrams](Deliverables/SequenceDiagrams)
- [Javadoc](Deliverables/JavaDoc)
- [Test coverage](Deliverables/TestCoverage.png)
- [Game rules](Deliverables/Rulebook.pdf)

---

## Technologies

- Java
- Java RMI
- JUnit
- Maven

---

## License

This project is released under the [MIT License](LICENSE).

---

## Notes

This project was developed as part of the Software Engineering course at Politecnico di Milano. The code and documentation are provided for educational purposes.

---

## Acknowledgements

This project was developed in collaboration with [Rubin Ronchieri Byrd](https://github.com/RubV18), [Gabriele Proverbio](https://github.com/GabrieleProverbio) and [Alessio Tagab](https://github.com/alessiotagab). This repository is a fork of the [original team repository](https://github.com/RubV18/ing-sw-2023-ronchieri-proverbio-tagab-pazienza).  
MyShelfie is a board game by Cranio Creations.
