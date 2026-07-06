# Smart Attendance System with Time Tracking
A dual-verification (RFID + face) attendance system with continuous presence tracking, automatic threshold-based absence marking, and period-based auto-reset.

## Components

- RFID & Face Verification** – Verifies student identity using an RFID card and face recognition.
- Presence Tracker** – Tracks how long each student stays in the classroom during a period.
- Period Manager** – Starts and ends attendance sessions based on the class timetable.
- Attendance Engine** – Marks students present or absent based on the required attendance duration.
- Database** – Stores student details, RFID mapping, timetables, and attendance records.
- Admin Dashboard** – Displays live attendance, reports, and allows manual updates if needed.


## Architecture                 |

- Set up the RFID reader and camera for student verification.

- Build the entry verification system using RFID and face recognition.

- Design the database for students, timetables, and attendance records.

- Develop a tracker to record each student's attendance time.

- *(Optional)* Add periodic face verification during class.

- Create a scheduler to manage attendance for each class period.

- Implement rules to mark students absent if they don't meet the minimum attendance time.

- Build an admin dashboard with live attendance and reports.

- Handle edge cases such as duplicate scans, camera failures, and manual attendance updates.
