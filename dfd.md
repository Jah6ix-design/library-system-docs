# Data Flow Diagrams: Online Library Management System

## 3.1 Level 0 (Context) DFD
- Models `0 Online Library Management System` as a single process interacting with **Member**, **Librarian**, **Administrator**, and **Payment Gateway**.

## 3.2 Level 1 DFD
- Decomposes the system into processes `1.0 Search & Borrow`, `2.0 Return & Fine`, `3.0 Book Management`, `4.0 Member Management`, and `5.0 Reporting & Administration`.
- Uses data stores `D1 Books`, `D2 Members`, `D3 Loans`, `D4 Fines`, `D5 Reservations`, and `D6 Users/Settings`.

## Balancing Rule
Every data flow entering or leaving Process 0 in Level 0 matches a Level 1 process with the same external entity and direction, with no added external flows; data stores appear only inside Level 1.
Note: Every Level 0 external data flow is preserved in Level 1.
Verified against Level 0 context flows.
