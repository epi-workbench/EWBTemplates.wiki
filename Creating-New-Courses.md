> [!CAUTION]
> - I need to create one or more wiki pages about creating new courses.
> - Currently, the notes are stored in this ClickUp Doc: https://app.clickup.com/8446862/v/dc/81rwe-5751/81rwe-11671

This pages walks Epi-Workbench (EWB) course authors through creating a new course for the EWB platform.

# Page Contents

🔴 Update the TOC and run quality checks. https://github.com/epi-workbench/EWBTemplates/wiki/Wiki-Maintenance#top

# Course Directory

On your local machine, make sure your local course folder includes the following:

Course Name/
│
├── 01 [Chapter Title]/
│   ├── 01 [Lesson Title]/         # Lesson folder (Title Case, numbered)
│   │   └── lesson.qmd + assets/
│   ├── 02 [Lesson Title]/
│   │   └── lesson.qmd + assets/
│   └── ... (additional lessons)
│
├── 02 [Chapter Title]/
│   ├── 01 [Lesson Title]/ 
│   │   └── lesson.qmd + assets/
│   └── ...
│
├── Lab - [Course Name]/
│   └── lab.qmd + assets/
│
├── Culminating Experience - [Course Name]/
│   └── culminating.qmd + assets/
│
├── README.md
├── CHANGELOG.md
└── .github/workflows/
    ├── update-readme-date.yml
    ├── sync-readme-version.yml
    └── validate-version.yml

## Notes on naming and ordering

- Chapter folders must begin with a **two-digit number** in the order they appear in the course (e.g., `01`, `02`, `03`).

- Lesson folders inside each chapter must also begin with a **two-digit number** to preserve lesson order within the chapter.

- All folder names use **Title Case**.

- Assets (images, data, etc.) live **inside the lesson folder** next to its `.qmd` file.