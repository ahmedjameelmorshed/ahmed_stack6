# Sky Engineering Team Directory
## 5COSC021W Coursework 2 - Group 6

A Django web application for Sky's Engineering Department to manage and view internal engineering teams, departments, dependencies and more.

## Group Members
- Jonathan Chamberlain
- Sedra Elawi
- Ishaq Choudhury
- Munsar Mahamed
- Ahmed Morshed
- Uthman Ali

## Features
- Team directory with search and filters (department, manager, status)
- Team detail pages (members, repositories, skills, dependencies)
- Reports dashboard with PDF (WeasyPrint) and Excel (openpyxl) export
- Data visualisation with Bokeh charts
- User accounts (register, login, profile, update profile, change password)
- Admin dashboard with team management, user access and audit trail
- Django admin report generation for teams

## Setup Instructions

These steps are written for Windows and VS Code.

### Prerequisites

Install these before running the Django app:

1. Python 3
2. MSYS2 for the native libraries used by WeasyPrint

Download MSYS2 from:

```text
https://www.msys2.org/
```

Choose the `msys2-x86_64` installer for normal Intel/AMD Windows computers. Only choose `msys2-arm64` if the computer is a Windows ARM device.

During the MSYS2 installer:

1. Click `Next`.
2. Keep the default install folder:

```text
C:\msys64
```

3. Keep the default Start Menu folder.
4. Finish the installation.

### Install WeasyPrint Native Dependencies on Windows

WeasyPrint is installed by `requirements.txt`, but on Windows it also needs native Pango/GObject DLL files. Without these, this command can fail:

```powershell
python -c "from weasyprint import HTML; print('WeasyPrint + Pango OK')"
```

If the error mentions `libgobject-2.0-0`, install Pango through MSYS2.

1. Open `MSYS2 MSYS` from the Windows Start Menu.

   If you are looking inside `C:\msys64`, double-click the purple `msys2` application.

2. Run:

```bash
pacman -Syu
```

If MSYS2 says it needs to close the terminal, type `Y`, press Enter, close the window, then open `MSYS2 MSYS` again and run:

```bash
pacman -Syu
```

3. Open `MSYS2 MINGW64` from the Windows Start Menu.

   If you are looking inside `C:\msys64`, double-click the `mingw64` application. Do not use Git Bash for this step, because Git Bash does not include `pacman`.

4. Install Pango:

```bash
pacman -S mingw-w64-x86_64-pango
```

5. Close MSYS2.

6. In PowerShell or the VS Code terminal, set the DLL path for the current terminal:

```powershell
$env:WEASYPRINT_DLL_DIRECTORIES="C:\msys64\mingw64\bin"
```

7. Make the DLL path permanent for your Windows user:

```powershell
[Environment]::SetEnvironmentVariable("WEASYPRINT_DLL_DIRECTORIES", "C:\msys64\mingw64\bin", "User")
```

8. Close and reopen VS Code or your terminal.

9. Test WeasyPrint:

```powershell
python -c "from weasyprint import HTML; print('WeasyPrint + Pango OK')"
```

You should see:

```text
WeasyPrint + Pango OK
```

### First Time Setup

1. Open the project folder in VS Code:

```text
Stack6CW2-main
```

2. If using PowerShell, run this first:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```

3. Create a virtual environment:

```powershell
python -m venv venv
```

4. Activate the virtual environment. You should see `(venv)` appear in your terminal:

```powershell
.\venv\Scripts\activate
```

5. Install all dependencies:

```powershell
pip install -r requirements.txt
```

6. Confirm WeasyPrint works:

```powershell
python -c "from weasyprint import HTML; print('WeasyPrint + Pango OK')"
```

7. Apply database migrations:

```powershell
python manage.py migrate
```

8. Create a superuser (admin account):

```powershell
python manage.py createsuperuser
```

9. Run the development server:

```powershell
python manage.py runserver
```

10. Open your browser and go to:

```text
http://127.0.0.1:8000/
```

### Returning to the Project

1. Activate the virtual environment:

```powershell
.\venv\Scripts\activate
```

2. Run the server:

```powershell
python manage.py runserver
```

3. Open:

```text
http://127.0.0.1:8000/
```

### Stopping the Server

Press `Ctrl + C` in the terminal.

## Troubleshooting

- **ImportError: Couldn't import Django** - make sure your virtual environment is activated (`.\venv\Scripts\activate`)
- **SecurityError in PowerShell** - run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process` before activating the virtual environment
- **Command Prompt alternative** - click the `+` dropdown in the VS Code terminal and select Command Prompt, then run `Scripts\activate`
- **`pacman: command not found`** - you are probably using Git Bash. Open `MSYS2 MSYS` or `MSYS2 MINGW64` from the Start Menu instead.
- **`cannot load library 'libgobject-2.0-0'`** - install Pango with MSYS2, then set `WEASYPRINT_DLL_DIRECTORIES` to `C:\msys64\mingw64\bin`.
- **WeasyPrint still fails after setting the DLL path** - close and reopen VS Code or the terminal so Windows reloads the environment variable.
