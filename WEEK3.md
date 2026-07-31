
# Week 3 – Dashboard Development and Reporting

**Project:** Wi-Fi Security Audit Tool  
**Domain:** Cyber Security  
**Duration:** Day 11 to Day 15  
**Technology:** Python, Flask, SQLite, HTML, CSS

---

## Day 11 – Understanding Wireless Interface Detection

### Objective
Explore wireless network interface detection and understand the requirements for live Wi-Fi scanning.

### Work Completed
- Studied wireless network interface detection.
- Inspected available network interfaces in Kali Linux.
- Checked network interface configuration.
- Explored wireless scanning requirements.
- Reviewed the live scan functionality.
- Investigated wireless adapter availability in VirtualBox.

### What I Learned
- Network interfaces.
- Wireless interface detection.
- Linux networking commands.
- Requirements for live Wi-Fi scanning.
- Difference between wired and wireless network interfaces.

### Challenges Faced
The VirtualBox environment exposed an Ethernet interface but did not provide a wireless interface through `iw dev`.

### Solution
Inspected the available network interfaces and identified the need for a compatible wireless adapter or suitable hardware passthrough for actual wireless scanning.

### Daily Progress
Investigated wireless interface availability and identified the limitation affecting live scanning in the virtual machine.

---

## Day 12 – Developing the Flask Dashboard

### Objective
Create a web-based dashboard to display wireless security audit information.

### Work Completed
- Studied the basics of Flask.
- Prepared the Flask application.
- Created the dashboard structure.
- Connected the dashboard with the audit application.
- Added the dashboard route.
- Started the local Flask development server.
- Opened the dashboard through `http://127.0.0.1:5000`.

### What I Learned
- Flask framework.
- Basic web application development.
- Localhost and web server concepts.
- Frontend and backend communication.

### Challenges Faced
Connecting the existing Python audit functionality with the web-based dashboard.

### Solution
Used Flask routes to connect the dashboard with the application's backend functionality.

### Daily Progress
Successfully developed and launched the initial web dashboard.

---

## Day 13 – Integrating Dashboard with SQLite Database

### Objective
Connect the Flask dashboard with the SQLite database to display audit information.

### Work Completed
- Connected the Flask application with SQLite.
- Developed the `/api/audits` endpoint.
- Retrieved stored audit records.
- Displayed audit information through the dashboard.
- Checked the API response.
- Verified the database connectivity.

### What I Learned
- Flask API development.
- REST API fundamentals.
- JSON data handling.
- SQLite database connectivity.
- Backend and frontend integration.

### Challenges Faced
Retrieving database records and making them available to the dashboard in a structured format.

### Solution
Implemented the API endpoint to retrieve audit records and return them in JSON format.

### Daily Progress
Successfully connected the dashboard with the database through the API.

---

## Day 14 – Implementing PDF and CSV Reports

### Objective
Develop report generation and data export functionality.

### Work Completed
- Explored PDF generation using Python.
- Installed the ReportLab library.
- Implemented PDF audit report generation.
- Added CSV export functionality.
- Connected report generation with the audit records.
- Tested the generated reports.

### What I Learned
- PDF generation.
- ReportLab library.
- CSV file handling.
- Data export techniques.
- Report formatting.

### Challenges Faced
Generating structured reports from stored audit information.

### Solution
Used ReportLab for PDF generation and Python CSV functionality for exporting audit records.

### Daily Progress
Successfully implemented PDF report generation and CSV export features.

---

## Day 15 – Developing Dashboard Controls

### Objective
Improve dashboard usability by adding controls for performing audit-related actions.

### Work Completed
- Added the Sample Audit control.
- Added PDF report functionality to the dashboard.
- Added CSV export functionality.
- Connected dashboard controls with backend routes.
- Tested the dashboard actions.
- Checked the generated audit records.

### What I Learned
- Flask route integration.
- Dashboard interaction.
- Frontend and backend communication.
- Application testing.

### Challenges Faced
Ensuring that dashboard controls correctly triggered their respective backend functions.

### Solution
Connected the dashboard controls with the appropriate Flask routes and tested each action separately.

### Daily Progress
Successfully connected the dashboard controls with sample auditing and report generation features.

---

## Week 3 Summary

During the third week, I focused on developing the web dashboard, integrating SQLite and implementing reporting functionality.

### Major Achievements
- Investigated wireless interface detection.
- Identified VirtualBox wireless scanning limitations.
- Flask dashboard developed.
- Local web server configured.
- `/api/audits` endpoint implemented.
- SQLite database connected with dashboard.
- PDF report generation implemented.
- CSV export implemented.
- Dashboard controls connected.

**Outcome:** Developed a web-based dashboard with database connectivity and report generation features.
