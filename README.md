# CollegePro

A Django college portal for publishing course information and study materials, maintaining student records and handling marksheets. The staff and administration views share a SQLite database.

**Python · Django · SQLite**

## Why I built this

A marksheet starts as a record entered by staff and ends as a result a student needs to find. During my web development training, I used that journey to connect the parts of Django I was learning. The same portal also gives staff a place to publish materials and answer messages.

## How it works

| Source | Responsibility |
| --- | --- |
| [CollegeManagement/urls.py](CollegeManagement/urls.py) | Maps public pages and administrative actions to views. |
| [CollegeManagement/views.py](CollegeManagement/views.py) | Coordinates student profiles, marksheets, announcements and message replies. |
| [marksheetdata/models.py](marksheetdata/models.py) | Defines the records used by the marksheet views. |
| [studymaterial/models.py](studymaterial/models.py) | Defines the study material data model. |
| [templates/staff/add-marksheet.html](templates/staff/add-marksheet.html) | Shows the fields staff enter when creating a marksheet. |

## Design decisions and trade-offs

The results page takes an enrollment number and academic year. A student can have results from several years, so an enrollment number alone is ambiguous. The view derives the percentage from the stored totals when it renders the result. This keeps the displayed percentage tied to its source values.

The login form also separates staff and administrator submissions. A staff login stores a session value used by the staff views. A Django superuser and a portal staff record serve different purposes.

## Where to start reading

Follow `download_marksheet` in [views.py](CollegeManagement/views.py) into [the result template](templates/downloadmarksheet.html). Then compare the public lookup with `/adminpanel/add-marksheet/` to see how the two roles use the same model.

## Local setup

### 1. Get the source

```sh
git clone https://github.com/itsroshan09/CollegePro.git
cd CollegePro
```

### 2. Isolate the Python environment

Use a fresh virtual environment with Python 3.10. In a disposable working copy, point the SQLite database in `CollegeManagement/settings.py` at a new local file so the demo starts without existing records.

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux run `python3.10 -m venv .venv` and `source .venv/bin/activate`. Set the SQLite `NAME` to `BASE_DIR / "demo.sqlite3"` in your local settings and keep that file out of version control.

### 3. Install and initialize

```sh
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py runserver
```

Open [localhost:8000](http://127.0.0.1:8000/) and use synthetic records. The dependency versions are listed in [requirements.txt](requirements.txt).

### 4. Prepare test data

In a second terminal with the same environment active, run `python manage.py shell`. Create one fictional record in the new demo database.

```python
from marksheetdata.models import marksheetdata
marksheetdata.objects.create(
    name="Demo Student", enrollment="DEMO001", year="2025",
    department=marksheetdata.DEPARTMENT_CHOICES[0][0],
    result="Pass", total_marks=500, total_marks_obtained=425,
)
```

Use `/login-form/` for portal access. The example above lets you exercise the public lookup without importing existing accounts.

## Walkthrough

Start with the public course list. For a staff demonstration, provision a local staff account and sample student, enter a marksheet and compare it with the student record. Trace `addmarksheet` and `download_marksheet` in the view module to see how each side uses the data.

## What to verify

These are manual checks for a local build.

| Scenario | What to inspect |
| --- | --- |
| Known result | At `/download-marksheet/`, request the year and enrollment used below. A score of 425 out of 500 should give 85%. |
| Different year | Change just the year. Inspect the missing-result response instead of showing the previous marksheet. |
| Zero maximum | The percentage calculation has a zero-total guard. Check it with an isolated test record. |

## What I would improve next

Enforce a unique enrollment and year pair in the database and add tests for duplicate submissions. I would also require students to authenticate before viewing personal results and move role checks into a shared authorization layer.

## Project context

Developed by Roshan Patil during web development training at Sumago Infotech. This project is licensed under the MIT License.
