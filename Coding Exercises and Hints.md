> [!WARNING]  
> 2025-06-12: This page needs to be updated to reflect the switch from `testwhat` to `testthat`. However, the process isn't solidified yet.

🔴 2025-06-12: This page needs to be updated to reflect the switch from `testwhat` to `testthat`. However, the process isn't solidified yet.

This page explains how to structure your lesson using specific markers and code block conventions. Following these instructions will ensure that our system correctly extracts tests, solutions, hidden code, initial code, and more.

This guide provides instructions on how to write **solution blocks**, **test blocks**, **code blocks**, **hidden blocks**, and **hints** in markdown files using the required syntax.

# Page contents

-   [TL;DR – Quick Code Block Reference](#tldr–quick-code-block-reference)
-   [Examples](#examples)

# 👀 TL;DR – Quick Code Block Reference

In general, the types of code blocks used by the EWB platform include:

1.  **Initial Code Blocks**
    -   Initial code blocks contains code that is run in the background when the lesson is loading.
    -   They are commonly used to load packages and data needed for the lesson.
    -   Initial code blocks are *not* invisible to learners.
    -   If an initial block is present in the lesson content, the "Initial Code" tab in the Lesson Edit page is automatically overwritten by the content of this block. If no initial block is present in the lesson content, you can use the "Initial Code" tab to write your initial code.
    -   Use the `type=initial` code block option in the code block header to designate an initial code block.
    -   Example code block header: `{r, type=initial}`.
2.  **Exercise Code Blocks**
    -   Exercise code blocks are where learners write, edit, and submit code.
    -   No special syntax is needed in the code block header to designate an exercise code block.
    -   Example code block header: `{r}`.
3.  **Solution Code Blocks**
    -   Solution code blocks contain solution code for a coding exercise.
    -   Solution code blocks are used as inputs to submission correctness tests (SCTs), which are described below.
    -   Solution code blocks must follow an exercise code block, and will automatically be associated with the exercise code block it most closely follows.
    -   Use the `type=solution` code block option in the code block header to designate a solution code block.
    -   Example code block header: `{r, type=solution}`.
4.  **Test Code Blocks**
    -   Test code blocks contain [submission correctness tests (SCTs)](https://datacamp.github.io/testwhat/index.html) used by the EWB platform to evaluate the correctness of the code submitted in exercise code blocks.
    -   The EWB platform compares exercise block code to solution block code using the SCTs in the test code block.
    -   Test code blocks must follow an exercise code block, and will automatically be associated with the exercise code block it most closely follows.
    -   Use the `type=test` code block option in the code block header to designate a test code block.
    -   Example code block header: `{r, type=test}`.
5.  **Hidden Code Blocks**
    -   Hidden code blocks are executable locally, but are not executed on the EWB platform.
    -   Hidden code blocks are *not* visible to learners in the rendered lesson.
    -   Hidden code blocks are primarily used during lesson development when course creators need to run or verify code without exposing it to learners.
    -   A common use case is to experiment with solution correctness tests (SCTs).
    -   When testing SCTs locally, no error = test passed.
    -   Use the `type=hide` code block option in the code block header to designate a hidden code block.
    -   Example code block header: `{r, type=hide}`.
6.  **Verbatim Code Blocks**
    -   Verbatim code blocks are used to display example code to learners for instructional purposes only.
    -   Learners can view the code in verbatim code blocks, but they cannot execute or submit the code.
    -   Therefore, verbatim code blocks never generate results.
    -   To create a verbatim code block, wrap a exercise code block with four backticks and the name of the programming language *without* curly braces.
    -   Example verbatim code block: \`\`\`\``r`
7.  **Results-only Code Blocks**
    -   Learners cannot view the code in these blocks, but they can see the output that results from running them.
    -   Results-only code blocks are not yet supported on the EWB platform.
    
[Top](#top)

# 📚 Examples

## Initial code block

Initial code blocks contains code that is run in the background when the lesson is loading.

```` r
```{r, type=initial}
library(testwhat)
library(dplyr, warn.conflicts = FALSE)
library(ggplot2, warn.conflicts = FALSE)

df <- data.frame(
  id = c("001", "002", "003", "004"),
  gender = c("Male", "Male", "Female", "Female"),
  height = c(71, 69, 64, 65),
  weight = c(190, 176, 130, 154)
)
```
````

```{r, type=initial}
# -----------------------------------------------------------------------------
# Initial Code Block
# - Initial code blocks contains code that is run in the background when the 
#   lesson is loading.
# - They are commonly used to load packages and data needed for the lesson.
# -----------------------------------------------------------------------------
library(testwhat)
library(dplyr, warn.conflicts = FALSE)
library(ggplot2, warn.conflicts = FALSE)

df <- data.frame(
  id = c("001", "002", "003", "004"),
  gender = c("Male", "Male", "Female", "Female"),
  height = c(71, 69, 64, 65),
  weight = c(190, 176, 130, 154)
)
```

## Exercise code blocks

Exercise code blocks are where learners write, edit, and submit code.

```` r
```{r}
# Assign the value 15 to an R object named `x`.
x <- __
```
````

```{r}
# Assign the value 15 to an R object named `x`.
x <- __
```

## Solution code blocks

Solution code blocks contain solution code for a coding exercise.

```` r
```{r, type=solution}
# Assign the value 15 to an R object named `x`.
x <- 15
```
````

```{r, type=solution}
# Assign the value 15 to an R object named `x`.
x <- 15
```

## Test code blocks

Test code blocks contain [submission correctness tests (SCTs)](https://datacamp.github.io/testwhat/index.html) used by the EWB platform to evaluate the correctness of the code submitted in exercise code blocks.

```` r
```{r, type=test}
# Solution correctness test
ex() %>% check_object("x") %>% check_equal()
```
````

```{r, type=test}
# Solution correctness test
ex() %>% check_object("x") %>% check_equal()
```

## Hidden code blocks

Hidden code blocks are executable locally, but are not executed on the EWB platform.

```` r
```{r, type=hide}
# Run local tests that are hidden from learners.
# No error = no problem.

# Solution code
solution <- "x <- 10"

# Simulate a learner submission
submission <- "x <- 10"

# Setup the exercise state
setup_state(
  sol_code = solution,
  stu_code = submission
)

check <- ex() %>% 
  check_object("x") %>% 
  check_equal(incorrect_msg = "Did you set the value of `x` to 10?")
  success_msg("Custom message: Great job! You're getting _so_ goot at object assignment!")
```
````

```{r, type=hide}
# Hidden Code Block 
# Run local tests that are hidden from learners.
# No error = no problem.

# Solution code
solution <- "x <- 15"

# Simulate a learner submission
submission <- "x <- 15"

# Setup the exercise state
setup_state(
  sol_code = solution,
  stu_code = submission
)

check <- ex() %>% 
  check_object("x") %>% 
  check_equal(incorrect_msg = "Did you set the value of `x` to 15?")
  success_msg("Custom message: Great job! You're getting _so_ goot at object assignment!")
```

## Verbatim code blocks

Verbatim code blocks are used to display example code to learners for instructional purposes only.

```` r
```{r}
# This code block can be viewed, but not run.
mean(c(1, 2, 3))
```
````

## Results-only code blocks

Learners cannot view the code in these blocks, but they can see the output that results from running them.
Course authors may want to use this type of code block to display an output — such as a plot — without distracting learners with the underlying code.
For example, a course author may want to show a normal distribution curve to illustrate a concept without explaining the complex code that generates it (as in the code block below).

```{r}
#| echo: false

# We want to create this plot for a lesson, but we don't want learners to get 
# distracted by the code used to create the plot.

mean      <- 68
sd        <- 10.95
limits    <- c(mean - 4 * sd, mean + 4 * sd)
my_breaks <- purrr::map_dbl(seq(-4, 4, 1), ~ mean + . * sd)
peak      <- dnorm(mean, mean = mean, sd = sd)

shaded <- function(x, n_sds) {
  y <- dnorm(x, mean = mean, sd = sd)
  y[x < (mean - n_sds * sd) | x > (mean + n_sds * sd)] <- NA
  y
}

y_labels <- function(x) {
  out <- dnorm(x, mean = mean, sd = sd)
  out
}

ggplot(tibble(x = c(limits[1], limits[2])), aes(x = x)) + 
  stat_function(fun = dnorm, args = list(mean = mean, sd = sd)) +
  annotate("segment", x = 68, xend = 68, y = 0, yend = peak, color = "red", linetype = "dashed") + 
  scale_x_continuous("Heights", breaks = my_breaks) +
  # Add shaded area for 68%
  stat_function(fun = shaded, args = list(n_sds = 3), geom = "area", fill = "#005493", alpha = 0.2) +
  geom_text(aes(x = my_breaks[c(4, 6)], y = y_labels(my_breaks[c(4, 6)]), label = "1 SD \n 68%"), nudge_y = 0.007) +
  # Add shaded area for 95%
  stat_function(fun = shaded, args = list(n_sds = 2), geom = "area", fill = "#005493", alpha = 0.2) +
  geom_text(aes(x = my_breaks[c(3, 7)], y = y_labels(my_breaks[c(3, 7)]), label = "2 SD \n 95%"), nudge_y = 0.005) +
  # Add shaded area for 99%
  stat_function(fun = shaded, args = list(n_sds = 1), geom = "area", fill = "#005493", alpha = 0.2) +
  geom_text(aes(x = my_breaks[c(2, 8)], y = y_labels(my_breaks[c(2, 8)]), label = "3 SD \n 99%"), nudge_y = 0.003) +
  # Change theme
  theme_classic() +
  theme(
    axis.line.y = element_blank(), axis.text.y = element_blank(), 
    axis.ticks.y = element_blank(), axis.title.y = element_blank()
  )

rm(mean, sd, limits, my_breaks, peak, shaded, y_labels)
```

Currently, results-only code blocks are **not yet supported** on the EWB platform.
In many cases, the best alternative is to generate the desired output in a separate file or hidden code block and then insert a screenshot or image of the result directly into the lesson.

## Summary of Conventions

1.  Use **Initial Code Blocks** (`{r,type=initial}`) for setup code.
2.  Use **Exercise Code Blocks** (`{r}`) for executable code.
3.  Use **Solution Code Blocks** (`{r,type=solution}`) for solutions.
4.  Use **Test Code Blocks** (`{r,type=test}`) for SCTs.
5.  Use **Hidden Code Blocks** (`{r,type=hide}`) for development and testing.
6.  Use **Verbatim Code Blocks** (`r`) for display-only code.
7.  Add **Hints** below relevant code blocks using the `<!-- HINT: -->` format.

By following these conventions, your markdown files will be well-structured and easy to parse.

[Top](#top)

# 💡 Hints

Hints can be added below any code block using the following format:

## Syntax:

``` html
<!-- HINT:
[POINTS=33]
Hints provide supportive nudges that guide learners toward the solution without giving away the answer.

[TITLE=Here is a Title, POINTS=33]
- Hint titles should be brief and written in title case.

[TITLE=Solution, POINTS=100]
- The final hint will be the solution. It should remove the remainder of the points.
- x <- "hint"
-->
```

```{r}
# Hypothetical test code block.
# Write hints below the test code block using the syntax shown above.
x <- "hint"
```

```{=html}
<!-- HINT:
[POINTS=33]
Hints provide supportive nudges that guide learners toward the solution without giving away the answer.

[TITLE=Here is a Title, POINTS=33]
- Hint titles should be brief and written in title case.

[TITLE=Solution, POINTS=100]
- The final hint will be the solution. It should remove the remainder of the points.
- x <- "hint"
-->
```

### Hint Titles

Hint titles are optional but encouraged, especially when a coding exercise includes multiple, non-sequential hints.
A well-written title helps learners choose the hint that best aligns with the part of the task they’re struggling with — reducing confusion and improving efficiency.

✅ When to Use Titles

-   The final (or possibly only) hint containing the solution code should always have the title "Solution".

-   Use a title when there are multiple independent hints and learners may benefit from knowing which code block or section each hint addresses.

-   Titles are helpful for multi-blank code blocks, especially when hints don't build on one another.

-   If a hint is part of a linear, scaffolded sequence of hints that build on each other (e.g., where you might otherwise write "Hint 1", "Hint 2", etc.), a title may be omitted to avoid redundancy.

-   If the exercise has only one hint (in addition to the solution), a title may be omitted.

🔎 **Tip:** Ask yourself, *“Would this title help a learner pick the right hint to view?”* If not, it might not be needed.

🧠 Title Content Guidelines

-   Write in title case

-   Keep it brief — no more than a few words

-   Use titles that describe which part of the code block or task the hint applies to (e.g., a specific blank, argument, or step)

-   Avoid vague, conversational, or numbered titles unless they aid clarity

🤔 About Titles Like “First Blank,” “Second Blank”

-   These titles are clear and functional for short, multi-blank code blocks where:

    -   Each blank is independent

    -   The order matters

    -   It’s not practical to describe the blank in a more semantic way

However, **consider more descriptive titles** if space allows — e.g., *“File Name Argument”* or *“Missing Value Parameter”*.
These improve transparency without requiring learners to count blanks or interpret order.

> ✅ Acceptable:\
> `[TITLE=First Blank, POINTS=25]`\
> `[TITLE=Second Blank, POINTS=25]`

> ✅ Possibly better:\
> `[TITLE=First Blank - Read Function, POINTS=25]`\
> `[TITLE=Second Blank - col_positions Argument, POINTS=25]`

✅ Examples of Good Titles

<!-- I think these examples can be better. Add to this list as you work on real coding exercises. -->

> `[TITLE=Check File Name, POINTS=25]`\
> `[TITLE=Set Working Directory, POINTS=25]`\
> `[TITLE=Wrap With Quotes, POINTS=25]`\
> `[TITLE=Solution, POINTS=100]`

### Using Bullets in Hints

Use bullets sparingly to reduce cognitive load when:

-   Listing multiple acceptable approaches or key functions

-   Breaking down a multi-step task into simpler parts

**Do:**

``` html
<!-- HINT:
[POINTS=50]
- Use `mean()` to compute the average.
- You might also consider `median()` if the data are skewed.

[TITLE=Solution, POINTS=100]
- mean(x)
- median(x)
-->
```

**Don’t:**

-   Overload bullets with full code chunks

-   Use bullets for tasks that could be better phrased as single-sentence questions

### KP deductions

Epi-Workbench uses Knowledge Points (KP) to reward persistence and reduce the pressure of getting things right on the first try.
Learners are only penalized for the hints they view, and there's a built-in safeguard that prevents their KP from going negative.

To ensure consistency and fairness across exercises, please follow these scoring rules:

-   Hints can be viewed in any order.
-   Learners are only penalized for hints they open.
-   The maximum total KP deduction is always 100, regardless of how many hints are viewed.
-   Each hint should specify its point deduction using the \[POINTS=...\] tag.
-   A hint's point deduction = 100 / total number of hints in that exercise.
-   Always include a final solution hint with \[TITLE=Solution, POINTS=100\].
-   Even if all hints are viewed, the total KP deduction is capped at 100.

📌 **Important:** The `[TITLE=Solution, POINTS=100]` block should always be the final hint in the block and should present the full, correct solution.

✅ Example:

If an exercise has 4 hints total (3 scaffolding hints + 1 solution), each scaffold hint is worth 25 points:

```{=html}
<!-- HINT:
[POINTS=25]
Make sure the file name matches exactly, including the extension.

[POINTS=25]
The file you need is called "Alcohol Study 1.xls".

[POINTS=25]
Remember to wrap the file name in quotes.

[TITLE=Solution, POINTS=100]
alc_1 <- read_excel("Alcohol Study 1.xls")
-->
```

Learner KP Deductions (Using This Example)

| **Hints Viewed**           | **Total KP Deduction** |
|----------------------------|------------------------|
| Only Hint 1                | –25                    |
| Hints 1 + 3                | –50                    |
| Solution only              | –100                   |
| Any combination + Solution | –100 (maximum cap)     |

## Writing helpful hints

Hints provide supportive nudges that guide learners toward the solution without giving away the answer.
They are especially useful when learners are stuck, introducing new concepts, or working on multi-step tasks.

### How Much to Reveal

Hints should guide, not give away.
Whenever possible, frame hints as leading questions that encourage critical thinking and recall.
However, when a concept is new or particularly complex, it's okay to be more direct.

-   Use questions when learners should be expected to reason or recall:
    -   "Did you remember to group the data before summarizing?"
-   Use directives when the focus is syntax or when getting stuck would feel arbitrary:
    -   "Use the `n()` function to count the number of rows in each group."
-   Avoid giving full answers unless the goal is to reduce frustration and keep momentum in early or scaffolded exercises.

✅ Recommended balance: Hints should move learners one step closer to the solution, not all the way there (except in early lessons or after several failed attempts).

### Match Hint Detail to Exercise Type

Adjust the depth and directness of hints based on the type and difficulty of the lesson:

| **Exercise Type** | **Hint Style** |
|----|----|
| **Intro-level exercises** | Direct, supportive guidance — include syntax or function names |
| **Intermediate lessons** | Leading questions and strategic nudges |
| **Labs** | Clarifying process or logic — minimal syntax help |
| **Culminating exercises** | Minimal hints. Focus on breaking down the task, not how to code it |

🪄 When in doubt, ask: What would keep the learner making progress without short-circuiting the learning opportunity?

## Hint appendix

### Hint for run-without-modification code blocks

``` html
<!-- HINT:
[POINTS=0]
- Please submit the code in this block without making any changes.
- If the code has been modified, please click the reset button (🔄) on the code block toolbar along the left edge of the block to restore it to its original state.
-->
```
