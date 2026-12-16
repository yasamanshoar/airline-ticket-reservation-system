# Project Overview

## 1. Introduction

The Airline Ticket Reservation and Sales System is an academic software analysis and design project that models the main processes of an online airline agency.

The project focuses on flight search, ticket reservation, ticket purchasing, payment processing, and ticket issuance.

## 2. System Actors

The system consists of three primary actors:

- **User:** Searches for flights, reserves and purchases tickets, makes payments, and manages personal profile information.
- **Operator:** Registers flights, confirms reservations, and manages tickets.
- **Website Administrator:** Manages operators, transactions, reports, expenses, and service categories.

## 3. Main Functional Requirements

- Flight information registration and management.
- Customer information management.
- Flight search by name, number, origin, and destination.
- Seat availability and reservation monitoring.
- Reserved and sold ticket tracking.
- Automatic availability updates after reservation and sales operations.
- Sales invoice and financial record management.
- Banking payment gateway connectivity.

## 4. Main Reservation Scenario

1. The user accesses the system.
2. The user searches for a flight.
3. The system displays available flight options.
4. The user selects a flight.
5. The selected ticket is added to the shopping cart.
6. The user reviews and confirms the reservation.
7. The system registers the reservation.
8. The user makes the payment.
9. The system generates the invoice and ticket.
10. The transaction is finalized.
11. The user receives the invoice and issued ticket.

## 5. Alternative and Exception Scenarios

The analysis considers several alternative and exceptional conditions:

- No matching flight is found.
- A system error occurs during reservation registration.
- The reservation cannot be registered.
- The customer has insufficient card balance.
- Communication with the banking system fails.
- A system error occurs during invoice or ticket issuance.

## 6. Conceptual Data Model

The conceptual model identifies the following main entities:

- Online Support
- User
- Payment
- Hotel
- Reservation
- Flight
- Tour
- Origin / Destination

The model describes relationships between these entities, including one-to-many relationships.

## 7. Modeling Approach

The project uses UML diagrams to represent the system from different perspectives:

- Use Case Diagram
- Class Diagram
- Sequence Diagram
- Collaboration Diagram
- State Machine Diagram
- Activity Diagram

These diagrams collectively describe the system's actors, structure, interactions, states, and workflows.

## 8. Scope Note

Although the broader agency model contains tour and hotel entities and related operational use cases, the primary focus of this project is the analysis and design of the airline ticket reservation and sales subsystem.
