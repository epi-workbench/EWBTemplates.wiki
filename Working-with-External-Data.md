Welcome—this quick reference shows how to upload, share, and import datasets in Epi-Workbench lessons, making it easy for learners to explore real-world data right inside the platform.

# Page Contents
- [Uploading Datasets](#uploading-datasets)
- [Downloading Datasets](#downloading-datasets)
- [Importing Datasets](#importing-datasets)
- [Quick Tips](#quick-tips)
- [Troubleshooting Checklist](#troubleshooting-checklist)

# Uploading Datasets

Upload datasets to the Epi-Workbench platform using the `Lesson File Uploader` button on the `Course Builder` page.

[[img/Lesson File Uploader.png|"Screenshot of the Lesson File Uploader button"]]

Doing so creates a unique file URL such as `https://dev.epi-workbench.com/instructor/download/media/<uuid>`. Copy this URL for direct download links (see below).

[Top](#top)

# Downloading Datasets

Learners can obtain datasets in two ways:

1. **Sidebar download**: Any file added with the *Lesson File Uploader* appears automatically in the **Lesson Files** library.   

[[img/Lesson Files.png|"Screenshot of the lesson files pane"]]

2. **Explicit link**: Use the full URL returned after upload:   

```markdown
[Download dataset x](https://dev.epi-workbench.com/instructor/download/media/7b1b7f48-eabc-48c3-8eac-5ce9b8435ef3)
```

> [!WARNING]  
> Linking by file name alone (`[Download dataset x](dataset x.xls)`) will **not** work.

# Importing Datasets

Inside an R code block, import by **file name** — but only for files uploaded with the *Lesson File Uploader*:

```r
library(readxl)
df <- read_excel("dataset x.xls")
```

> [!WARNING]  
> Attempts to import via the full URL (or to import a dataset uploaded through **Media Files**) will fail.

# Quick Tips

- Use descriptive, space-free file names (e.g., `health_study_2025.xlsx`).  
- Load required packages at the top of the lesson:

```r
library(dplyr,  warn.conflicts = FALSE)
library(readxl, warn.conflicts = FALSE)
```

- Preview the lesson to confirm the dataset appears in the sidebar and imports correctly.

# Troubleshooting Checklist

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Dataset missing from sidebar | Uploaded via **Media Files** instead of *Lesson File Uploader* | Re-upload with *Lesson File Uploader* |
| Download link returns 404 | Link uses file name only | Replace with full URL |
| `read_excel()` says "cannot open file" | File not in working directory (or wrong name) | Check spelling; confirm upload method |

Following these conventions ensures datasets are easy to find, download, and analyze—delivering a smooth learning experience across the Epi-Workbench platform.