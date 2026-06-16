Alumni Management System
A Python-based command-line application for managing alumni records efficiently. This system provides a complete CRUD (Create, Read, Update, Delete) interface for tracking alumni information with persistent data storage.
Table of Contents
Features
Prerequisites
Installation
Usage
Menu Options
Data Structure
File Structure
Screenshots
Future Enhancements
Contributing
License
Features
Add Alumni — Register new alumni with complete details (name, graduation year, department, contact info, current job, etc.)
View All Alumni — Display a formatted list of all registered alumni
Search Alumni — Find alumni by name, ID, department, or graduation year
Update Records — Modify existing alumni information
Delete Records — Remove alumni entries from the system
Data Persistence — All data is saved to a file and retained between sessions
Input Validation — Ensures clean and accurate data entry
User-Friendly Interface — Simple menu-driven command-line interface
Prerequisites
Python 3.6+ installed on your system
To check your Python version:
bash
python --version
or
bash
python3 --version
Installation
Clone or download this repository to your local machine:
bash
git clone https://github.com/YOUR_USERNAME/alumni-management-system.git
cd alumni-management-system
Ensure Python is installed (see Prerequisites above).
No additional packages required — this project uses only Python standard library modules.
Usage
Run the application using your terminal or command prompt:
bash
python alumni_management_system_corrected.py
or (on some systems):
bash
python3 alumni_management_system_corrected.py
Menu Options
Once the program starts, you will see a menu like this:
Table
Option	Action
1	Add New Alumni
2	View All Alumni
3	Search Alumni
4	Update Alumni Record
5	Delete Alumni Record
6	Exit
Simply type the number corresponding to your desired action and press Enter.
Data Structure
Each alumni record typically contains the following fields:
Table
Field	Description
Alumni ID	Unique identifier for each alumni
Full Name	Complete name of the alumni
Graduation Year	Year of graduation
Department	Academic department (e.g., CSE, ECE, Mechanical)
Email	Contact email address
Phone Number	Contact phone number
Current Job	Present occupation or company
Location	Current city/country
File Structure
plain
alumni-management-system/
│
├── alumni_management_system_corrected.py   # Main application file
├── alumni_data.txt                         # Data storage file (auto-generated)
└── README.md                               # This file
Note: The data file (alumni_data.txt or similar) is created automatically when you first add an alumni record. Do not delete it if you want to keep your data.
Future Enhancements
Possible improvements for future versions:
[ ] Graphical User Interface (GUI) using Tkinter or PyQt
[ ] Export data to CSV/Excel format
[ ] Database integration (SQLite/MySQL)
[ ] Alumni event management module
[ ] Email notification system
[ ] Password-protected admin access
Contributing
Contributions are welcome! If you'd like to improve this project:
Fork the repository
Create a new branch (git checkout -b feature-name)
Make your changes
Commit (git commit -m "Add feature")
Push to the branch (git push origin feature-name)
Open a Pull Request
License
This project is open-source. You are free to use, modify, and distribute it.
Author
Created as a learning project for Python programming and file handling concepts.
Happy Coding! 🎓
