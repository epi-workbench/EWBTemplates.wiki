> [!WARNING]  
> 2025-06-12: This page needs to be updated to reflect the switch from `testwhat` to `testthat`. However, the process isn't solidified yet.

This page explains how to structure your lesson using specific markers and code block conventions. Following these instructions will ensure that our system correctly extracts tests, solutions, hidden code, initial code, and more.

This guide provides instructions on how to write **solution blocks**, **test blocks**, **code blocks**, **hidden blocks**, and **hints** in markdown files using the required syntax.

# Page Contents

- [TL;DR – Quick Code Block Reference](#tldr-quick-code-block-reference)
- [Examples](#examples)
  - [Initial code block](#initial-code-block)
  - [Exercise code blocks](#exercise-code-blocks)
  - [Solution code blocks](#solution-code-blocks)
  - [Test code blocks](#test-code-blocks)
  - [Hidden code blocks](#hidden-code-blocks)
  - [Verbatim code blocks](#verbatim-code-blocks)
  - [Noeval code blocks](#noeval-code-blocks)
    - [✅ Use cases](#NA)
  - [Results-only code blocks](#results-only-code-blocks)
  - [Summary of Conventions](#summary-of-conventions)

# TL;DR – Quick Code Block Reference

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
7.  **Noeval Code Blocks**
    -   Noeval code blocks are visible to learners and can be executed.
    -   They are **not checked for correctness**, and therefore **do not prevent learners from moving on in the lesson**.
    -   Useful for showing code that is expected to produce an error (e.g., to teach error handling).
    -   Can serve as a flexible alternative to verbatim code blocks, allowing learners to experiment with editable examples.
    -   Use the `type=noeval` code block option in the header.
    -   Example code block header: `{r, type=noeval}`.
8.  **Results-only Code Blocks**
    -   Learners cannot view the code in these blocks, but they can see the output that results from running them.
    -   Results-only code blocks are not yet supported on the EWB platform.
    
[Top](#top)

# Examples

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

## Noeval code blocks

Noeval code blocks are a flexible tool for teaching code that may not run successfully. These blocks are visible to learners and can be executed like any other code block, but they are **not checked for correctness**, and therefore **do not prevent learners from moving on in the lesson.**

```{r, type=noeval}
# R is a case-sensitive language
# The code below will return an error
x <- 2
X
```

### ✅ Use cases

- Teaching learners how to identify and fix errors
- Demonstrating edge cases or bad inputs
- Providing sandbox-like spaces for experimentation
- Serving as a more flexible alternative to verbatim code blocks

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
7.  Use **Noeval Code Blocks** (`{r, type=noeval}`) to let learners run code that doesn’t need to be checked for correctness.

By following these conventions, your markdown files will be well-structured and easy to parse.

[Top](#top)