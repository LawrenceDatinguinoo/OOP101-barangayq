<div align="center">

# BarangayQ

### Smart Queue Management System for Barangay

**OOP101 – Object-Oriented Programming**
Information Technology Department · First Semester, AY 2026-2027
Section **IT-2113** · Team **Barangay Q** · Team No. **7**

![Java](https://img.shields.io/badge/Language-Java-orange)
![Platform](https://img.shields.io/badge/Platform-Console-lightgrey)

</div>

---

## Table of Contents

- [Project Background](#project-background)
- [Objectives](#objectives)
- [Features](#features)
- [Target Users](#target-users)
- [OOP Concepts Applied](#oop-concepts-applied)
- [Proposed Classes](#proposed-classes)
- [UML Class Diagram](#uml-class-diagram)
- [Program Flow](#program-flow)
- [Getting Started](#getting-started)
- [Development Schedule](#development-schedule)
- [Expected Output](#expected-output)
- [Project Limitations](#project-limitations)
- [Team & Responsibilities](#team--responsibilities)
- [Approval](#approval)

---

## Project Background

Residents of many barangays still wait in long, unorganized lines to get basic services such as barangay clearances, certificates of residency, and to file complaints. Names are often written on paper lists, there is no clear order for senior citizens, persons with disabilities (PWD), and pregnant residents, and no one can tell how long the wait will be. Residents sometimes leave and return several times, or find out at the counter that they are missing a requirement.

This affects residents who need barangay documents for work, school, or government transactions, and barangay staff who must manage the crowd manually. It is important to solve because long waiting times waste the time of residents, delay the services of the barangay, and are especially hard on those who need priority.

**BarangayQ** addresses this by managing the queues digitally and showing residents how long they will wait.

---

## Objectives

### General Objective

To develop a Java-based application that will manage separate queues for barangay services, give priority to senior citizens, PWDs, and pregnant residents, and show estimated waiting times so that residents are served in an organized and timely manner.

### Specific Objectives

- Provide separate queues for barangay clearance, residency certificate, and complaints.
- Apply priority handling for senior citizens, PWDs, and pregnant residents.
- Compute and display an approximate waiting time for each waiting ticket based on queue position, assumed service time, and counter availability.
- Allow barangay staff to select counters and call, skip, and complete tickets.
- Generate reports on the average waiting time and the number of residents served per service.

---

## Features

| Feature | Description |
|---|---|
| **Priority Queue Classification** | The system keeps a separate queue for each service (Barangay Clearance, Certificate of Residency, and Complaints). When a resident gets a ticket, the system checks the resident's category: Regular, Senior Citizen, PWD, or Pregnant. Priority residents receive a priority ticket and are placed ahead of regular tickets in the same queue, while tickets with the same priority level are still served in the order they arrived (first-come, first-served). |
| **Estimated Waiting Time Engine** | The system displays an estimated waiting time for waiting tickets based on queue position, fixed assumed service times, and open and busy counters. These estimates are approximate and may change when priority tickets arrive or counters change status. |
| **Counter Staff Management Dashboard** | A staff menu where barangay personnel select and open a counter, view the waiting list for their service, and use the Call Next, Completed, and Skipped options. The counter menu shows the status of the counter and the ticket currently being served, and the waiting list shows the tickets still in line. |
| **Service Reporting & Analytics** | The system records when each ticket was issued, called, and finished, including completed and skipped tickets. From these records it generates summary reports such as the average waiting time per service, the number of residents served per service, the number of skipped tickets, and the number of priority residents served. The number of regular residents served can be derived by subtracting priority residents served from the total served. Average waiting time is measured from ticket issuance to calling and includes all called tickets, including those still being served or later skipped. These reports can help staff review service activity during the current session. |
| **Staff Login and Sign-up** | Barangay staff create an account using a staff code and log in with a username and password before they can manage counters or view reports. |
| **Ticket Tracking, Cancellation, and Display Board** | Residents can track their ticket by ticket number to see its position, status, and estimated waiting time. They can cancel a waiting ticket from the resident menu; tickets already serving or finished cannot be cancelled. They can also view a display board showing what each counter is serving and the waiting line per service. The waiting line shows ticket numbers only, with no resident names. Priority tickets show a generic *Priority* tag instead of the specific category. |

---

## Target Users

| Target User | How They Will Use the System |
|---|---|
| **Senior Citizens** | A resident selects a service, enters their name, and selects the Senior Citizen category. The age prompt then requires an age from 60 to 120 before a priority ticket is issued and placed ahead of waiting regular tickets for that service. |
| **Pregnant Woman** | A pregnant resident selects a service, enters their name and age, and chooses the Pregnant category. The system marks the ticket as priority and displays its number, queue position, and an estimated waiting time. |
| **Person With Disabilities** | A resident selects PWD when prompted for their category. The system places the priority ticket ahead of regular tickets waiting for the same service. Any verification of eligibility is handled separately by barangay staff and is outside the application. |
| **Regular Residents** | A regular resident chooses *Get a ticket* from the main menu, selects the needed service (Barangay Clearance, Certificate of Residency, or Complaints), enters their name and age, and chooses the Regular category. The system issues a standard ticket with a queue number and an estimated waiting time. The ticket is placed behind all priority tickets but is still served in the order it arrived among regular tickets. |
| **Barangay Staff** | Barangay staff log in through the Staff Portal, select a counter, open it if necessary, and view the waiting list for its service. They use the Call Next, Complete, and Skip options to process each ticket, while the console shows the ticket currently being served and the number of tickets still waiting. |
| **Barangay Administrator** (Secretary / Captain) | Authorized barangay officials may log in as staff to view reports on queue activity, average waiting times, and residents served. The current application does not have a separate administrator role. |

---

## OOP Concepts Applied

| OOP Concept | How It Is Used |
|---|---|
| **Classes and Objects** | The system is modeled using classes that represent real things in a barangay queue. `Resident`, `RegularResident`, `PriorityResident`, `Ticket`, `Counter`, `Staff`, `QueueManager`, and `BarangayQApp` are the main classes. Objects are created from the appropriate concrete classes while the program runs. |
| **Methods** | Each class has methods that perform its tasks. Examples include `issueTicket()`, `callNext()`, `skipCurrent()`, `completeCurrent()`, `getEstimatedWait()`, and `getAverageWaitMillis()` in `QueueManager`. `BarangayQApp` uses `showReport()` to display the report. |
| **Encapsulation** | Several class attributes are `private` and are accessed through methods. For example, `Resident` validates the name and age, and `Staff` validates the username and password when an object is created. Some setters and returned collections remain mutable and can be strengthened in future revisions. |
| **Inheritance** | `Resident` is an abstract parent class that holds the common data of every resident (name and age). `RegularResident` and `PriorityResident` extend `Resident` and reuse its attributes and validation. `PriorityResident` adds the priority type (Senior, PWD, or Pregnant). |
| **Polymorphism** | The subclasses of `Resident` override `getPriorityLevel()` and `getCategory()`. `QueueManager` can then handle all residents as `Resident` objects, and the correct version of the method runs depending on whether the resident is regular or priority. |
| **Abstraction** | `Resident` is declared as an abstract class with the abstract methods `getPriorityLevel()` and `getCategory()`, which each subclass must implement. The details of sorting the queue and computing the waiting time are hidden inside `QueueManager`. |
| **Exception Handling** | The console menus validate inputs and use `try-catch` blocks to handle invalid values. `NumberFormatException` is caught when numeric input cannot be parsed, and the input helpers prompt again for invalid menu choices, out-of-range ages, and empty names. Constructors can throw `IllegalArgumentException` for invalid values, which the application code catches and displays as an error message. |
| **Arrays / Data Handling** | Arrays are used for fixed-size data, such as the list of service names, the set of counters for different services, and the fixed estimated service times. A dynamic `ArrayList` stores the waiting tickets of each service because tickets are added and removed frequently. Loops search tickets, determine priority insertion positions, and compute totals and average waiting times. |

---

## Proposed Classes

| Class | Purpose | Main Attributes | Main Methods |
|---|---|---|---|
| `BarangayQApp` | Main class that contains the `main()` method, displays the console menus for the Resident Portal and Staff Portal, and connects the other classes. | `manager`, `scanner`, `staffAccounts`, `STAFF_CODE` | `main()`, `getTicket()`, `trackTicket()`, `showDisplayBoard()`, `staffPortal()`, `staffSignUp()`, `staffLogin()`, `showReport()` |
| `Ticket` | Represents a queue ticket issued to a resident. A single `Ticket` class is used for both regular and priority residents. | `ticketNumber`, `serviceType`, `resident`, `status`, `timeIssued`, `timeCalled`, `timeFinished` | `getTicketLabel()`, `getPublicLabel()`, `wasCalled()`, `getWaitedMillis()`, `setStatus()` |
| `QueueManager` | Core class that manages the separate queues for each service. | `clearanceQueue`, `residencyQueue`, `complaintQueue`, `allTickets`, `counters[]`, `lastNumber[]`, `SERVICE_NAMES[]`, `SERVICE_CODES[]`, `AVERAGE_MINUTES[]` | `issueTicket()`, `callNext()`, `skipCurrent()`, `completeCurrent()`, `getEstimatedWait()`, `getQueue()`, `findTicket()`, `getAverageWaitMillis()` |
| `Counter` | Represents a service window operated by barangay staff and the ticket it is currently serving. | `counterNumber`, `serviceType`, `open`, `currentTicket` | `setOpen()`, `isOpen()`, `setCurrentTicket()`, `getCurrentTicket()`, `isBusy()`, `getStatusText()` |
| `Resident` | Abstract parent class for residents. `RegularResident` and `PriorityResident` extend `Resident`; `PriorityResident` stores the selected priority type. | `Resident`: `name`, `age`<br>`PriorityResident`: `priorityType` | `getName()`, `setName()`, `getAge()`, `setAge()`, `getPriorityLevel()`, `getCategory()`, `toString()` |
| `Staff` | Represents a staff account used to log in to the staff portal. Report calculations are handled by `QueueManager` and displayed by `BarangayQApp`. | `fullName`, `username`, `password` | `getFullName()`, `getUsername()`, `checkPassword()`, `isValidUsername()`, `isValidPassword()` |

---

## UML Class Diagram

The diagram below shows the eight main classes of BarangayQ, including their attributes, methods, and relationships.

![BarangayQ UML class diagram](barangayq-class-diagram.svg)

[View the full-size UML class diagram](barangayq-class-diagram.svg)

---

## Program Flow

### A. Resident Workflow

1. **Service Selection** — Residents visiting the barangay select the specific service they require from the system.
2. **Information Input** — The user enters their name and age. They can enter `0` or choose the cancel option during ticket entry to return to the main menu without getting a ticket.
3. **Resident Status Selection** — The user selects their queue classification, either as a Regular Resident or a Priority Resident (specifically categorized under Senior Citizen, PWD, or Pregnant).
4. **Ticket Generation** — Upon form submission, the system issues a digital queue ticket displaying the ticket number, requested service, current queue position, and estimated wait time.
5. **Queue Tracking & Monitoring** — Users monitor their real-time status through the *Track My Ticket* section or cancel a waiting ticket through *Cancel my ticket*.

### B. Staff Workflow

1. Existing staff authenticate via username and password (three-attempt limit), while new staff register using a staff code, unique username, and password.
2. The system loads the staff menu, displaying service counters for ticket calling and counter status management.
3. A service counter is selected by the staff member.
4. The next queued ticket for the counter's designated service is called.
5. Following resident assistance, the ticket is marked as complete or skipped.
6. Queue reports are accessed, displaying total tickets issued, served, skipped, waiting, currently being served, priority tickets served, completed services, and average service time.
7. The staff member logs out or exits the portal upon completion of tasks.

---

## Getting Started

### Prerequisites

- **Java Development Kit (JDK)** installed (`javac` and `java` available on your PATH)
- Any terminal or command prompt
- Optional: an IDE such as VS Code, IntelliJ IDEA, or Eclipse

### Run the Application

```bash
# 1. Clone the repository
git clone https://github.com/LawrenceDatinguinoo/OOP101-barangayq.git
cd OOP101-barangayq

# 2. Compile the source files
javac *.java

# 3. Run the program
java BarangayQApp
```

> The application is console-based. All menus are navigated by typing the number of the option and pressing **Enter**.

> **Note:** Tickets, queues, reports, and staff accounts are kept in memory only and are cleared once the program closes.

---

## Development Schedule

| Week | Activity | Expected Output |
|---|---|---|
| 1 | Planning and requirements | Project proposal |
| 2 | System and class design | Class / UML diagram |
| 3 | Initial coding | Basic classes |
| 4 | Feature development | Working features |
| 5 | OOP implementation | Completed OOP features |
| 6 | Testing and debugging | Tested application |
| 7 | Documentation and presentation | Final project |

---

## Expected Output

The team expects to produce a functional Java queue management application for barangay services.

The completed application will be a **console-based Java program** that uses text menus. Residents can request and track tickets and view a display board, while logged-in staff can manage counters, call, complete, or skip tickets, and view reports. The system manages separate service queues, prioritizes eligible resident categories, and displays estimated waiting times. The application demonstrates appropriate use of Java and object-oriented programming concepts.

---

## Project Limitations

- The application is console-based and runs as a single-process queue simulation. There are no SMS or online notifications.
- No real-time connection between several computers, and no online or mobile version.
- No printing of actual barangay clearances or certificates.
- No payment processing for document fees.
- Only sample resident data should be used; this prototype is not intended for production use with real personal data.
- Tickets, queues, reports, and newly created staff accounts are stored in memory only and are lost when the application closes. Ticket numbers restart when the program is reopened.
- Waiting times are estimates based on fixed service-time values and counter availability; they may change as queue conditions change.
- The application does not verify the resident's selected priority category.
- Staff authentication uses sample accounts and a shared staff code and is not production-grade security. Passwords are stored as plain text in memory and are visible when typed.
- The system supports only three services and four counters. Priority tickets are always served first, so regular tickets may wait longer when many priority tickets arrive. Skipped tickets cannot be recalled, and there is no limit on the number of tickets one person can take.

---

## Team & Responsibilities

| Member | SR Code | GitHub | Role |
|---|---|---|---|
| Datinguinoo, Mark Lawrence M. | 25-07534 | [@LawrenceDatinguinoo](https://github.com/LawrenceDatinguinoo) | Project Leader |
| Valenzuela, Christian Dave G. | 25-05150 | [@cdvalenzuela-dev](https://github.com/cdvalenzuela-dev) | Lead Programmer |
| Gayeta, Brando A. | 25-07423 | [@lallavid](https://github.com/lallavid) | System / Design Lead |

**All members** — Documentation

---

## Repository Contents

The repository contains the source code, `README`, documentation, UML / class diagram, screenshots, and other required project files.

- **Repository name:** OOP101-barangayq
- **Link:** https://github.com/LawrenceDatinguinoo/OOP101-barangayq

---

## Approval

**Prepared by:**

| Name | Signature |
|---|---|
| Mark Lawrence M. Datinguinoo | <img src="assets/sig-mark.png" width="120" alt="Mark Lawrence Signature"> |
| Christian Dave G. Valenzuela | <img src="assets/sig-christian.png" width="120" alt="Christian Signature"> |
| Brando A. Gayeta | <img src="assets/sig-brando.png" width="120" alt="Brando Signature"> |

**Project Status:** ☐ Approved  ☐ Approved with Revisions  ☐ Revise and Resubmit

**Approved by:**

**Mr. JURIEL U. COMIA**
Instructor, OOP101
Date Signed: _________________

---

<div align="center">
<sub>OOP101 – Object-Oriented Programming · Information Technology Department · AY 2026-2027</sub>
</div>
