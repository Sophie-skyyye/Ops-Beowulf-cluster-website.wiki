# Run the Flask application locally

**Prerequisites:** Python 3.10+ on PATH (`python --version` / `python3 --version`)

**Clone:**
    Firstly clone the repo into your desired location

<br>

**Create venv (choose your shell):**
- **Bash (macOS/Linux/Git Bash)**  
    python3 -m venv venv || python -m venv venv

- **PowerShell (Windows)**  
    python -m venv venv

- **cmd (Windows)**  
    python -m venv venv

<br>

**Activate venv (choose your shell):**
- **Bash**  
    source venv/bin/activate

- **PowerShell** 
    .\venv\Scripts\Activate.ps1

- **cmd**  
    venv\Scripts\activate.bat

<br>

**Install dependencies (once venv is active):**
    pip install -r requirements.txt
    # (Optional) upgrade pip: python -m pip install --upgrade pip


**Run the app:**

    python app.py
    App URL: http://127.0.0.1:5000

<br>

**Notes:** Don’t commit `venv/`. After adding deps, run `pip freeze > requirements.txt`. Add `.env` to `.gitignore` if it contains secrets.
