> [!CAUTION]
> - I need to create one or more wiki pages about creating new courses.
> - Currently, the notes are stored in this ClickUp Doc: https://app.clickup.com/8446862/v/dc/81rwe-5751/81rwe-11671
> - If we create a course creation template that will also affect the content on this page. See [ClickUp task](https://app.clickup.com/t/868dj2e7v).

This pages walks Epi-Workbench (EWB) course authors through creating a new course for the EWB platform.

# Page Contents

🔴 Update the TOC and run quality checks. https://github.com/epi-workbench/EWBTemplates/wiki/Wiki-Maintenance#top

# Create a New Course

> [!NOTE]
> - 2025-12-02: This isn't the best long-term solution, but it's good enough for me to use now. Additionally, the template contents and process will likely change rapidly until we complete a few more courses. That's the primary reason I'm not trying to build out a more robust solution now.
> - See this [ClickUp Task](https://app.clickup.com/t/868dj2e7v) when you are ready to make the process more robust and improve this wiki.

1. There is a [Course Template](https://drive.google.com/open?id=11hxOUgy7r_LvM3ikufBSm4Ynvm47F67L&usp=drive_fs) folder on Google Drive. Copy and paste the Course Template folder to create your new course folder. The folder structure is described below in the [Course Directory](#course-directory) section.

2. Update the Metadata on README.md.

3. See this page in the [ClickUp Docs](https://app.clickup.com/8446862/v/dc/81rwe-5751/81rwe-12511). I really need to consolidate all of this.

Event though [CHANGELOG](#changelog) and [GitHub Workflows](#gitHub-workflows) are in the template folder, you won't use them until you finish the course and are ready to push it to GitHub.

[Top](#top)

# Course Directory

On your local machine, make sure your local course folder includes the following:

```css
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
```

> [!NOTE]  
> Assets live **inside** each lesson folder alongside the Quarto files.

[Top](#top)

## Notes on naming and ordering

- Chapter folders must begin with a **two-digit number** in the order they appear in the course (e.g., `01`, `02`, `03`).

- Lesson folders inside each chapter must also begin with a **two-digit number** to preserve lesson order within the chapter.

- All folder names use **Title Case**.

- Assets (images, data, etc.) live **inside the lesson folder** next to its `.qmd` file.

# README

The `README.md` file is the **single source of truth** for each course repository. Its purpose is to give course authors, EWB staff, and future maintainers one centralized document that explains what the course is, how it is organized, and how it should evolve over time.

Additionally, the **README contains all of the information needed to complete the learner-facing Course Overview page on EWB**. Everything that appears on the EWB platform’s Course Overview page (Overview, Introduction, Learning Objectives, Prerequisites, Resources, Category, etc.) is written once — inside the README — and copied from there into EWB.

In Epi-Workbench course repos, the README serves four major functions:

## 1. Metadata for internal use

- The README stores course metadata (title, version, dates, tags).

- Automation keeps it up to date (version sync, date updates).

## 2. Learner-facing overview

The README contains the full **Course Overview block:**

- Overview (≤100 characters)

- Introduction

- What You’ll Learn

- Prerequisites

- Resources

This is the exact content that staff will paste into the EWB platform. Nothing else is needed. Nothing else should be stored elsewhere.

## 3. Repository map

It documents the structure of chapters, lessons, labs, and assets so that contributors understand where everything belongs.

## 4. Link to version history

Includes a pointer to `CHANGELOG.md` so staff can quickly see release history.

## 5. License and usage policies

At the bottom of the README is the copyright / license statement.

**In summary**

The README is the course’s front door. It tells EWB staff:

- What this course is

- Who created it

- Where everything lives

- How it should be maintained

- Which version they’re looking at

It is not for learners. It is for authors, reviewers, maintainers, and platform staff — a concise, authoritative reference for managing each course over time.

[Top](#top)

# gitignore

- The `.gitignore` template helps ensure that we don't check unnecessary or unwanted files into git.

- To use the gitignore template, add a period to the file name. So, `gitignore` becomes `.gitignore`.

[Top](#top)

# GitHub Workflows

Each EWB course repository includes a set of GitHub Actions designed to keep course metadata accurate and synchronized across files. These workflows run automatically when you push changes, open pull requests, or publish new releases. Together, they help ensure consistency between the repository, the README, and the CHANGELOG.

## 1. update-readme-date.yml

This workflow automatically updates the “Date last modified” field in the README whenever changes are pushed to the main branch. It ensures the metadata always reflects the most recent update, without requiring manual edits.

## 2. sync-readme-version.yml

When a new version tag (e.g., v0.1.0) is pushed or a release is published, this workflow updates the Version: field in the README to match the tag. By checking out the default branch and committing changes there, it avoids common issues with detached HEAD states and keeps version information consistent.

## 3. validate-version.yml

This workflow verifies that the version listed in the README matches the most recent release recorded in CHANGELOG.md. If the two get out of sync, the workflow fails and alerts the author to correct the mismatch. This prevents drift between metadata and documented release history.

These workflows ensure that each course repository maintains clean, accurate, and trustworthy metadata—supporting consistent publication across the entire EWB platform.

[Top](#top)

# CHANGELOG

- The `CHANGELOG.md` file provides a clear, chronological record of all notable updates made to the course, including new features, revisions, and fixes. It ensures transparency and consistency across course versions, making it easy for authors and EWB staff to track what has changed and when.

[Top](#top)

