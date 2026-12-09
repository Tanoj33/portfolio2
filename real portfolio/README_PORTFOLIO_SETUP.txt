NAKKANTI TATARAO - PORTFOLIO SETUP

1. Extract this ZIP file.
2. Open the extracted 'portfolio' folder in VS Code.
3. Open Terminal > New Terminal.
4. (Recommended) Create and activate a virtual environment:
   Windows:
     py -m venv venv
     venv\Scripts\activate
5. Install dependencies:
     py -m pip install -r requirements.txt
6. Start the Flask app:
     py app.py
7. Open this address in your browser:
     http://127.0.0.1:5000

The portfolio content is stored in data/resume.json. Update that file to change
profile details, education, skills, projects, certifications, and experience.

NOTES:
- Contact details are taken from the supplied resume.
- A GitHub or LinkedIn profile URL was not present in the supplied resume, so
  no invented profile links have been added.
- Private family details, date of birth, and full home address are not shown
  on the public portfolio pages.
- The original project uses Flask. Install requirements before running it.
