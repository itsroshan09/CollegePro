# CollegePro

A Django college portal for publishing course information and study materials, maintaining student records and handling marksheets. The staff and administration views share a SQLite database.

## How it works

| Source | Responsibility |
| --- | --- |
| [CollegeManagement/urls.py](CollegeManagement/urls.py) | Maps public pages and administrative actions to views. |
| [CollegeManagement/views.py](CollegeManagement/views.py) | Coordinates student profiles, marksheets, announcements and message replies. |
| [marksheetdata/models.py](marksheetdata/models.py) | Defines the records used by the marksheet views. |
| [studymaterial/models.py](studymaterial/models.py) | Defines the study material data model. |
| [templates/staff/add-marksheet.html](templates/staff/add-marksheet.html) | Shows the fields staff enter when creating a marksheet. |

## Local setup

Use a fresh virtual environment with Python 3.10. In a disposable working copy, point the SQLite database in `CollegeManagement/settings.py` at a new local file so the demo starts without existing records.

```sh
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py runserver
```

Open [localhost:8000](http://127.0.0.1:8000/) and use synthetic records. The dependency versions are listed in [requirements.txt](requirements.txt).

## Walkthrough

Start with the public course list. For a staff demonstration, provision a local staff account and sample student, enter a marksheet and compare it with the student record. Trace `addmarksheet` and `download_marksheet` in the view module to see how each side uses the data.

## Project context

Developed by Roshan Patil during web development training at Sumago Infotech. This project is licensed under the MIT License.
