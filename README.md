# Habit Tracker API

![Python Version](https://img.shields.io/badge/python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-05998b.svg?style=flat&logo=fastapi)
![Tests](https://img.shields.io/badge/tests-28%20passed-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-yellow.svg)
![Coverage](https://img.shields.io/badge/coverage-100%25-violet.svg)
![Status](https://img.shields.io/badge/status-completed-brightgreen.svg)

A robust FastAPI-based backend for tracking daily and weekly habits. This project focuses on reliable statistics, streak logic, and high test coverage.

## Key Features
* **Flexible Goal Setting:** Support for daily habits and weekly targets (e.g., "3 times per week").
* **Smart Streak Logic:** Advanced algorithms to calculate streaks, including carry-over between weeks.
* **Reliable Stats:** Comprehensive statistics engine with time-zone awareness.
* **Test-Driven:** Full test suite using `pytest` and `freezegun` for deterministic time-based testing.

## Tech Stack
* **Framework:** FastAPI
* **Database:** SQLite / SQLAlchemy
* **Testing:** Pytest, Freezegun (for time freezing)
* **Server:** Uvicorn

## Testing & Reliability

Testing is a core part of this project, ensuring that streak calculations remain accurate across different dates and user scenarios.

### Deterministic Time Testing
Since streak logic is time-dependent, we use **`freezegun`** to "freeze" time during test execution. This prevents "flaky tests" that pass today but might fail tomorrow due to calendar shifts.

```python
@freeze_time("2026-03-23")  # Monday
def test_weekly_streak_carry_over(client, sample_habit):
    # Test ensures that a streak from the previous week 
    # correctly carries over to the current Monday.
    ...
```

### Key Test Scenarios Covered:
- Weekly Target Validation: Verifying that a streak continues only if the target_per_week (e.g., 3/7) was met in the previous calendar week.
- Gap Handling: Ensuring a streak breaks if a week is missed, but remains intact if the target was reached despite non-consecutive days.
- Edge Cases: * Habits with target_per_week = 0.
- Habits without a defined target.
- Backdated check-ins (registering activity for yesterday).

## Authors & Collaboration
This project was developed as a collaborative effort during an internship:
* **Joanna Kamińska** ([joanna-kaminska-qa](https://github.com/joanna-kaminska-qa)) – Lead on statistics logic stabilization, time-frozen testing suite, and bug fixes for weekly streak calculations.
* **Dmytro Bahatiuk** ([baraban888](https://github.com/baraban888)) – Initial architecture, API endpoints, and core habit management.

## Setup & Installation
1. Clone the repository.
2. Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Linux/mac
   .venv\Scripts\activate     # Windows
   ```
3. Create and activate a virtual environment:

```bash
python -m venv .venv
```
# Windows:
```bash
.venv\Scripts\activate
```
# Linux/macOS:
```bash
source .venv/bin/activate
```
4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Run the server:

```bash
uvicorn app.main:app --reload
```

6. Once started, the interactive API documentation will be available at: http://127.0.0.1:8000/docs

## Running Tests
**To execute the full suite of 28+ tests, run:**

Set PYTHONPATH (Windows PowerShell)
```
$env:PYTHONPATH = "."
pytest
```

## License
This project is licensed under the MIT License. See the LICENSE file for the full text.