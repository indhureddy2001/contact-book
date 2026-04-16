# Contact Book

A simple contact book application built with Python dictionaries.

## Features

- Add new contacts (name, phone, email)
- Edit existing contacts
- Delete contacts
- Search contacts by name, phone, or email
- List all contacts alphabetically

## How it works

All contacts are stored in a single Python dictionary where each key is the contact's name and the value is a nested dictionary containing their details.

```python
contacts = {
    "Alice Tan": {"phone": "+65 9123 4567", "email": "alice@example.com"},
    "Bob Lim":   {"phone": "+65 8234 5678", "email": "bob@example.com"},
}
```

## Usage

```python
# Add a contact
add_contact("John Doe", phone="+1 234 567 8900", email="john@example.com")

# Edit a contact
edit_contact("John Doe", phone="+1 999 000 1111")

# Delete a contact
delete_contact("John Doe")

# Search contacts
results = search_contact("john")

# List all contacts
list_contacts()
```

## Run

```bash
python contact_book.py
```

## Project Structure

```
contact-book/
├── contact_book.py   # main application
└── README.md
```

## Requirements

- Python 3.x
- No external libraries needed
