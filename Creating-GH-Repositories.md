This pages walks Epi-Workbench (EWB) course authors through preparing and uploading a completed course to a private GitHub repository under the [EWB organization](https://github.com/epi-workbench). It ensures consistency across all course repos and automates versioning, changelogs, and metadata updates.

# Page Contents



# Prepare Your Course Directory

Before pushing to GitHub, make sure your local course folder includes the following:

# 🔴 Fix: Chapters form a layer in between courses and lessons.

Course Name/
│
├── 01 [Lesson Title]/
│   └── lesson.qmd + assets/
├── 02 [Lesson Title]/
│   └── lesson.qmd + assets/
├── Lab - [Course Name]/
│   └── lab.qmd + assets/
├── Culminating Experience - [Course Name]/
│   └── culminating.qmd + assets/
├── README.md
├── CHANGELOG.md
└── .github/workflows/
    ├── update-readme-date.yml
    ├── sync-readme-version.yml
    └── validate-version.yml

> [!NOTE]  
> Each lesson folder should use Title Case and begin with a two-digit number indicating its order in the course.

## Create or update required files

**README.md**

# 🔴 Create a README template and provide a link
# 🔴 What should course authors use README for? What does it do? What is its purpose?

Use the standardized **README Template**. It should include:

- Metadata (Title, Author, Version, Dates, Tags, Category, Language)

- Course Overview (Overview, Introduction, What You’ll Learn, etc.)

- Repository Structure

- Release Notes linking to `CHANGELOG.md`

- License

**CHANGELOG.md**

# 🔴 Create a CHANGELOG template and provide a link
# 🔴 What should course authors use the CHANGELOG for? What does it do? What is its purpose?

Follow the _Keep a Changelog format_, listing newest releases first:

`[Unreleased]` section at the top

Version headings like `## v0.1.0 — YYYY-MM-DD`

Sections for **Added**, **Changed**, **Fixed**

[Top](#top)

# Initialize Git and Commit Locally

# 🔴 This should be done already.

In your local course directory:

```bash
git init
git add .
git commit -m "Initial commit: draft version"
```

If your course is already under version control, just commit the latest updates instead.

[Top](#top)

# Create a Private GitHub Repository

1. Log in to the [Epi-Workbench GitHub organization](https://github.com/epi-workbench).

2. Click **New repository** → name it `Course-[Course-Name]`.

3. Set visibility to **Private**.

4. Don’t initialize with a README (you already have one).

5. Copy the remote URL.

[Top](#top)

# Add the Remote and Push

From your terminal:

```bash
git remote add origin git@github.com:epi-workbench/Course-[Course-Name].git
git branch -M main
git push -u origin main
```

[Top](#top)

# Set Up GitHub Workflows

# 🔴 What do these files look like? Where can I get them?

Make sure these workflows live under `.github/workflows/`:

| Workflow                  | Purpose                                                 |
| ------------------------- | ------------------------------------------------------- |
| `update-readme-date.yml`  | Auto-updates the “Date last modified” field in README   |
| `sync-readme-version.yml` | Syncs README version with release tags                  |
| `validate-version.yml`    | Checks README version matches latest entry in CHANGELOG |

> [!NOTE]  
> The workflows will run automatically when you push or tag new versions.

[Top](#top)

# Tag a Draft Release

Create a version tag and push it:

```bash
git tag v0.1.0
git push origin v0.1.0
```

Then, on GitHub:

1. Go to **Releases** → **Draft a new release**.

2. Use the same tag (`v0.1.0`).

3. Copy the relevant section from `CHANGELOG.md` into the release description.

# 🔴 Do we always want it to be a draft?

4. Mark it as a **draft** release.

[Top](#top)

# Confirm Automation

# 🔴 I'm not sure what all of these things mean.

After your push:

- The README’s “Date last modified” should update.

- The README’s `Version`: should match your release tag.

- The validation workflow should confirm everything is consistent.

You can verify all runs under **Actions** → **Workflows** in the repo.

[Top](#top)

# Next Steps

# 🔴 Maybe some day. Should we even write this now?

Once the course draft is ready for review:

- Share the private repo link with EWB staff.

- They’ll review content structure, consistency, and metadata before integration into the EWB platform.

[Top](#top)

# Quick Reference

| File                                     | Purpose                      |
| ---------------------------------------- | ---------------------------- |
| `README.md`                              | Course metadata and overview |
| `CHANGELOG.md`                           | Version history              |
| `.github/workflows/`                     | Automation scripts           |
| Lesson folders                           | Core course content          |
| `Lab` / `Culminating Experience` folders | Applied learning components  |

[Top](#top)