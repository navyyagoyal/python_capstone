# Student Productivity Management and Analytics System

A Python-based task management application built in **Google Colab** for
students. It helps users organize academic, personal, and
project-related tasks, track deadlines and priorities, and review
productivity through reports and charts.

## Project Overview

The application uses a menu-driven interface inside a Google Colab
notebook. Users can add, view, search, update, and delete tasks. Task
records are stored in a CSV file so they can be loaded again in a later
session when Google Drive storage is enabled.

## Features

-   **Add tasks:** Record a task name, description, category, priority,
    due date, and status.
-   **View tasks:** Display all saved task records.
-   **Update tasks:** Edit task details, deadlines, priority, or status.
-   **Delete tasks:** Remove a selected task after confirmation.
-   **Search tasks:** Find tasks by task name or category.
-   **CSV file storage:** Save and reload task records.
-   **Productivity report:** Calculate total, completed, pending, and
    in-progress tasks, completion rate, category-wise counts,
    priority-wise counts, and overdue unfinished tasks.
-   **Data visualization:** Generate charts for completion status,
    category distribution, priority distribution, task completion over
    time, and status distribution.
-   **Input validation and exception handling:** Handle invalid dates,
    priorities, statuses, task IDs, menu choices, and file-reading
    errors.
-   **Testing:** Includes automated validation and boundary checks,
    along with a manual test plan.

## Technologies Used

-   Python
-   Google Colab
-   Pandas
-   Matplotlib
-   CSV file handling

## Getting Started

### 1. Open the notebook

Download `Student_Productivity_Management_System.ipynb` from this
repository and open [Google Colab](https://colab.research.google.com/).

In Colab, select **File → Upload notebook** and upload the `.ipynb`
file.

### 2. Run the notebook

Run the cells from top to bottom.

The notebook is configured to use Google Drive for persistent CSV
storage. When prompted, authorize Google Drive access. If you prefer
temporary Colab storage, change `USE_GOOGLE_DRIVE = True` to
`USE_GOOGLE_DRIVE = False` in the storage setup cell.

### 3. Load demonstration records

Run the sample-record cell if you want to use the five example tasks.
Sample records are added only when the task table is empty; existing
records are not intentionally replaced.

### 4. Start the application

Run the main-menu cell. Use the numbered menu to add, view, update,
delete, and search tasks, view the productivity report, generate charts,
reload the CSV file, or exit.

## Task Data Fields

  Field               Description
  ------------------- -------------------------------------------------------
  `task_id`           Unique task identifier
  `task_name`         Name of the task
  `description`       Optional task details
  `category`          Task category, such as Academic, Personal, or Project
  `priority`          High, Medium, or Low
  `due_date`          Task deadline
  `status`            Pending, In Progress, or Completed
  `created_date`      Date the task was added
  `completion_date`   Date the task was marked completed

## Project Workflow

1.  Collect task details from the user.
2.  Validate the entered information.
3.  Perform the selected task-management operation.
4.  Save the updated records in a CSV file.
5.  Use Pandas to calculate productivity measures.
6.  Use Matplotlib to display charts and trends.

## Repository Contents

-   `Student_Productivity_Management_System.ipynb` --- Complete Google
    Colab notebook containing the Python application, analysis, charts,
    and tests.
-   `README.md` --- Project overview and instructions.

The file `student_tasks.csv` is created when the application saves task
records. If Google Drive storage is enabled, it is saved in the
`MyDrive/Productivity_Capstone` folder.

## Testing

The notebook includes checks for valid dates, invalid date formats,
impossible dates, allowed priority and status values, an empty task
list, a 100% completion-rate boundary, and missing-file behaviour.

The notebook also documents manual tests for adding, searching,
updating, deleting, and entering an invalid menu choice. Run these tests
in Colab and capture the actual outputs for project evidence.

## Limitations

-   This is a single-user academic project, not a multi-user task
    platform.
-   CSV storage is intended for a small task dataset.
-   The completion-over-time chart requires tasks with recorded
    completion dates.
-   Google Drive persistence requires authorization in Google Colab.

## Author

Created as a Python capstone project for student task and productivity
management.
