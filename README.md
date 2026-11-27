<!--
  Indian Railway Booking System
  Repository: https://github.com/rajeevbaraila2007-lab/Indian-Railway-Booking-System
-->

<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/0/07/Ministry_of_Railways_India.svg" alt="Ministry of Railways, Government of India emblem" width="360" />
  <h1>Indian Railway Booking System</h1>
  <p><strong>A Python-based railway reservation simulator with passenger booking, simulated payment, PNR generation, ticket cancellation and an admin dashboard.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python 3" />
    <img src="https://img.shields.io/badge/Storage-JSON-orange" alt="JSON storage" />
    <img src="https://img.shields.io/badge/Interface-Command%20Line-lightgrey" alt="Command line interface" />
    <img src="https://img.shields.io/badge/Project-Educational-success" alt="Educational project" />
    <img src="https://img.shields.io/badge/Status-Development-informational" alt="Development status" />
  </p>
</div>

<p align="center">
  <img src="assets/railway-banner.png" alt="Illustrative Indian passenger train at a railway station during sunset" width="100%" />
</p>

> **Disclaimer:** This is an independent educational project inspired by railway reservation workflows. It is **not an official Indian Railways or IRCTC application**, is not connected to railway systems, does not issue valid railway tickets, and does not process real payments. The railway emblem above is used for visual context only; this project is not endorsed by or affiliated with the Ministry of Railways.

---

## Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-project-objectives)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Application Architecture](#-application-architecture)
- [Booking Workflow](#-booking-workflow)
- [Project Structure](#-project-structure)
- [Data Model](#-data-model)
- [Getting Started](#-getting-started)
- [Running the Application](#-running-the-application)
- [Application Menu](#-application-menu)
- [Sample Train Data](#-sample-train-data)
- [Business Rules and Validation](#-business-rules-and-validation)
- [Current Limitations](#-current-limitations)
- [Future Enhancements](#-future-enhancements)
- [Learning Outcomes](#-learning-outcomes)
- [Contributing](#-contributing)
- [License](#-license)
- [Credits and Attribution](#-credits-and-attribution)

## 🚆 Project Overview

The **Indian Railway Booking System** is a menu-driven Python application that simulates the core flow of a basic railway reservation process. It allows a user to view available trains, reserve seats for one or more passengers, confirm a simulated payment, receive a randomly generated 10-digit PNR, save a text ticket, retrieve booking details, and cancel a reservation.

An administrative menu option supports adding trains and viewing summary information such as train count, booking count, confirmed bookings, cancelled bookings, and simulated revenue.

Train and booking records are stored locally in JSON files. This makes the project suitable for learning Python functions, lists and dictionaries, file handling, JSON serialization, validation, and basic application workflows.

## 🎯 Project Objectives

1. Build a simple reservation workflow using Python.
2. Store and retrieve train and booking records using JSON files.
3. Support single-passenger and multiple-passenger bookings.
4. Check available seats before accepting a booking.
5. Demonstrate a payment-confirmation step without processing real money.
6. Generate a unique-within-the-current-booking-file 10-digit PNR.
7. Support cancellation and restore the booked passenger count to train availability.
8. Provide a basic admin summary of trains and bookings.

## ✨ Features

### Passenger-facing functions

| Feature | What it does | Implemented behavior |
|---|---|---|
| View trains | Lists available train records | Shows number, name, source, destination, seats and fare |
| Book ticket | Reserves for one or more passengers | Collects passenger name and age |
| Seat availability | Checks requested passenger count | Rejects non-positive counts and requests above available seats |
| Fare calculation | Calculates total booking fare | `passenger_count × train_fare` |
| Simulated payment | Demonstrates payment confirmation | UPI, Debit Card or Net Banking choice, followed by yes/no confirmation |
| PNR generation | Creates a booking reference | Random 10-digit number checked against existing booking records |
| Ticket output | Saves a text ticket | Writes a `.txt` file under `tickets/` |
| Booking history | Looks up a reservation | Retrieves the booking by PNR |
| Cancellation | Changes booking status | Marks the booking as `Cancelled` and restores seats when the train record exists |

### Admin functions

| Feature | What it does |
|---|---|
| Add train | Adds a train after basic input validation and duplicate train-number check |
| Admin dashboard | Displays total trains, total bookings, confirmed bookings, cancelled bookings and simulated revenue |
| Train summary | Displays each train's number, name and available seats |

### Local persistence

- `data/trains.json` stores train records.
- `data/bookings.json` stores reservation records.
- `tickets/<PNR>.txt` stores a readable ticket copy.
- The program creates the `data/` and `tickets/` directories when initializing the application.
- Sample train data is written only when the train file does not already exist; existing data is not automatically reset.

## 🧰 Technology Stack

| Technology | Usage |
|---|---|
| Python 3 | Main programming language |
| `os` | Directory creation and file path handling |
| `json` | Reading and writing JSON records |
| `random` | Generating candidate PNR numbers |
| Jupyter Notebook | Notebook-based development and execution |
| JSON files | Lightweight local persistence |

**Third-party packages:** None are required by the current notebook. The implementation uses Python standard-library modules only.

## 🏗️ Application Architecture

The current notebook is a single-file, function-based application. Its logical components are:

```text
                  ┌──────────────────────────────┐
                  │       main() / Menu          │
                  └──────────────┬───────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
┌───────────────┐       ┌────────────────┐       ┌─────────────────┐
│ Train Module  │       │ Booking Module │       │ Admin Functions │
│ view / add    │       │ book / cancel  │       │ dashboard       │
└───────┬───────┘       └───────┬────────┘       └────────┬────────┘
        │                       │                         │
        └───────────────────────┼─────────────────────────┘
                                ▼
                    ┌────────────────────────┐
                    │ JSON Persistence Layer │
                    │ trains.json            │
                    │ bookings.json          │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │ Ticket File Generator  │
                    │ tickets/<PNR>.txt      │
                    └────────────────────────┘
```

## 🔄 Booking Workflow

The following flowchart represents the booking path implemented in the notebook. A booking is saved and seats are reduced only after the simulated payment confirmation succeeds.

```mermaid
flowchart TD
    A([Start]) --> B[Initialize data folders and JSON files]
    B --> C[Display main menu]
    C --> D[Select Book Ticket]
    D --> E[Load and display trains]
    E --> F[Enter train number]
    F --> G{Train exists?}
    G -- No --> X[Show train not found]
    G -- Yes --> H[Enter passenger count]
    H --> I{Count valid and seats available?}
    I -- No --> Y[Show validation message]
    I -- Yes --> J[Collect passenger names and ages]
    J --> K{Passenger details valid?}
    K -- No --> Y
    K -- Yes --> L[Calculate total fare]
    L --> M[Choose payment method]
    M --> N{Simulated payment confirmed?}
    N -- No --> O[Stop booking without saving]
    N -- Yes --> P[Generate 10-digit PNR]
    P --> Q[Create booking record]
    Q --> R[Reduce available seats]
    R --> S[Save bookings.json and trains.json]
    S --> T[Generate PNR text ticket]
    T --> U([Booking complete])
    X --> V([Return to menu])
    Y --> V
    O --> V
```

### Cancellation workflow

```mermaid
flowchart TD
    A([Start cancellation]) --> B[Enter PNR]
    B --> C[Load bookings and trains]
    C --> D{PNR found?}
    D -- No --> E[Show invalid PNR]
    D -- Yes --> F{Already cancelled?}
    F -- Yes --> G[Show already cancelled]
    F -- No --> H[Set status to Cancelled]
    H --> I[Find associated train]
    I --> J{Train record exists?}
    J -- Yes --> K[Restore passenger count to available seats]
    J -- No --> L[Skip seat restoration]
    K --> M[Save booking and train JSON files]
    L --> M
    M --> N[Display simulated refund amount]
    E --> O([Return])
    G --> O
    N --> O
```

## 📁 Project Structure

The repository currently contains the original notebook. The structure below is the recommended target layout as the project is organized further. `main.py` is a suggested standalone entry point and must be created from the notebook code before the command below can be used.

```text
Indian-Railway-Booking-System/
│
├── README.md
├── railwaybookingsystem.ipynb
├── main.py                    # Optional standalone version to create
├── requirements.txt
├── .gitignore
│
├── assets/
│   └── railway-banner.png
│
├── data/
│   ├── trains.json            # Created at first run if absent
│   └── bookings.json          # Created at first run if absent
│
└── tickets/
    └── <PNR>.txt              # Generated after confirmed booking
```

## 🗃️ Data Model

### Train record

A train record uses the following fields:

```json
{
  "number": 12951,
  "name": "Mumbai Rajdhani",
  "source": "Mumbai",
  "destination": "New Delhi",
  "seats": 100,
  "fare": 1500
}
```

### Booking record

A booking record uses these fields:

```json
{
  "pnr": "1234567890",
  "train_number": 12951,
  "train_name": "Mumbai Rajdhani",
  "source": "Mumbai",
  "destination": "New Delhi",
  "passengers": [
    {
      "name": "Sample Passenger",
      "age": 25
    }
  ],
  "amount": 1500,
  "status": "Confirmed"
}
```

The values above are illustrative examples, not live train or passenger data.

### Ticket text file

After a successful booking, the application writes a text file named after the PNR. It includes the PNR, train name and number, route, passenger names and ages, total fare, and booking status.

## 🚀 Getting Started

### Prerequisites

- Python 3 installed on your computer.
- A terminal / Command Prompt, or Jupyter Notebook / JupyterLab.
- Git is optional if you want to clone the repository.

Check Python:

```bash
python --version
```

### Clone the repository

```bash
git clone https://github.com/rajeevbaraila2007-lab/Indian-Railway-Booking-System.git
cd Indian-Railway-Booking-System
```

### Run the notebook

1. Open `railwaybookingsystem.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. If using a local Jupyter environment, make sure the notebook's working directory is the project root so the `data/` and `tickets/` folders are created in the expected location.
3. Run the code cell containing the application.

### Run as a Python script (after creating `main.py`)

The current uploaded artifact is a Jupyter notebook, not a separate `main.py` file. To run a standalone script, copy the application code into `main.py`, save it in the repository root, and execute:

```bash
python main.py
```

### Dependencies

No third-party packages are required for the current implementation. `requirements.txt` may therefore remain empty or contain a comment explaining that the Python standard library is used.

## 🖥️ Application Menu

The notebook displays this menu:

```text
================================
   INDIAN RAILWAY BOOKING SYSTEM
================================

1. View Trains
2. Add Train (Admin)
3. Book Ticket
4. Cancel Ticket
5. Booking History
6. Admin Dashboard
7. Exit
```

| Option | Function | Description |
|---:|---|---|
| 1 | `view_trains()` | Displays available train records |
| 2 | `add_train()` | Adds a train record |
| 3 | `book_ticket()` | Books one or multiple passengers |
| 4 | `cancel_ticket()` | Cancels a booking using PNR |
| 5 | `booking_history()` | Displays details for a supplied PNR |
| 6 | `admin_dashboard()` | Displays train and booking statistics |
| 7 | Exit | Ends the menu loop |

## 🚉 Sample Train Data

The notebook creates these two sample records when `data/trains.json` does not exist:

| Train Number | Train Name | From | To | Initial Seats | Fare per Passenger |
|---:|---|---|---|---:|---:|
| 12951 | Mumbai Rajdhani | Mumbai | New Delhi | 100 | ₹1,500 |
| 12952 | New Delhi Express | New Delhi | Ahmedabad | 80 | ₹900 |

These are static demonstration records in the program. They are not live schedules, current availability, or official fares.

## ✅ Business Rules and Validation

The current code includes the following basic checks:

- A train number cannot be duplicated when adding a train.
- Train name, source and destination cannot be empty.
- Seat count and fare must be positive when adding a train.
- Passenger count must be greater than zero and no greater than the train's available seats.
- Passenger name must not be empty and age must be greater than zero.
- A booking is persisted only when the user confirms the simulated payment.
- A candidate PNR is checked against the PNRs already stored in the booking file.
- An already-cancelled booking cannot be cancelled again.
- Cancellation restores the number of passenger seats to the matching train record, when that train record is found.

## ⚠️ Current Limitations

This section is important because the project is a learning simulator, not a production reservation platform.

- No connection to IRCTC, Indian Railways systems, live schedules, or live seat inventory.
- No actual payment gateway; payment is only a menu choice and confirmation prompt.
- The cancellation message displays a simulated refund amount; no money is transferred.
- No user registration, login, administrator authentication, or role-based access control.
- No journey date, departure time, arrival time, coach, class, berth, or seat-number allocation.
- No waitlist, RAC, quota, chart preparation, or real reservation rules.
- Data is stored in local JSON files rather than a transactional database.
- No locking or transaction mechanism for simultaneous users.
- The PNR is randomly generated and checked only against the existing local booking records; it is not an official railway PNR.
- The program uses `os.getcwd()` for its base directory, so run it with the project root as the working directory to keep data files in the intended location.
- The current notebook has a single main code cell; the modular directory layout is a proposed future organization, not the current implementation.

**Privacy:** Do not commit real passenger names, ages, contact details, payment details, or personal booking records to a public repository. Use sample data only.

## 🛠️ Future Enhancements

Potential next steps for expanding the project:

### Application and user experience

- Convert the notebook into modular Python files.
- Add a graphical interface or a web interface using Flask, Django, or FastAPI.
- Add search by source and destination.
- Add journey dates and train timings.
- Add coach/class selection and seat or berth allocation.
- Add PDF ticket generation.

### Data and reliability

- Migrate JSON storage to SQLite, PostgreSQL, or another database.
- Add structured logging and clearer exception handling.
- Add unit tests for booking, cancellation, fare calculation, and seat restoration.
- Add safer atomic updates and transaction handling.
- Improve PNR generation and persistence constraints.

### Security and integrations

- Add secure authentication and authorization before exposing admin functions.
- Protect personal data and avoid storing sensitive payment information.
- Integrate a payment provider only in a properly secured application and test environment.
- Use authorized, documented APIs for any future external railway integration.

## 🎓 Learning Outcomes

This project provides practice with:

- Python functions and modular program design.
- Conditional statements and loops.
- Lists and dictionaries for structured records.
- User input and basic validation.
- File and directory handling with `os`.
- JSON serialization and deserialization with `json`.
- Random number generation and duplicate checking.
- Breaking a real-world-inspired workflow into smaller functions.
- Maintaining related records across train, booking, and ticket files.

## 🤝 Contributing

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make your changes and add or update tests where appropriate.
4. Run the application and verify the relevant workflow.
5. Commit your changes: `git commit -m "Add your feature"`.
6. Push your branch and open a Pull Request.

For substantial changes, describe the problem, the proposed solution, and any limitations.

## 📄 License

No license has been selected for this repository yet. Add a `LICENSE` file before granting others explicit permission to reuse, modify, or distribute the source code. Until then, do not assume the repository is open-licensed merely because it is public.

## 🙏 Credits and Attribution

- **Project code and implementation:** This repository's author.
- **Railway emblem:** [Ministry of Railways India.svg on Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Ministry_of_Railways_India.svg). The file page describes the emblem's source and public-domain status; official insignia may still be subject to separate usage restrictions. The emblem is included for identification/context and does not imply endorsement.
- **Banner image:** Original illustrative image generated for this project README and stored in `assets/railway-banner.png`.

---

<div align="center">
  <p><strong>Indian Railway Booking System</strong></p>
  <p>Built with Python · Designed for learning · Inspired by railway reservation workflows</p>
  <p><a href="https://github.com/rajeevbaraila2007-lab/Indian-Railway-Booking-System">View Repository</a></p>
</div>
