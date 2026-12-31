```markdown
# Student Information Management System (SIMS) — Version 7.0

A menu-driven C console application for managing student records, calculating course grade statistics, tracking session-wide GPA metrics, and exporting records to a text file.

## Features

* **Add Student:** Captures Student ID, full name, and GPA (`0.00`–`4.00`) with input validation against empty or malformed entries.
* **Automatic Academic Standing:** Classifies each student based on their GPA.
* **Course Grade Entry & Analytics:** Records 5 course grades (`0`–`100`) and computes the average, highest, and lowest scores.
* **File Export:** Saves the current student summary and recorded grades to `student_records.txt`.
* **Session Statistics:** Tracks total students entered, cumulative average GPA, and total Honors students for the current run.

## Academic Standing Criteria

| GPA Range | Standing |
| :--- | :--- |
| `3.50 – 4.00` | Honors |
| `2.00 – 3.49` | Good Standing |
| `1.00 – 1.99` | Academic Probation |
| `0.00 – 0.99` | Academic Suspension |

## Prerequisites

* A C compiler such as **GCC** or **Clang**

## Compilation & Usage

1. **Compile the program:**
   ```bash
   gcc main.c -o sims

```

*(Replace `main.c` with your actual source filename.)*

2. **Run the executable:**
```bash
./sims

```


*(On Windows, run `sims.exe`.)*

## Menu Options

| Option | Action |
| --- | --- |
| `1` | **Add Student** — Enter Student ID, name, and GPA. |
| `2` | **Display Student** — View the current student summary and grade statistics (if entered). |
| `3` | **Enter Grades** — Input 5 course grades (`0–100`). |
| `4` | **Save Student Record** — Export the current record to `student_records.txt`. |
| `5` | **Exit** — Terminate the program. |
| `6` | **Display Statistics** — View total students entered, average GPA, and Honors count. |

## Output File Format (`student_records.txt`)

When Option `4` is selected, the program writes the active student's data line by line:

```text
<Student ID>
<Student Full Name>
<GPA>
<Academic Standing>
<Grade 1>
<Grade 2>
<Grade 3>
<Grade 4>
<Grade 5>

```

*(Grades are included only if Option `3` has been completed.)*

## Author

* **Alex P. Rodriguez** 

