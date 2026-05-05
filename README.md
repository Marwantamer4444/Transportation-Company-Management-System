# Transportation Company Management System

A Java-based transportation reservation system built for an Object-Oriented Programming project. The application supports passenger registration and booking, employee accounts, manager trip administration, driver trip assignment, and simple file-based storage.

## Overview

This project models the daily operations of a transportation company. Users can register as passengers or employees, log in with saved credentials, book available trips, view existing bookings, and manage trip records depending on their role.

The main application flow is implemented as a console program in `TransportationCompanySystem.java`. The project also includes an early Swing GUI prototype for registration and login screens.

## Features

### Passenger

- Register with a generated passenger ID.
- Log in using saved credentials.
- View available trips.
- Book one-way or round-trip tickets.
- View previous bookings.
- Delete an existing booking.

### Manager

- Register and log in as a manager.
- Add new trip details.
- Assign trips to registered drivers.
- Delete trip records.
- View trip reports.

### Driver

- Register and log in as a driver.
- View trips assigned by a manager.

## OOP Concepts Used

- **Inheritance:** `Passenger` and `Employee` extend `User`; `Manager` and `Driver` extend `Employee`.
- **Encapsulation:** User, trip, and driver data are stored in private fields with getters and setters.
- **Composition:** `Trip` uses a `Vehicle` object to describe transportation type.
- **Abstraction through roles:** Passenger, manager, and driver behavior is separated by class and login flow.

## Project Structure

```text
.
├── src/
│   ├── TransportationCompanySystem.java
│   ├── User.java
│   ├── Passenger.java
│   ├── Employee.java
│   ├── Manager.java
│   ├── Driver.java
│   ├── Trip.java
│   ├── Vehicle.java
│   ├── MainFrame.java
│   ├── LoginPage.java
│   ├── WelcomePage.java
│   └── registration.java
├── passenger_credentials.txt
├── manager.txt
├── Driver.txt
├── trip details.txt
├── passtrips.txt
└── CSE111 - Project2024.pdf
```

## Data Files

The system stores data in plain text files:

| File | Purpose |
| --- | --- |
| `passenger_credentials.txt` | Passenger usernames, passwords, and generated IDs |
| `manager.txt` | Manager usernames, passwords, IDs, and role labels |
| `Driver.txt` | Driver usernames, passwords, IDs, and role labels |
| `trip details.txt` | Trip records, prices, seats, vehicles, and assigned drivers |
| `passtrips.txt` | Passenger booking history |

## File Formats

Passenger credentials:

```text
username:password:passengerId
```

Employee credentials:

```text
username:password:employeeId:role
```

Trip details:

```text
tripId:source:destination:type:price:numberOfStops:vehicleType:availableSeats:driverUsername:driverId
```

Passenger bookings:

```text
username:tripId:bookingDate:source:destination:tripType
```

## Requirements

- Java Development Kit (JDK) 8 or later
- IntelliJ IDEA, VS Code, Eclipse, or any Java-compatible IDE
- Terminal or command prompt

## How to Run

From the project root, compile the source files:

```bash
javac -d out src/*.java
```

Run the console application:

```bash
java -cp out TransportationCompanySystem
```

If you are using IntelliJ IDEA, open the project and run:

```text
src/TransportationCompanySystem.java
```

## Sample Login Credentials

You can use the existing sample data to test the system.

### Passenger

```text
Username: marwan
Password: 123
```

### Manager

```text
Username: adel
Password: 1234
```

### Driver

```text
Username: ahmed
Password: 1234
```

## Main Menu Flow

```text
1. Register
2. Login
3. Exit
```

After login, available actions depend on the user role:

- Passengers can book, view, and delete bookings.
- Managers can add trips, delete trips, and view reports.
- Drivers can view their assigned trips.

## Notes

- The application depends on the text files being available in the project root.
- Trip booking decreases the available seat count in `trip details.txt`.
- The Swing classes are included as a GUI prototype, but the main working flow is the console application.
- Passwords are stored as plain text because this is an academic project. A production system should use secure password hashing and a database.

## Future Improvements

- Replace text files with a relational database.
- Add input validation for dates, prices, seats, and duplicate usernames.
- Improve the Swing GUI and connect it to the full business logic.
- Add automated tests for registration, login, booking, and trip management.
- Add secure password storage.

## Authors

Transportation Company Management System  
Object-Oriented Programming Project
