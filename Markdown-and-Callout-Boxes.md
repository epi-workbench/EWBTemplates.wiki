This document is a reference for writing and formatting the markdown portion of EWB exercises. There are separate documents about writing and formatting code blocks and hints, and `testthat` tests.

# Page Contents

-   [TL;DR – Quick Code Block Reference](#tldr–quick-code-block-reference)
-   [Tone](#tone)
-   [Formatting](#formatting)
-   [Using Callout Boxes](#using-callout-boxes)

# TL;DR – Quick Code Block Reference

Use these conventions across all Epi-Workbench coding exercises, labs, and culminating exercises:

## Tone

-   Use a friendly, supportive, and concise tone.
-   Write as if talking directly to a curious but cautious learner.
-   Avoid overly academic, robotic, or formal language.
-   Use active voice and present tense whenever possible.
-   Avoid using "you", "you're", or "you'll" unless explicitly approved.

## Headings

-   Use `#` for the Overview section, Task headers, and Question headers.
-   Add 1 line break before each header and before/after each code block.

## Code

-   Use backticks for inline code: `filter()`
-   Use fenced code chunks (`{r} ...`) for executable code.
-   Wrap function names with backticks and include parentheses: `mean()`
-   Wrap package names with backticks: `ggplot2`

## Keywords

-   **Bold** glossary-worthy terms (e.g., **global environment**)
-   *Italicize* for emphasis only—not for glossary terms
-   Do not combine bold, italics, underline, or caps for the same word

## File Paths & Names

-   Use backticks for file paths, file names, dataset names, and variable names: `data/summary.csv`, `EWB_Style_Guide.qmd`
-   Use standard hyperlink syntax only for links

## Application Names

-   Capitalize software names: Microsoft Word, RStudio, GitHub

## Clickable Operations

-   Wrap clickable UI elements in backticks: `Insert`, `Format Cells`

## External Links

-   Use standard Markdown syntax—`[descriptive text](https://example.com)` — with clear, meaningful anchor text (e.g., “CDC Data Portal”), not bare URLs or generic phrases such as “click here.” Always include the full `https://` URL so the link remains portable across platforms.

## Callout Boxes

-   Use callout boxes to break up content and highlight important points
-   Types include: `note`, `tip`, `check`, and `danger`
-   Use them to share side notes, tips, answers, or warnings
-   Add a dash (`-`) to make the callout collapsible (e.g., `[!check]-`)

Stay consistent across lessons to ensure a polished, learner-friendly experience.

[Top](#top)

# Tone ️

We want all EWB exercises to have a friendly, collaborative tone—one that says, "we're in this together." To support that, we will use **first person plural** language ("we" and "us") instead of **first person singular** ("I") or **second person** ("you") in most instances.

✅ **Do this**:\
- "Remember, it's considered a best practice to load all the packages that our R code file will use at the top of the file." - "We don't need to change anything about the code." - "We used the tibble() function to create our data frame."

❌ **Do not do this**:\
- "Remember, it's considered a best practice to load all the packages that your R code file will use up at the top of the file." - "You don't need to change anything about the code." - "I used the `tibble()` function to create my data frame."

That said, there may be times when second person language is necessary for clarity, or when first person singular and second person are used in a direct quote. For example: - "If you are one of those people, we empathize with you." - "Here, we assigned each participant a number representing the category they selected as their answer to the question, *'Do you have a doctor who gives you your usual medical care?'*" (direct quote)

[Top](#top)

# Formatting ️

Use the following conventions to format keywords, concepts, code snippets, and other important elements in **Epi-Workbench** written lessons, coding exercises, lab exercises, and course culminating exercises. All lessons are written using markdown syntax.

## Headings

Use consistent heading levels to clearly organize content and ensure clean rendering on the platform.

-   Use level-one headings (`#`) for the following:
    -   The `Overview` section at the top of each lesson.
    -   Each `Task` in coding or lab exercises (e.g., `# Task 1`).
    -   Each `Question` in culminating exercises or labs (e.g., `# Question 1`).
-   Add **1 line break** before all headings.
-   Add **1 line break before and at least 1 line break after** each code chunk.

## Programming Code

Use these conventions to format code snippets, package references, and function names in R.

-   Wrap **inline code** in single backticks: `code here`.
-   Wrap **function names** in single backticks and include empty parentheses: `filter()`.
-   Wrap **package names** in single backticks: `ggplot2`.
-   Place **executable code** in fenced R code blocks (`{r} ...`).

✅ **Do this**: - `install.packages("dplyr")` - "...the `dplyr` package..." - "Use the `tibble()` function to create a data frame..."

❌ **Do not do this**: - **install.packages("dplyr")** - "...the dplyr package..." - "The `tibble` function..."

## Keywords

### Bold

Use bold text to emphasize glossary-worthy terms and concepts.\
- Bold terms that would merit inclusion in a glossary: **global environment**, **logical operator**.

✅ **Do this**:\
"You should notice the names vector appear in your **global environment**."

❌ **Do not do this**: - *global environment* - global environment (plain text)

### Italics

Use italics for emphasis or to highlight terms that are important but not glossary-worthy.\
- Follow [standard English grammar rules for italics](https://www.grammarly.com/blog/punctuation-capitalization/italics/). - Do *not* combine italics with bold, underline, or all caps.

✅ **Do this**:\
"...adding objects to our global environment is *not* the same as saving them..."

❌ **Do not do this**: - "...NOT/**not**/<ins>not</ins>..."

## File Paths

Wrap file paths in single backticks to distinguish them from surrounding text.

✅ **Do this**:\
`Documents/General/SOPs/02 Style Guide.docx`

❌ **Do not do this**:\
“Documents/General/SOPs/02 Style Guide.docx”

## File and Folder Names

File and folder names are treated as short paths and follow the same formatting rules as file paths.\
- Always wrap in backticks unless part of a hyperlink. - This includes dataset names and variable names.

✅ **Do this**:\
- `lab_module_name.qmd` - "Please download `chocolate study 1.xls`"

❌ **Do not do this**: - **lab_module_name.qmd** - "Please download **chocolate study 1.xls**"

## Application Names

Capitalize names of applications and software tools.

✅ **Do this**:\
Microsoft Outlook, Microsoft Planner, GitHub, RStudio

❌ **Do not do this**:\
microsoft outlook, planner, github, rstudio

## Clickable Operations in Applications

Clickable actions in software should be styled like code since they represent interface-driven logic.\
- Use single backticks for UI labels: buttons, tabs, fields.

✅ **Do this**:\
Click on the `Insert` tab...\
Select `Format Cells` from the context menu...

❌ **Do not do this**:\
Click on the *Insert* tab, the **Insert** tab, or <ins>Insert</ins> tab

[Top](#top)

------------------------------------------------------------------------

# Using Callout Boxes

Use callout boxes to break up dense content, draw attention to specific points, or guide learners through key insights. Keep callout box usage and formatting consistent across lessons to maintain readability and cohesion. Each callout type serves a different instructional purpose. Below are examples and guidelines for when to use each one.

When and which callout boxes to use:

| Type | Use for… |
|----|----|
| `note` | Use `note` callouts to highlight **additional, supporting information** that may be useful but is not essential for completing the task. |
| `tip` | Use `tip` callouts to offer **shortcuts, best practices, or ideas for exploration** that can help learners work more efficiently or go beyond the core lesson. |
| `check` | Use `check` callouts to present **answers to quick questions** embedded in the lesson. These are often paired with code blocks or brief reflections. They can be **collapsible** to give learners a chance to think before viewing the answer. |
| `danger` | Use `danger` callouts to flag **warnings, limitations, or common mistakes** that learners should avoid. This is the most visually intense callout, so use it sparingly and only for critical information. |

Avoid callouts for:

-   Restating what’s already in the text.

-   Styling alone (e.g., emphasis without substance).

## 🏷 Titles: When, What, and How

When to include a title:

-   When the callout is long

-   When the callout is collapsible

-   When the callout stands alone from nearby content

How to write titles:

-   Use short, descriptive titles that set expectations

-   Use Title Case for clarity

-   Do not bold the title—it renders bold automatically

## 📌 Bullet Use in Callout Boxes

-   Use bullets when there are multiple distinct points or paragraphs

-   Do not use bullets for a single-sentence callout

-   Keep bullets concise and parallel

✅ Good Example:

``` html
> [!note]- Note - About `warn.conflicts`
> - The setting the value of the `warn.conflicts` argument in the `library()` function to `FALSE` suppresses messages about function name conflicts when loading a package.
> - This setting is **optional** — use it if you prefer a cleaner console without those warnings.
```

## 🔽 When to Make Callout Boxes Collapsible

Use collapsible callouts when:

-   The content includes an answer, spoiler, or solution

-   The content is helpful but optional (e.g., deeper theory or alternate methods)

-   You want to reduce visual clutter

Add a dash after the callout type to make it collapsible:

``` html
> [!check]- Answer
> Here is the answer...
```

Avoid collapsible callouts when:

-   The content is short and essential

-   Learners must see the message to proceed

## 📚 Callout Box Examples

### Note

``` markdown
> [!note] Note - Installing Packages
> If working locally, we can install packages using `install.packages("package-name")` in the R console.
```

[[img/Screenshot_note.png|"Screenshot of the note callout box"]]

### Tip

``` markdown
> [!tip] Tip - Printing Data Frames
> Try also running: `print(form_20)`
```

[[img/Screenshot_tip.png|"Screenshot of the tip callout box"]]

### Check (Collapsible)

```` markdown
Let’s take a look at the data frame. Run the code below. How many rows and columns do you see?

```{r}
print(mtcars)
```

> [!check]- Check
> The data frame should contain 32 rows and 11 columns.
````

[[img/Screenshot_check_collapsed.png|"Screenshot of the check callout box - collapsed"]]

[[img/Screenshot_check_expanded.png|"Screenshot of the check callout box - expanded"]]

```         
## ✅ Quick check

How many rows and columns does the `alc_2` data frame have?

> [!check]- Click to Show the Answer
> The `alc_2` data frame should contain 20 rows and 19 columns.
```

[[img/Screenshot_click_to_show_collapsed.png|"Screenshot of the Click to Show callout box - collapsed"]]

[[img/Screenshot_click_to_show_expanded.png|"Screenshot of the Click to Show callout box - expanded"]]

### Danger

``` markdown
> [!danger] Danger 
> By definition, all columns in a data frame must have the same length (i.e., number of rows)...
```

[[img/Screenshot_danger.png|"Screenshot of the danger callout box"]]

### Quick Checks

We frequently use collapsed `check` callout boxes to embed quick, low-stakes self-checks throughout our lessons. These help learners pause and reflect on key concepts without breaking the flow of instruction. Collapsing the callout keeps the interface clean and gives learners the option to think before revealing the answer.

```         
## ✅ Quick check

How many rows and columns does the `alc_1` data frame have?

> [!check]- **Check**
> The `alc_1` data frame should contain 50 rows and 19 columns.
```

### Quotes

To create a basic block quote, the typical `> quote` syntax won't work. Instead, we will need to type:

``` markdown
In their book [ModernDive](https://moderndive.com/1-getting-started.html#packages), Ismay and Kim offer this analogy:

> [!quote] 
> A good analogy for R packages is they are like apps you can download onto a mobile phone. So R is like a new mobile phone: while it has a certain amount of features when you use it for the first time, it doesn’t have everything. R packages are like the apps you can download onto your phone from Apple’s App Store or Android’s Google Play.
```

[[img/Screenshot_quote.png|"Screenshot of a block quote"]]

[Top](#top)
