
# 🚆 Railway Reservation System (C++)

A console-based **Railway Reservation System** developed in C++ as part of the **Object-Oriented Programming (OOPs) Lab** coursework. This project simulates core railway ticket booking operations, passenger record management, and train inquiry features using modular object-oriented design.

---

## ✨ Key Features

- **Train Information & Search:** View available trains along with train numbers, routes (Source to Destination), timings, and seat availability.
- **Ticket Booking:** Book tickets by entering passenger details (Name, Age, Gender, Seat/Class preference) and generate booking confirmation.
- **Ticket Cancellation:** Cancel previously booked tickets and update seat availability automatically.
- **View Booking / Passenger Details:** Check reservation status and booked ticket records.
- **Menu-Driven Console Interface:** Simple and interactive terminal menu for smooth navigation.

---

## 🧠 OOPs Concepts Implemented

This project demonstrates the practical application of fundamental **Object-Oriented Programming** principles in C++:

1. **Classes & Objects:** Separate entities (such as Train, Passenger, and Reservation/Ticket) are modeled using classes and instantiated as objects.
2. **Encapsulation & Data Hiding:** Sensitive data members (like seat counts, passenger details, and ticket IDs) are kept `private` or `protected` and accessed safely through `public` member functions.
3. **Abstraction:** Internal implementation details of booking, seat allocation, and record updates are hidden behind clean user-facing menu methods.
4. **Constructors & Destructors:** Used for initializing default values of train seats, booking status, and object states upon creation.
5. **Modularity & Member Functions:** Code is divided into well-structured functions for input, display, search, booking, and cancellation.

---

## 🛠️ Tech Stack

- **Language:** C++ (Standard C++11 or later)
- **Compiler:** GCC (`g++`) / MinGW / Clang
- **Tools:** VS Code / Code::Blocks / Dev-C++

---

## 🚀 How to Compile and Run

Follow these steps to run the project locally on your system:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Harxit31/Railway_reservation_System.git](https://github.com/Harxit31/Railway_reservation_System.git)
   cd Railway_reservation_System

2. **Compile the C++ Source file:**
    ```bash
      g++ railway_reservation_System.cpp -o railway

4. **On Windows (Command Prompt / PowerShell):**
     ```bash
      railway.exe

5. **On Linux / macOS / Git Bash:**
   ```bash
   ./railway
   
