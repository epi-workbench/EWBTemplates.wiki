Welcome — this quick reference walks through straightforward ways to add images and other media files to Epi‑Workbench lessons, bringing each topic to life for learners.

# Page Contents

- [Uploading Files](#uploading-files)
- [Embedding an Image](#embedding-an-image)
- [Adding a Download Link](#adding-a-download-link)
- [Quick Tips](#quick-tips)
- [Troubleshooting Checklist](#troubleshooting-checklist)

# Uploading Files

There are two ways to upload files onto the Epi-Workbench platform:

1. The **Media Files** button located in the `Lesson Content` tab of the `Lesson Edit` page.

<img width="1268" alt="Screenshot of the Media Files Button" src="https://github.com/user-attachments/assets/86d164b2-b3b1-4f15-8236-e4f9bb836720" />

2. The `Lesson File Uploader` button on the `Course Builder` page.

<img width="779" alt="Screenshot of the Lesson File Uploader button" src="https://github.com/user-attachments/assets/f8062986-cf24-41a7-97e9-7bacaa5ccbb5" />

| Purpose | Button & Location | Side-bar visibility |
|---------|-------------------|---------------------|
| Display/preview **inside** lesson content | **Media Files** (on *Lesson Content* › *Lesson Edit*) | No |
| Provide files in the left-hand **Lesson Files** library (e.g., data sets learners can download) | **Lesson File Uploader** (on *Course Builder*) | Yes |

Both buttons return a unique file URL after upload (e.g., `https://dev.epi-workbench.com/instructor/download/media/<uuid>`). Copy this URL for embedding or linking.

[Top](#top)

# Embedding an Image

Start by **uploading** the image file using the **Media Files** button located in the `Lesson Content` tab of the `Lesson Edit` page.

Then, **embed** the image in the lesson markdown file using the following syntax:

```markdown
![Descriptive alt‑text](https://dev.epi-workbench.com/instructor/download/media/<uuid>)
```

> [!TIP]
> Use meaningful alt‑text for accessibility.  

> [!WARNING]  
> Referencing the **file name only** (`![logo](logo.jpg)`) will not render — always use the full URL.

[Top](#top)

# Adding a Download Link

To make an image or other media file **downloadable**, upload it using either the `Lesson File Uploader` button or the `Media Files` button.

Then, **embed** a download link in the lesson markdown file using the following syntax:

```markdown
[Download the data dictionary](https://dev.epi-workbench.com/instructor/download/media/<uuid>)
```

> [!WARNING]  
> Referencing the **file name only** (`![logo](logo.jpg)`) will not render — always use the full URL.

> [!Note]
> Works for any uploaded file (images, PDFs, ZIPs, etc.).

[Top](#top)

# Quick Tips

- Keep file sizes modest (< 1 MB) to improve lesson load times.  
- PNG or SVG for diagrams; JPEG for photos.  
- Store large videos externally and embed with an iframe or link.  
- Test each lesson in **Preview** mode to verify links and images render.

[Top](#top)

# Troubleshooting checklist

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Image placeholder icon appears | URL copied incorrectly or file not public | Re‑copy URL from upload dialog |
| File visible in side‑bar but link fails | Link uses file name instead of URL | Replace with full URL |
| Slow page load | Large media file | Compress or host externally |

Following these conventions keeps media portable, accessible, and predictable across the Epi‑Workbench platform.

[Top](#top)