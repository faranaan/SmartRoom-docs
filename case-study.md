# 📚 Case Study: SmartRoom

## 1. Background & Problem Statement

### Background
Campus facilities are utilized for a wide range of academic activities (lectures, seminars, exams) and non-academic events (organizational meetings, student events). Currently, the reservation process is handled **manually**—through WhatsApp chats, physical logbooks, or disconnected Excel spreadsheets. This lack of integration leads to fragmented and decentralized data management.

### Key Problems
This manual environment creates several critical issues:
* **Scattered Data**: Booking information is easily lost or misplaced because it is not stored in a single, secured database.
* **Difficulty in Monitoring Status**: Students struggle to track whether their requests have been approved without repetitive follow-ups.
* **Poor Documentation**: The history of room usage is not well-documented, making it difficult to maintain accountability in case of facility damage.
* **Inadequate Evaluation**: There is no organized data available to evaluate and optimize the utilization of campus facilities.

---

## 2. The Solution: SmartRoom

**SmartRoom** was developed to digitize these manual processes into a centralized, web-based system. Below is the realization of application features based on the identified requirements:

### A. Room Booking Management
The system records the entire lifecycle of room reservation requests submitted by users.
* **Requirement**: Add, view list, view details, update, and delete data.
* **Implementation**:
    * **Students**: Can fill out a *Booking Request* form (Date, Start Time, End Time, Purpose).
    * **Admins**: Have access to a *Manage Bookings* menu to oversee all incoming requests.
    * **System Logic**: Automatic validation to prevent schedule conflicts (*double booking*).
    * **Edit/Delete**: Admins hold full authority to perform *Hard Deletes* on invalid or spam data.



### B. Status Management & Transparency
Every reservation has a clear status to ensure transparency for all parties.
* **Requirement**: View status, update status, and maintain a history of changes (optional).
* **Implementation**:
    * **Status Flow**: Default status is set to `Pending` ➝ Admins transition the status to `Approved` or `Rejected`.
    * **Dashboard**: Students can track their current status in **real-time** on their personal dashboard.
    * **Audit Logs**: The application automatically records status changes (e.g., *"Admin Budi updated status to Approved at 10:00 AM"*). This fulfills the optional requirement for change history tracking.

### C. History and Data Retrieval
The system allows managers to easily find specific information within large datasets.
* **Requirement**: Display history, search/filter, and sort data.
* **Implementation**:
    * **History**: A dedicated *History* menu is available on both student and admin dashboards.
    * **Search**: A responsive search bar to find reservations by user name or room name.
    * **Data Filtering**: Admins can filter data based on Status (e.g., displaying only `Pending` requests).
    * **Sorting**: Data can be sorted by Booking Date (Newest/Oldest) or Room Capacity.

---

## 3. Conclusion
SmartRoom successfully addresses manual data management issues by providing a transparent, centralized platform. All primary features (Data Recording, Status Management, and Retrieval) have been implemented and enhanced with advanced features such as **Audit Logs** and **Real-time Statistical Dashboards**.