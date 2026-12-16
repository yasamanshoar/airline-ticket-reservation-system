# Airline Ticket Reservation and Sales System

**UML-Based Analysis and Design of an Online Airline Agency System**

## Project Overview

This project focuses on the analysis and design of an online airline agency system, with particular emphasis on flight ticket reservation and sales.

The system is designed to support the process of searching for flights, managing reservations, purchasing tickets, processing payments, and issuing tickets. It also defines administrative and operator workflows for managing flights, reservations, customers, and financial transactions.

The project was developed as an academic software engineering project using UML modeling techniques and Rational Rose.

## Problem Statement

The purpose of this project is to model an online airline agency system that provides customers with a structured process for searching, reserving, and purchasing flight tickets.

The proposed system also defines administrative functions for managing operators, transactions, reports, expenses, and service categories.

The analysis identifies the main system actors, functional requirements, entities, and interactions required to support the reservation and ticket sales process.

## Project Scope

The main focus of this project is the flight ticket reservation and sales subsystem.

The original conceptual model also includes entities such as tours and hotels as part of the broader online travel agency domain. However, the primary scope of this project is limited to airline ticket reservation and sales rather than implementing a complete travel booking platform.

## System Actors

The system includes three main actors:

### 1. User
The user interacts with the system to:
- Log in and log out.
- Request flight ticket reservations.
- Select and purchase tickets.
- Make payments.
- Change or cancel tickets.
- Edit profile information.
- View relevant service details.

### 2. Operator
The operator is responsible for managing operational activities, including:
- Logging in and out.
- Registering flights.
- Registering tours within the broader agency model.
- Confirming reservations.
- Managing tickets.

### 3. Website Administrator
The administrator supervises and manages the system through the following functions:
- Managing operators.
- Managing financial transactions.
- Reviewing system reports.
- Managing expenses and invoices.
- Managing service categories.
- Logging in and out.

## Functional Requirements

The main functional requirements identified during the analysis include:

1. Registering and managing flight information, including flight name, flight number, cabin classes, origin, destination, stopovers, and pilot information.
2. Registering and maintaining customer and flight information.
3. Monitoring available, reserved, and sold seat capacity based on flight date and time.
4. Viewing the number of reserved and sold tickets.
5. Automatically updating reservation and ticket availability information after reservation or purchase operations.
6. Maintaining sales invoices and financial records.
7. Searching for flights by flight name, origin, destination, and flight number.
8. Supporting connection to a banking payment gateway.

## Reservation and Ticket Sales Workflow

The proposed reservation and ticket sales process consists of the following main steps:

1. The user enters the online system.
2. The user searches for a desired flight.
3. The system displays matching available flights.
4. The user selects a flight.
5. The selected ticket is added to the shopping cart.
6. The user reviews and confirms the reservation.
7. The system registers the reservation.
8. The user proceeds with payment.
9. The system processes the payment and generates the invoice and ticket.
10. The transaction is finalized.
11. The user receives the invoice.
12. The issued ticket is delivered to the user.

The analysis also considers alternative scenarios, including unavailable flights, reservation failures, insufficient payment balance, banking communication errors, and system errors during ticket issuance.

## UML Diagrams

The system is documented using several UML diagrams to represent its structure, behavior, and interactions.

| Diagram | Purpose |
|---|---|
| Use Case Diagram | Identifies system actors and their interactions with the system. |
| Class Diagram | Represents the main system classes, attributes, and relationships. |
| Sequence Diagram | Illustrates the chronological interactions between system objects. |
| Collaboration Diagram | Describes communication and relationships between interacting objects. |
| State Machine Diagram | Represents the possible states and transitions of system objects. |
| Activity Diagram | Models the workflows and sequence of activities within the system. |

### Main Conceptual Classes

The conceptual class model includes the following entities:

- Online Support
- User
- Payment
- Hotel
- Reservation
- Flight
- Tour
- Origin / Destination

The model defines relationships between these entities, including one-to-many relationships involving online support, users, payments, reservations, tours, flights, and destinations.

## Tools and Technologies

- Rational Rose
- Unified Modeling Language (UML)
- Object-Oriented Analysis and Design (OOAD)

## Project Limitations

- This repository documents the analysis and design of the proposed system.
- The project scope primarily focuses on flight ticket reservation and sales.
- Tours and hotels appear in the broader conceptual model but are not the primary focus of the project.
- Payment gateway integration is specified as a system requirement; this documentation does not claim that a live banking integration was implemented.
- The diagrams represent the proposed system design rather than a deployed commercial booking platform.

## Academic Context

This project was completed as part of an academic software engineering assignment to practice requirements analysis, system modeling, and object-oriented design using UML.
