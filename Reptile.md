## What is it?
A software tool designed to clean up survey records. Focuses on fixing data errors reported by users

## Software pre-requisites
- A computer with MacOS (for PC users, use Ubuntu in a VM)
- Basic familiarity with the Terminal app
- Install Python: Make sure you have Python installed by typing python --version into Terminal. If you don’t, download it from [Python's website](https://www.python.org/downloads/).

## Installation Guide
1. Clone the repo: [[Reptile GitHub page]](https://github.com/Columbia-DESDR/Reptile)
2. Install required packages: pip install -r requirements.txt
3. Set flask environment variables
   - Windows: set FLASK_APP=app.py, set FLASK_ENV=development
   - Mac/Linux: export FLASK_APP=app.py, export FLASK_ENV=development
4. Start the site: flask run or python3 app.py

## Modification Guide
- Updating Application or Data
- Using Reptile on Amazon Cloud
- Accessing the Database

## Tech stacks used
1. Flask
2. Pandas
3. DuckDB (database)
