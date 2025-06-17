This page is **not** intended to be a "how to" guide for creating R packages. For that, see [Hadley's R Packages book](https://r-pkgs.org/) or my [R Notes](https://brad-cannell.github.io/r_notes/my-package-notes.html).

# Page Contents

-   [Package Update Instructions](#package-update-instructions)
-   [Creating Quarto Template Files](#creating-quarto-template-files)    
-   [RStudio Addins](#rstudio-addins)    
-   [Issues](#issues)

# Package Update Instructions

After you make changes to the `EWBTemplates` package:

* Save your changes
* Update the package documentation using `devtools::document()`
* Run build checks using `devtools::check()`
* Update the package version number in the `DESCRIPTION` file
* Update `news.md`
* Build the package using `devtools::build()`

[See R Notes on packages](https://brad-cannell.github.io/r_notes_quarto/chapters/packages_quick_start/packages_quick_start.html) for more information.

[Top](#top)

# Creating Quarto Template Files

This section contains notes on adding Quarto template files to the `EWBTemplates` package. 

* As of this writing, there isn't a way to add a qmd template to RStudio's `New Quarto Document` dialogue box the way you can with Rmd documents.
* Following the advice on this [blog post](https://spencerschien.info/post/r_for_nonprofits/quarto_template/), we were able to create a qmd template file. 
* The catch is that we also have to write a function to load the template file. For example, to load the coding lesson template file, we have to submit `EWBTemplates::new_quarto_lesson_coding()` to the console.
* We were also able to create an addin for the function using [these instructions](https://rstudio.github.io/rstudioaddins/#:~:text=If%20you%20want%20to%20create,at%20inst%2Frstudio%2Faddins.).

## Quick instructions for creating new template files

- Open `inst/extdata/_extensions/` and create a new folder for the template file.
  - Give the folder the same name you will give the template file -- e.g., `lesson_coding`.
- Inside the folder created above, add two files: 
  1. `_extension.yml`: This file will contain metadata about the template file.
  2. The template file -- e.g., `lesson_coding.qmd`.
- Write a function for creating a copy of the template file and add it to the `R/` directory -- e.g., `new_quarto_lesson_coding.R`.
- Write a unit test for the new function.
- Optionally create an addin that runs the function above. See instructions below.
- Complete all of the package update instructions listed at the top of the page.

# RStudio Addins

Additionally, this package contains **RStudio addins** to make loading template files even easier. The code for the addins are located in `inst/extdata`, `inst/rstudio`, and `R/`.

## Quick instructions for creating new addins

- Write the function you want to bind to an addin and add it to the `R/` directory -- e.g., `new_quarto_lesson_coding.R`.
- Open `inst/extdata/rstudio/addins.dcf`. Add the metadata for the new addin.
- Complete all of the package update instructions listed at the top of the page.

[Top](#top)

# Issues

## Issue labels

Here is a template for issue labels, descriptions, and colors.

| Label            | Description                                                                    | Color   | Additional Notes                                                      |
|------------------|--------------------------------------------------------------------------------|---------|-----------------------------------------------------------------------|
| bug              | Something isn't working                                                        | #d73a4a |                                                                       |
| documentation    | Improvements or additions to the documentation                                 | #0075ca | Hex sticker, add packagedown, update README.                          |
| duplicate        | This issue or pull request already exists                                      | #cfd3d7 |                                                                       |
| enhancement      | New feature or functionality                                                   | #a2eeef |                                                                       |
| good first issue | Good for newcomers                                                             | #7057ff |                                                                       |
| help wanted      | We'd love your help!                                                           | #008672 |                                                                       |
| quick            | These tasks may not be the most critical, but they should all be pretty quick. | #e4e669 | Potentially good for triage. Let's get these knocked out and move on. |
| question         | General questions - not an issue/task                                          | #d876e3 |                                                                       |
| future           | Things to consider in the future                                               | #7057ff | I'm not sure I want to keep this one. Going with it for now.          |

[Top](#top)
