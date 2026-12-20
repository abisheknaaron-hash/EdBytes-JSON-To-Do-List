# EdBytes Milestone 4 – JSON To-Do List

## Project Overview
A simple command-line to-do list application built using Python. It allows users to add tasks, view tasks, and mark tasks as completed. All tasks are stored in a JSON file so they remain available between program runs.

## Features
- Add new tasks.
- Display all tasks with numbering.
- Show `[x]` for completed tasks and `[ ]` for pending tasks.
- Mark tasks as completed using their task number.
- Save task changes automatically in `tasks.json`.
- Reject blank task titles.
- Validate non-numeric and out-of-range task numbers.
- Handle a missing JSON file without crashing.

## Requirements
- Python 3.10 or newer.
- No external libraries required.

## How to Run

Open the terminal in the project folder.

**List tasks:**
```bash
python todo.py list
```

**Add a task:**
```bash
python todo.py add Water the sample plants
```

**Complete a task:**
```bash
python todo.py done 4
```

## Testing
The following tests were completed successfully:

1. Listed existing tasks.
2. Added a new task and verified it was saved.
3. Marked a task as completed and verified its status.
4. Tested a blank task title.
5. Tested a non-numeric task number.
6. Tested an out-of-range task number.
7. Renamed `tasks.json` temporarily and verified that the program displayed an empty list instead of crashing.
8. Restored the original JSON file and verified that all saved tasks remained intact.

## Files
- `todo.py` – Main Python application.
- `tasks.json` – Stores task data.
- `how-to-run.md` – Running instructions.
- `session-evidence.txt` – Terminal session showing task addition and completion.

## What I Learned
I learned how to use Python's JSON module to store and retrieve data between program runs. I also learned how to validate command-line inputs and handle a missing file gracefully.