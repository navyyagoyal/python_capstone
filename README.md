# Productivity Management System Using Python

A Python-based productivity tracker that helps a user manage daily tasks and understand how productive they are. It stores tasks in a CSV file, analyses them with **Pandas**, and visualises the results with **Matplotlib**.

## Features

1. **Add Task**: task name, description, category, priority (High/Medium/Low), due date and status
2. **View and Manage Tasks**: display all tasks, search, update details or status, delete tasks
3. **Save Task Records**: tasks are stored in `tasks.csv` so they remain after the program closes
4. **Productivity Analysis (Pandas)**: total, completed, pending and in-progress tasks, completion percentage, category-wise counts, priority distribution
5. **Charts (Matplotlib)**:
   - Pie chart: completed vs pending tasks
   - Bar chart: tasks by category
   - Bar chart: tasks by priority
   - Line chart: task completion over time
6. **Exception Handling**: invalid date, incorrect priority, missing task file, invalid menu choice, incorrect records in the data file

## Project Phases

| Phase | Work done |
|-------|-----------|
| 1. Planning | Task fields and program flow decided |
| 2. Implementation | Add, update, delete, search, display; CSV storage |
| 3. Analysis | Pandas statistics and Matplotlib charts |
| 4. Testing | Correct and incorrect inputs tested with exception handling |
| 5. Final Submission | Documentation, screenshots, sample data and charts |

## Technologies Used

- Python 3
- Pandas
- Matplotlib
- Google Colab / Jupyter Notebook

## Files

| File | Description |
|------|-------------|
| `Productivity_Management_System.ipynb` | Google Colab notebook (run cell by cell) |
| `productivity_management_system.py` | Python program version |
| `tasks.csv` | Saved task records (created on first run) |
| `charts/` | Generated chart images |

## How to Run

### Google Colab
1. Go to [colab.research.google.com](https://colab.research.google.com) and choose **File > Upload notebook**.
2. Upload `Productivity_Management_System.ipynb`.
3. Click **Runtime > Run all**.

### Python (local)
```bash
pip install pandas matplotlib
python productivity_management_system.py
```

## Sample Output

```
========= PRODUCTIVITY REPORT =========
Total Tasks      : 5
Completed Tasks  : 2
Pending Tasks    : 2
In Progress      : 1
Completion Rate  : 40%

Category-wise Tasks:
Academic         : 3
Project          : 1
Personal         : 1
=======================================
```

## Sample Tasks

| Task | Category | Priority | Deadline | Status |
|------|----------|----------|----------|--------|
| Complete Python assignment | Academic | High | 5 Dec | Completed |
| Prepare for Maths test | Academic | High | 6 Dec | Pending |
| Complete ML project | Project | Medium | 8 Dec | In Progress |
| Read a book | Personal | Low | 10 Dec | Pending |
| Revise SQL | Academic | Medium | 7 Dec | Completed |

## Error Handling

| Situation | Behaviour |
|-----------|-----------|
| Invalid date | Message asking for `YYYY-MM-DD` format |
| Incorrect priority | Message listing High, Medium, Low |
| Task file does not exist | Starts with an empty task list |
| Invalid menu choice | Asks for a number from 1 to 8 |
| Incorrect records in file | Bad rows are skipped with a warning |

## Author

Your Name | BCA (AI and Data Science)
