# UML Diagrams: Online Library Management System

## 2.1 Use Case Diagram
- **Actors:** User (generalized), Member, Librarian, Administrator, and Payment Gateway (external system).
- **Relationships:** Generalization for login across roles; `<<include>>` for `Verify Membership` in `Borrow Book` and `Reserve Book`; `<<extend>>` for `Calculate Fine` during late `Return Book`.

## 2.2 Class Diagram
- **Core classes:** Abstract `User`, `Librarian`, `Member`, `Administrator`, `Book`, `Loan`, `Reservation`, and `Fine`.
- **Key design decisions:** Inheritance avoids duplicating shared user fields/auth; `Loan` acts as an association class storing borrow/due/return dates; composition links `Loan` to `Fine` (`1` to `0..1`).

## 2.3 Activity Diagram (Borrow Book)
- Swimlanes for **Member**, **Library System**, and **Librarian**.
- Decision checks cover membership validity, unpaid fines/loan limits, and book availability, followed by parallel fork/join updates (`Create loan record` and `Mark book unavailable`).

## 2.4 Sequence Diagram (Return Book & Calculate Fine)
- Lifelines: `:Member`, `:Librarian`, `:LibrarySystem`, `:Loan`, `:Book`, and `:Fine`.
- Uses an `alt` fragment (`[daysLate > 0]` vs. `[else]`) to send either a fine notice or a plain return receipt.