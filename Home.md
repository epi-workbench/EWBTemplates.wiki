Welcome to the EWBTemplates Wiki!

# Instructions

After you make changes to the `EWBTemplates` package:

* Save.
* Update documentation.`devtools::document()`
* Run build checks. `devtools::check()`
* Build package. `devtools::build()`

[See R Notes on packages](https://brad-cannell.github.io/r_notes_quarto/chapters/packages_quick_start/packages_quick_start.html)

# QMD Templates

Notes on adding qmd templates to the package. 

* As of this writing, there isn't a way to add a qmd template to RStudio's `New Quarto Document` dialogue box the way you can with Rmd documents.
* Following the advice on this [blog post](https://spencerschien.info/post/r_for_nonprofits/quarto_template/), I was able to create a qmd template file. 
* The catch is you also have to write a function to load the template file. For example, to load the coding lesson template file, I have to submit `EWBTemplates::new_quarto_lesson_coding()` to the console.
* I was also able to create an addin for the function using [these instructions](https://rstudio.github.io/rstudioaddins/#:~:text=If%20you%20want%20to%20create,at%20inst%2Frstudio%2Faddins.)

# RStudio Addins

Additionally, this package contains **RStudio addins** to make loading template files even easier. The code for the addins are located in `inst/extdata`, `inst/rstudio`, and `R/`.