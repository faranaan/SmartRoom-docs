# 🏗️ System Architecture

## 1. Tech Stack
This application is built using a modern **Decoupled Architecture**, ensuring a clean separation between the user interface and the server logic:

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | React + Vite + TypeScript | Responsive user interface styled with Tailwind CSS. |
| **Backend** | ASP.NET Core Web API 8.0 | Robust RESTful API server. |
| **Database** | SQL Server | Reliable relational data storage. |
| **ORM** | Entity Framework Core | Efficient data access and mapping management. |

---

## 2. High-Level Architecture Diagram
The system utilizes a **Client-Server pattern** where the Frontend communicates with the Backend via asynchronous HTTP Requests using JSON as the data exchange format.



---

## 3. Database Design (ERD)
The database schema is meticulously designed to support complex booking logic and a comprehensive audit trail for accountability.



### **Core Entities:**
1.  **Users**: Stores account credentials and permissions (**Roles**: Admin/Student).
2.  **Rooms**: Contains campus facility data (Name, Capacity, Current Status).
3.  **Bookings**: The primary transaction entity (Start Time, End Time, Current Status).
4.  **BookingLogs**: An audit table designed to record the lifecycle of a booking (e.g., Created → Approved/Rejected).

### **Relationships:**
* **User (1) to Many (M) Bookings**: A single user can create multiple reservation requests over time.
* **Room (1) to Many (M) Bookings**: A specific room can be reserved for various time slots.
* **Booking (1) to Many (M) BookingLogs**: Every status change in a booking generates a unique log entry for transparency and tracking.