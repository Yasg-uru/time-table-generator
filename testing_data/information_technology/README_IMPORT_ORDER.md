Information Technology Demo CSV Data (End-to-End)

Use these files to demo a full working timetable generation flow for one department: Information Technology.

Import order
1. 01_programs_it.csv
2. 02_divisions_it.csv
3. 03_teachers_it.csv
4. 04_classrooms_it.csv
5. 05_courses_it.csv

Important notes
- Department value used everywhere is: Information Technology
- While generating timetable, select department = Information Technology, year = 1, semester = 1
- Teachers CSV is for Teachers Upload flow (/api/data/teachers/upload) and expects field name csvFile
- Other CSV files use the Import CSV buttons for their respective pages (/bulk-import routes)

Why this works
- Courses include assignedTeachers IDs matching imported teachers
- Courses now include session columns (theory/practical/tutorial), and backend bulk import maps them into valid course sessions
- Classrooms are marked available and include both Lecture Hall and Computer Lab types for mixed session needs
