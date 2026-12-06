# The-Bard

## Purpose of The Bard
The purpose of the project is to create a website using HTML, CSS, Javascript, and DOM API that will allow its users to discover music artists, learn about them, and favorite them.

## Installation Guide
To use the website follow these instructions:
1. Open your terminal and clone the repository
2. Navigate to the project using `cd path/to/your/project`
3. Install Python
   - If you are using a MacOS terminal use:
     - `brew install python`
   - If using Linux:
     - `sudo apt update
sudo apt install python3 python3-pip`
   - If Windows:
     - `winget install Python.Python.3.14`
5. Create your virtual environment
   - MacOS & Linux:
     - `python3 -m venv .venv`
  - Windows:
    - `python -m venv .venv` or `py -m venv .venv`
6. Activate your virtual environment
  - MacOS & Linux:
    - `source .venv/bin/activate`
  - Windows (Command Prompt):
    - `.venv\Scripts\activate.bat`
  - Windows (PowerShell):
    - `.venv\Scripts\Activate.ps1`
7. Install what is in the requirements.txt file
  -  `pip install -r requirements.txt`
8. Run Flask API
  - `flask --app back run`
9. Open up the website
  - After running flask, the terminal should give you a link at `http://127.0.0.1:5000`
    - If you are doing this through Visual Studio Code, there should be a notification that pops up in the bottom right corner of the text editor that asks if you want to open the website in your brower (click the blue button)
  - Copy and paste the link into your browser, the link should take you to the home page of the website

## Technologies used
- Visual Studio Code
- Flask API
- Jinja2
- Werkzeug

## Languages used
- Python
- HTML
- CSS
- JavaScript
