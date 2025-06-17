This page is **not** intended to be a "how to" guide for creating R packages. For that, see [Hadley's R Packages book](https://r-pkgs.org/) or my [R Notes](https://brad-cannell.github.io/r_notes/my-package-notes.html).

# Page Contents

-   [Package update instructions](#package-update-instructions)
-   [Creating Quarto template files](#creating-quarto-template-files)    
-   [RStudio addins](#rstudio-addins)    
-   [Issues](#issues)

# Package update instructions

After you make changes to the `EWBTemplates` package:

* Save your changes
* Update the package documentation using `devtools::document()`
* Run build checks using `devtools::check()`
* Update the package version number in the `DESCRIPTION` file.
* Update `news.md`
* Build the package using `devtools::build()`

[See R Notes on packages](https://brad-cannell.github.io/r_notes_quarto/chapters/packages_quick_start/packages_quick_start.html) for more information.

[Top](#top)

# Creating Quarto template files

This section contains notes on adding Quarto template files to the `EWBTemplates` package. 

* As of this writing, there isn't a way to add a qmd template to RStudio's `New Quarto Document` dialogue box the way you can with Rmd documents.
* Following the advice on this [blog post](https://spencerschien.info/post/r_for_nonprofits/quarto_template/), I was able to create a qmd template file. 
* The catch is you also have to write a function to load the template file. For example, to load the coding lesson template file, I have to submit `EWBTemplates::new_quarto_lesson_coding()` to the console.
* I was also able to create an addin for the function using [these instructions](https://rstudio.github.io/rstudioaddins/#:~:text=If%20you%20want%20to%20create,at%20inst%2Frstudio%2Faddins.)

# RStudio addins

Additionally, this package contains **RStudio addins** to make loading template files even easier. The code for the addins are located in `inst/extdata`, `inst/rstudio`, and `R/`.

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
