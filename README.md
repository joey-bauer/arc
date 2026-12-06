# Arc

## Overview
- Arc is a personalized dashboard to help track my coding journey as I continue to learn and practice my skills.
- It  allows me to organize the different projects I am working on, track the time spent on them, and make notes for my next work session.
- Arc also integrates with my GitHub and Codewars to track my efforts on those platforms as well.

## Features
- Current coding session tracking
- Project management
- Weekly coding and progression summaries
- Tracks date, time, and duration of all sessions
- Codewars and GitHub integration

## Tech Stack
- python: core application logic
- streamlit: user interface
- SQLite: local data storage
- CSS: custom styling
- REST APIs: External service integration
- Git/GitHub: Version Control

## Installation
### Prerequisites
- python
- Git
- pip
### 1. Clone the repository
```bash
git clone https://github.com/joey-bauer/arc.git
cd arc
```
### 2. Create a virtual environment
```bash
python -m venv .venv
```
### 3. Activate the virtual environment
Windows (PowerShell):
```powershell
.\.venv\Scripts\Activate.ps1
```
macOS/Linux:
```bash
source .venv/bin/activate
```
### 4. Install dependencies
```bash
pip install -r requirements.txt
```
### 5. Launch the application
```bash
streamlit run app.py
```
Arc should open in your default web browser. If not, navigate to:
If it does not, navigate to:
[http://localhost:8501](http://localhost:8501)

## Usage
- Once launched, Arc provides a centralized dashboard for tracking current coding sessions and projects.
- Project Notes: can be used to add notes to specific projects which are saved in between sessions
- Coding Session: shows a live timer of the current coding session and project
- Project Bays: A place to add new projects and select from existing ones
- Weekly Progress: Tracks the number of sessions per week, total coding time, and amount of time and sessions spent for each project
- Session Log: Historical data of last 14 sessions
- GitHub: allows syncing with a GitHub Repo to track latest pushes
- Codewars: allows syncing with Codewars to show Codewars stats

## Project Structure
- `app.py` - Main application and Streamlit user interface.
- `database.py` - Database initialization and SQLite operations
- `styles.css` - Custom styling for the application
- `requirements.txt` - Required Python dependencies
- `README.md` - Project documentation
- `data/` - Local application data and SQLite database storage
- `github_api.py` - API used for GitHub integration
- `codewars_api.py` - API used for Codewars integration

## Learning Objectives
- Arc was a personal project to expand my skills and knowledge of Python and software development through creating something practical for my programming journey.
- Learning objectives include:
    - Python practice and development
    - Database management
    - API integration
    - Application architecture
    - State management
    - UI and UX design
    - Error handling
    - Version control