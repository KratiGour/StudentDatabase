Student Enrollment Form – JsonPowerDB Micro Project
Project overview
This project is a web‑based Student Enrollment Form that stores student details in JsonPowerDB (JPDB) using only HTML, JavaScript, jQuery, and the jpdb-commons.js helper library.​
The form supports creating new records and updating existing records based on a unique Roll Number stored in the Student-table relation of the Studentdb database.​

Features
Single‑page HTML form with input fields for Roll No, Full Name, Class, Birth Date, Address, and Enrollment Date.​

Uses Roll No as the primary key and automatically checks if it already exists in the database via JPDB’s GET_BY_KEY API.​

Supports Save (PUT) for new students and Update (UPDATE) for existing students, with a Reset button that returns the form to its initial state.​

JsonPowerDB advantages
Lightweight, high‑performance, schema‑less JSON database accessible through REST APIs, which makes front‑end‑only projects easy to build.​

Supports multiple data models (document, key‑value, RDBMS‑like) and uses a fast indexing engine (PowerIndex) for quick reads and writes.​

Works well in serverless style setups where the browser calls the database directly using AJAX, reducing backend code and development time.​

How it works
On page load or Reset, only the Roll No field is enabled; all other fields and buttons are disabled.

When the user enters a roll number and leaves the field, the app sends a GET_BY_KEY request to JPDB to check if the record exists.

If the roll number is new, other fields and the Save and Reset buttons become active so the user can insert a new record.

If the roll number already exists, the form auto‑fills with existing data, locks the Roll No field, and enables Update and Reset so the user can modify the record.

All communication uses createPUTRequest, createGET_BY_KEYRequest, and createUPDATERecordRequest from jpdb-commons.js, executed via executeCommandAtGivenBaseUrl with synchronous AJAX for simplicity.​

Technologies used
Frontend: HTML5, CSS (basic styling), JavaScript, jQuery.​

Database: JsonPowerDB (Login2Xplore) with database Studentdb and relation Student-table configured with fields rollNo, fullName, class, birthDate, address, and enrollDate.​
