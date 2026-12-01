# Train-Coach-Management-System
TRAIN COACH MANAGEMENT SYSTEM (C LANGUAGE)
==========================================

Student: Naman Sharma
Project: Train Coach Management System
Programming Language: C
DSA Concepts: Doubly Linked List and Circular Linked List

FEATURES
--------
1. Add a coach with coach number, type, capacity and booked seats.
2. Delete a coach by coach number.
3. Search for a coach.
4. Display coaches from first to last (Doubly Linked List forward traversal).
5. Display coaches from last to first (Doubly Linked List backward traversal).
6. Visit coach numbers repeatedly in circular order (Circular Linked List traversal).
7. Update the booked-seat count and show available seats.
8. Count the total coaches.

HOW THE DATA STRUCTURES ARE USED
--------------------------------
Doubly Linked List (DLL):
- Each coach node stores coach number, coach type, capacity, booked seats,
  a previous pointer and a next pointer.
- The head points to the first coach and tail points to the last coach.
- The previous and next links allow forward and backward traversal.
- Adding and deleting at the tail/head are supported by pointer updates.

Circular Linked List (CLL):
- A second linked list stores coach numbers in the same order.
- The last CLL node points back to the first node instead of NULL.
- This allows continuous circular coach inspection/traversal.
- Adding or deleting a coach updates both lists.

COMPILE AND RUN (Windows - GCC / MinGW)
---------------------------------------
Open Command Prompt or VS Code terminal in the project folder:
    gcc train_coach_management.c -o train_coach_management.exe
    train_coach_management.exe

COMPILE AND RUN (Linux / macOS)
-------------------------------
    gcc train_coach_management.c -o train_coach_management
    ./train_coach_management

TIME COMPLEXITY
---------------
- Add coach: O(n) because duplicate checking and CLL tail search are used.
- Delete coach: O(n) because the coach must be searched in both lists.
- Search coach: O(n).
- Display forward/backward: O(n).
- Circular traversal for k visits: O(k).
- Count coaches: O(n).
