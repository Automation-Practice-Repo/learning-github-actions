# Advanced Stage - Mini Project: Contact Book

Build a contact book with file persistence.

## Requirements
1. Add, view, update, delete contacts (name, phone, email).
2. Save contacts to JSON file.
3. Load contacts from JSON on startup.
4. Handle errors gracefully.
5. Use a class to encapsulate contact logic.

## Starter Code
```python
import json
import os

class ContactBook:
    def __init__(self, filename='contacts.json'):
        self.filename = filename
        self.contacts = {}
        self.load()
```
