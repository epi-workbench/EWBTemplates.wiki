> [!WARNING]  
> 2025-06-12: This page needs to be updated to reflect the switch from `testwhat` to `testthat`. However, the process isn't solidified yet.

> [!NOTE]  
> As you work on this guide, it's fine to write something down that seems like it will be helpful or make sense and then change your mind later when you try using it in practice. That's totally fine. Just remember to come back and update this guide. Even better to provide an example of why the previous guidance didn't work out as expected.

This page is a reference for writing `testthat` tests for Epi-Workbench coding exercises. It is not intended to comprehensively document the `testthat` package. For full documentation, see `testthat` [documentation](https://testthat.r-lib.org/).

# Page contents

-   [Test Feedback Message Style Guide](#test-feedback-message-style-guide)
-   [Examples of Feedback Messages](#examples-of-feedback-messages)

# Test Feedback Message Style Guide

The focus here is on writing clear, helpful, and consistent **feedback messages**, particularly when an SCT fails. These messages appear automatically unless overwritten by a custom `missing_msg`, `incorrect_msg`, or `success_msg`.

## When to Use Custom Feedback Messages

We do **not** need a custom message for every SCT.

Use the **default message** when:

-   The test failure clearly implies what went wrong
    -   Example exercise: The learner is supposed to load the `dplyr` package with `library(dplyr)`.
    -   Example default SCT message: "Have you correctly called the `library()` function to load the `dplyr` package?".
-   The SCT targets a single, specific issue that learners can fix without extra guidance.
    -   Example exercise: The exercise block contains `___(alc_1)` and the learner is supposed to change it to `str(alc_1)`
    -   Example default SCT message: "Have you called `str()`?".

Write a custom message when:

<!-- It isn't clear to me what all of these mean. I need to modify, delete, and/or add examples to clarify. -->

-   The default message would confuse learners (e.g., vague or overly technical).

-   The SCT checks structure or logic, not just presence or value (e.g., order of operations, function argument, use of `drop = FALSE`).

-   The code has multiple blanks or steps and the learner might not know which one is wrong.

-   You want to reinforce a concept (e.g., coercing variables to factors).

-   You want to give scaffolded, friendly encouragement or redirection.

## Writing Good Feedback Messages

Good feedback messages:

-   Are short (ideally 1–2 lines).

-   Identify where the problem is, but not necessarily what the correct answer is.

-   Are guiding, not giving. Think nudge, don't solve.

-   Are consistent across exercises, so learners know what to expect.

-   Often prefer questions over statements

-   Avoid revealing the solution unless it's a simple mechanical error (e.g., typo or missing object), avoid showing exact code in feedback.

**Examples:**

❌ “This is wrong.”

✅ "We are creating an object named `alc_1`. The code above creates an object named `alc_2`."

❌ “Set `skip = 1?`”

✅ “Did you remember to set `skip =` to the correct value?"

❌ “Use `read_csv()` instead.”

✅ “Did you use the correct function to read comma separated values?”

## Adjusting Feedback by Exercise Type

Feedback tone and depth should match the exercise type and learner expectations.

| Exercise Type | Feedback Style |
|----|----|
| **Basic coding exercise** | Friendly, guiding, slightly more specific if needed |
| **Lab exercise** | Still guiding, a little less specific to promote synthesis |
| **Culminating exercise** | Minimal. Only nudge if learner is way off (e.g., wrong function) |

<!-- We may want to add some examples here over time. -->

## SCT Feedback vs. Hints

|   | **SCT Feedback** | **Hints** |
|----|----|----|
| **Shown when** | Learner runs incorrect code | Learner explicitly asks for help |
| **Tone** | Subtle, light, non-directive | More detailed, layered, and explanatory |
| **Form** | Guiding questions, error location | Guiding questions, encourage critical thinking |
| **Content** | Where the issue is, not how to fix it | Conceptual scaffolding, partial or whole solutions |

> Think of SCT feedback as a polite tap on the shoulder and hints as a whispered clue after raising your hand.

[Top](#top)

# Examples of Feedback Messages

## The `check_library()` function

I this example the learner is asked to load the `dplyr` package.

Solution block:

```` r
```{r, type=solution}
library(dplyr)
```
````

SCT with default feedback message:

```` r
```{r, type=test}
ex() %>% check_library("dplyr")
```
````

In this example, there's no need to write a custom SCT message. The default message, "Have you correctly called the `library()` function to load the `dplyr` package?" is sufficient.

## The `check_object()` function

In this example, the learner is asked to import an Excel file. We write an SCT to make sure they imported the data to an object named `alc_1` exactly.

Solution block:

```` r
```{r, type=solution}
alc_1 <- read_excel("Alcohol Study 1.xls")
```
````

SCT with default feedback message:

```` r
```{r, type=test}
ex() %>% check_object("alc_1") 
```
````

The default feedback message returned by the SCT is: "Did you define the variable `alc_1` without errors?"

This feedback might be useful, but in some cases it might be too vague. An alternative approach would be to add a feedback message like the following.

SCT with custom feedback message:

```` r
```{r, type=test}
# Confirm alc_1 exists and was named correctly
ex() %>% 
  check_object(
    "alc_1",
    undefined_msg = "Did you assign the imported data to an object named `alc_1` exactly?"
  )  
```
````

## The `check_function()` function

In this example, the learner is asked to import an Excel file. We write an SCT to make sure they used the `read_excel()` function to do so.

Solution block:

```` r
```{r, type=solution}
alc_1 <- read_excel("Alcohol Study 1.xls")
```
````

SCT with default feedback message:

```` r
```{r, type=test}
ex() %>% check_function("read_excel")
```
````

The default feedback message returned by the SCT is: "Have you called `read_excel()`?"

This feedback might be useful, but in some cases it might also be too directed. An alternative approach would be to add a feedback message like the following.

SCT with custom feedback message:

```` r
```{r, type=test}
# Confirm that the learner used the `read_excel()` function
ex() %>% 
  check_function(
    "read_excel",
    not_called_msg = "Did you use the correct function to import an Excel file?"
  )
```
````

## The `check_arg()` function

In this example, the learner is asked to import an Excel file. We write an SCT to make sure they passed the correct file path - `"Alcohol Study 1.xls"` - to the `read_excel()` function.

Solution block:

```` r
```{r, type=solution}
alc_1 <- read_excel("Alcohol Study 1.xls")
```
````

SCT with default feedback message:

```` r
```{r, type=test}
ex() %>% 
  check_function(
    "read_excel",
    not_called_msg = "Did you use the correct function to import an Excel file?"
  ) %>%
  
  # Confirm that the learner passed the correct file to the `read_excel()` function
  check_arg("path") %>% check_equal()
```
````

The default feedback message returned by the SCT is: "Check your call of `read_excel()`. Did you correctly specify the argument `path`? There might be a typo in there."

This feedback might be useful, but in some cases it might also be too vague. For example, the learner not realize what "Did you correctly specify the argument `path`" means. An alternative approach would be to add a feedback message like the following.

SCT with custom feedback message:

```` r
```{r, type=test}
ex() %>% 
  check_function(
    "read_excel",
    not_called_msg = "Did you use the correct function to import an Excel file?"
  ) %>%
  
  # 2 - Confirm that the learner passed the correct file to the `read_excel()` function
  check_arg("path") %>% check_equal("Did you use the correct file name?")
```
````

In this case, passing the additional feedback message to the `check_equal()` function doesn't eliminate the default feedback message, it adds to it. So, the learner sees: "Check your call of `read_excel()`. Did you correctly specify the argument `path`? Did you use the correct file name?" However, this additional information appended to the end of the default feedback message might make a big difference for the learner.

[Top](#top)