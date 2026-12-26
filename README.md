# PERAK OS (Tkinter)

> A desktop-style launcher made with Tkinter, with web shortcuts, a translator and an employee database.

## Features

- Full-screen "desktop" with buttons for Google, GitHub, LinkedIn, WhatsApp, Twitter and a Windows 11 web demo
- Entertainment menu with YouTube, Instagram, Facebook and Telegram
- Translator and Wikipedia lookup
- Employee management screen backed by SQLite
- Turtle graphics "boot up" animation

## Files

- `os.py` - the full application
- `tkinter.py` - early version of the window
- `os.txt` - text file kept with the project
- `Employee.db` - employee database
- `thumb-1-1024x683.png` - image

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/tkinter-os.git
cd tkinter-os
```

`os.py` and `tkinter.py` have the same names as Python's own modules, which stops the program from starting. Rename them first:
```bash
git mv os.py perak_os.py
git mv tkinter.py perak_window.py
pip install translate wikipedia
python perak_os.py
```

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
