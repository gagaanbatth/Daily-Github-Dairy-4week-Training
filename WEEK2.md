
# Week 2 – Core Development and Security Assessment

**Project:** Wi-Fi Security Audit Tool  
**Domain:** Cyber Security  
**Duration:** Day 6 to Day 10  
**Technology:** Python, Kali Linux, SQLite

---

## Day 6 – Developing the Wi-Fi Security Assessment Logic

### Objective
Develop the basic logic for evaluating wireless network security.

### Work Completed
- Started implementing the network security assessment functionality.
- Identified different wireless encryption protocols.
- Created rules for evaluating network security.
- Planned risk classification based on network configurations.
- Identified security conditions for different network types.

### What I Learned
- Security assessment techniques.
- Wireless encryption standards.
- Rule-based security evaluation.
- Basic risk identification.

### Challenges Faced
Deciding how to classify different wireless security configurations according to their security risks.

### Solution
Created separate evaluation rules for different network security protocols and configurations.

### Daily Progress
Developed the initial logic for wireless network security assessment.

---

## Day 7 – Implementing Risk Classification

### Objective
Create a system to classify wireless networks according to their security risks.

### Work Completed
- Implemented network risk classification logic.
- Added security evaluation for different encryption types.
- Identified high-risk wireless configurations.
- Added risk scores for network assessment.
- Prepared LOW, MEDIUM and HIGH risk categories.

### What I Learned
- Risk assessment.
- Security scoring.
- Classification techniques.
- Identifying insecure network configurations.

### Challenges Faced
Assigning suitable risk levels to different wireless network configurations.

### Solution
Used rule-based conditions to assign risk levels and corresponding security scores.

### Daily Progress
Implemented the basic risk classification and scoring functionality.

---

## Day 8 – Developing Sample Network Audit Functionality

### Objective
Develop sample network auditing functionality for testing the application.

### Work Completed
- Prepared sample wireless network records.
- Added WPA3, WPA2, WEP and open network examples.
- Implemented sample audit functionality.
- Tested security classification using sample networks.
- Checked the generated risk scores.

### Sample Network Records

| Network Name | Security Type | Risk Level | Risk Score |
|---|---|---|---|
| Modern_Network | WPA3 | LOW | 5 |
| College_Guest | WPA2 | LOW | 15 |
| Open_WiFi | Open | HIGH | 70 |
| Old_Router | WEP | HIGH | 80 |

### What I Learned
- Test data preparation.
- Sample-based application testing.
- Network security classification.
- Risk score evaluation.

### Challenges Faced
Testing the application without having access to multiple real wireless networks.

### Solution
Created sample network records representing different wireless security configurations.

### Daily Progress
Successfully developed and tested the sample network audit functionality.

---

## Day 9 – SQLite Database Integration

### Objective
Implement database functionality to store wireless security audit records.

### Work Completed
- Studied SQLite database fundamentals.
- Integrated SQLite with the Python application.
- Prepared the audit database structure.
- Implemented storage of audit records.
- Tested database insertion and retrieval.
- Reviewed stored network information.

### What I Learned
- Database management.
- SQLite integration.
- SQL queries.
- Data insertion and retrieval.
- Persistent data storage.

### Challenges Faced
Understanding how to store and retrieve audit information correctly.

### Solution
Used SQLite queries and Python database connectivity to manage audit records.

### Daily Progress
Successfully integrated SQLite for storing audit history.

---

## Day 10 – Developing the Command-Line Menu

### Objective
Create a user-friendly command-line interface for accessing application features.

### Work Completed
- Developed the main menu.
- Added the live scan option.
- Added the sample audit option.
- Added the audit history option.
- Added PDF report generation.
- Added CSV export functionality.
- Added the exit option.

### Main Menu

1. Live Scan
2. Sample Audit
3. View Audit History
4. Generate PDF Report
5. Export CSV
6. Exit

### What I Learned
- Python menu-driven programming.
- User input handling.
- Application navigation.
- Function integration.

### Challenges Faced
Organizing multiple application features into a single menu-driven program.

### Solution
Connected individual functions with the main menu and organized the application workflow.

### Daily Progress
Developed the main command-line menu and connected the available application options.

---

## Week 2 Summary

During the second week, I focused on developing the core Wi-Fi security assessment functionality and integrating database storage.

### Major Achievements
- Security assessment logic developed.
- Risk classification implemented.
- Risk scoring functionality added.
- Sample network auditing implemented.
- SQLite database integrated.
- Command-line menu developed.
- Main application features connected.

**Outcome:** Completed the core application development and basic database integration.
