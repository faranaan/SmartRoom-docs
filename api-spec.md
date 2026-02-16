# 🔌 API Specification

**Base URL:** `http://localhost:5000/api`  
**Authentication:** Bearer Token (JWT)

---

## 1. Authentication
* `POST /Auth/login` – Login for both students and administrators.
* `POST /Auth/register` – Register a new user account.

---

## 2. Dashboard (Statistics)
* `GET /Dashboard/admin` – **(Admin Only)** Retrieve total counts for users, rooms, and pending bookings.
* `GET /Dashboard/student` – **(Student Only)** Retrieve personal booking statistics for the logged-in user.

---

## 3. Rooms (Catalog)
* `GET /Rooms` – Fetch all available room data.
* `GET /Rooms/{id}` – Retrieve specific room details.
* `POST /Rooms` – **(Admin Only)** Add a new room to the system.
* `PUT /Rooms/{id}` – **(Admin Only)** Update existing room information.
* `DELETE /Rooms/{id}` – **(Admin Only)** Permanently remove a room.

---

## 4. Bookings (Reservations)
* `GET /Bookings` – **(Admin Only)** View all booking requests across the system.
* `GET /Bookings/my-bookings` – **(Student Only)** View the logged-in user's booking history.
* `GET /Bookings/room/{id}` – **(Schedule)** View the availability and schedule for a specific room.
* `POST /Bookings` – Create a new room booking request.
* `PUT /Bookings/{id}/status` – **(Admin Only)** Approve or Reject a specific booking status.
* `DELETE /Bookings/{id}` – **(Admin Only)** **(Hard Delete)** Permanently remove a booking record.

---

## 5. Audit Logs
* `GET /Bookings/room/{id}/logs` – **(Admin Only)** View the activity log history for a specific room (Audit Trail).