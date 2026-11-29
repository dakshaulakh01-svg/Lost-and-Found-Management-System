# Campus Lost and Found Management System
Course: 2026CSAE100 - Computational Thinking and Programming

## Project Description
A menu-driven console Python project to manage lost and found items on campus.
The system allows users to:
1. Report lost items (with name and contact number)
2. Report found items (with name and contact number)
3. Search through stored records using keywords
4. Run an automated matching algorithm to find potential matches
   (matches show the contact details of both people)
5. View database statistics

## Files Included
- `lost_and_found.py`: Main Python script.
- `lost_items.txt`: Storage file for lost items (created automatically on first run).
- `found_items.txt`: Storage file for found items (created automatically on first run).
- `README.md`: Project description and execution guide.

## How to Run
Run the following command in terminal:
```bash
python lost_and_found.py
```

Note: If you have old `lost_items.txt` / `found_items.txt` files from an earlier
version, delete them first. The new version stores name and contact columns.
