# How to run this pack

1. Install Python 3.10 or newer from python.org (free).
2. Open a terminal in this folder.
3. Run `python todo.py` (Windows: `py -3 todo.py`) to see the commands.
4. tasks.json holds three sample tasks so `list` has something to show once `load_tasks()` works.

Suggested test session after your changes:
- `python todo.py list`
- `python todo.py add Plan a weekend study timetable`
- `python todo.py done 2`
- `python todo.py done 9` and `python todo.py done two` should print clear messages.
- `python todo.py add` with no title should be refused.
- Rename tasks.json to tasks-backup.json, then run `list` again to test a missing file.

The sample tasks are invented. Do not put passwords, tokens or API keys in any code or JSON you share.
