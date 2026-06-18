# AUTO-ATTEND

## QR Code Based Attendance Management System

A Python-based Attendance Management System that uses **QR code scanning** to automatically mark student attendance, generate attendance reports, and notify parents via WhatsApp.

## Features

- 📷 Real-time QR code scanning using webcam
- ✅ Automatically marks students as Present
- ❌ Generates list of Absent students
- 📄 Creates daily attendance CSV report
- 📱 Sends WhatsApp notifications to parents
- 🚀 Fast CSV loading using caching (`lru_cache`)

---

## Project Structure

```
.
├── attendance sys.py      # Main application
├── student.csv            # Student database
├── attendance_YYYY-MM-DD.csv  # Generated attendance report
└── README.md
```

---

## Student CSV Format

The `student.csv` file should contain the following columns:

| S.No | Admission No | Student Name | Parent Phone Number |
|------|--------------|--------------|---------------------|
| 1 | 1111 | John Doe | +911234567890 |

Example:

```csv
1,1111,John Doe,+911234567890
2,1112,Jane Smith,+919876543210
```

---

## Requirements

Install the required Python libraries:

```bash
pip install opencv-python
pip install pyzbar
pip install pillow
pip install pywhatkit
```

### Additional Requirements

- Python 3.8+
- Webcam
- Google Chrome
- WhatsApp Web logged in
- Internet connection

---

## How It Works

1. Reads student information from `student.csv`.
2. Opens the webcam.
3. Scans QR codes continuously.
4. Matches scanned QR codes with Admission Numbers.
5. Marks students as Present.
6. Identifies Absent students.
7. Generates a CSV attendance report.
8. Sends WhatsApp messages to parents.

---

## Running the Project

```bash
python "attendance sys.py"
```

Press **ESC** to stop scanning and generate attendance.

---

## Output

An attendance report will be generated automatically:

```
attendance_2026-06-18.csv
```

Example:

```
Present Students
-------------------
John Doe,1111
Jane Smith,1112

Absent Students
-------------------
Alex,1113
```

---

## Technologies Used

- Python
- OpenCV
- Pyzbar
- Pillow
- CSV Module
- PyWhatKit
- Webcam QR Scanner

---

## Workflow

```
Student CSV
      │
      ▼
Load Student Data
      │
      ▼
Open Webcam
      │
      ▼
Scan QR Codes
      │
      ▼
Identify Students
      │
      ▼
Present / Absent List
      │
      ▼
Generate Attendance CSV
      │
      ▼
Send WhatsApp Notifications
```

---

## Future Improvements

- GUI using Tkinter or PyQt
- Database integration (MySQL/SQLite)
- Face Recognition attendance
- Email notifications
- Attendance statistics dashboard
- Multi-class support
- Cloud database integration
- Automatic QR code generation

---

## Known Limitations

- Requires active internet for WhatsApp messaging.
- WhatsApp Web must already be logged in.
- Uses webcam, so proper lighting is required.
- Duplicate QR scans are removed only after scanning completes.

---

## Authors

- Nikhil Utkarsha Marar Hari
- Apurvam Arya
- Shubham Gupta

---

## License

This project is intended for educational purposes. You are free to modify and improve it for academic or personal use.
