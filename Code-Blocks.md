<!-- 🔴 Come back and run this through ChatGPT. -->

<!-- 🔴 Search for other red dots before finalizing. -->

This page provides instructions on how to use the various different types of code blocks that are used to create EWB coding exercises. Specifically, it covers the use case and syntax for each code block type. Additionally, it covers format and style for guidelines.

# Page Contents

- [Quick Code Block Reference](#quick-code-block-reference)
- [Examples](#examples)
  - [Initial code block](#initial-code-block)
  - [Exercise code blocks](#exercise-code-blocks)
  - [Solution code blocks](#solution-code-blocks)
  - [Test code blocks](#test-code-blocks)
  - [Hidden code blocks](#hidden-code-blocks)
  - [Verbatim code blocks](#verbatim-code-blocks)
  - [Non-Evaluated code blocks](#non-evaluated-code-blocks)
    - [✅ Use cases](#NA)
  - [Results-only code blocks](#results-only-code-blocks)
  - [Summary of Conventions](#summary-of-conventions)

# Quick Code Block Reference

In general, the types of code blocks used by the EWB platform include:

1. **Initial Code Blocks** (`{r,type=initial}`): Use for setup code - not seen by learners.
2. **Exercise Code Blocks** (`{r}`): Use for executable code and code scaffolding.
3. **Solution Code Blocks** (`{r,type=solution}`): Use for documenting solution code - not seen by learners.
4. **Hidden Code Blocks** (`{r,type=hide}`): Use for developing and testing Code Submission Tests (CSTs) - not seen by learners.
5. **Test Code Blocks** (`{r,type=test}`): Use for Code Submission Tests (CSTs) - not seen by learners.
6. **Non-Evaluated Code Blocks** (`{r, type=noeval}`): Use to let learners run code that doesn’t need to be checked for correctness.
7. **Verbatim Code Blocks** (`r`): Use for display-only, non-executable, code.

<!-- 🔴 Non-Evaluation code blocks can be run, but aren't submitted to CSTs and don't accumulate knowledge points. verbatim code blocks can't be run or submitted. -->

This guide discuss each of these code block types in greater depth below.

# Initial Code Blocks

-   Initial code blocks contains code that is run in the **background** when the lesson is loading.
-   They are commonly used to load packages and data needed for the lesson.
-   They are invisible to learners.
-   If an initial block is present in the lesson content, any code written in the "Initial Code" tab of the EWB Lesson Edit page is automatically overwritten by the content of this block. If no initial block is present in the lesson content, you can use the "Initial Code" tab to write your initial code.
-   Use the `type=initial` code block option in the code block header to designate an initial code block.
-   Optionally insert an initial code block into the active Quarto lesson file at the current cursor location using the `Insert Initial Code Block` RStudio Addin after installing the [EWBTemplates](https://github.com/epi-workbench/EWBTemplates) package.

## Example initial code block syntax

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

[Top](#top)

# Exercise Code Blocks

-   Exercise code blocks are where learners **write**, **edit**, and **submit** code.
-   No special syntax is needed in the code block header to designate an exercise code block.
-   Exercise code blocks should usually include code scaffolding (described in detail below).
-   The left edge of exercise code blocks are shaded red until they are successfully completed, then it turns green. This is a visual cue for learners, showing them which exercise code blocks still need to be completed before they can move on to the next lesson.

## Example exercise code block syntax

```` r
Assign the value 15 to an R object named `x`.

```{r}
x <- ____
```
````

## Writing exercise code blocks

One of the more unique aspects of the EWB platform is that it allows learners to **write**, **edit**, and **submit** code and receive real-time feedback about it. When done well, this makes the EWB platform thought provoking and fun for learners. When done poorly, it can result in a frustrating experience instead. So, how do we ensure a thought provoking and experience instead of a frustrating one?

### 1. Clear instructions

We start by writing clear instructions that outline what the learner should do to complete the coding exercise in a consistent style and format. 

For example, let's say that we are working on a lesson where the learner has already created a data frame called `census` and crated a factor variable in the `census` data frame called `region_f`. Now, we want learners to calculate the count of observations within each level of `region_f`. There are many ways we could write instructions for this exercises, but not all of them are equally helpful. It's impossible to cover every possible way instructions could be suboptimally helpful, but we can cover some of the most common.

Too terse: "Calculate the frequency of the `region_f`." In addition to being vague, these instructions are short, terse, and unfriendly. Try to make instructions friendly, collaborative, and exciting. For example, "Next, let's see how many states fall in each region. To do that, let's..."

Overly technical: "Describe the marginal frequency distribution of the `region_f` factor vector." This sentence includes some technical jargon that may not be necessary. Of course, we want to teach learners important professional terminology that they are likely to encounter in the real-world, but we should do so gently. Therefore, we should strive to use more approachable language all else being equal - especially in lessons geared toward novices, and make sure to introduce and define technical jargon the first time it's used (at a minimum).

Too vague: 
  With regard to the process: "Next, let's determine the number of states that fall into each region of the United States by calculating the number of observations that fall into each category of the `region_f` column of the `census` data frame." These instructions clearly communicate the data we expect learners to analyze, but they say little about _how_ we expect them to perform the analysis (i.e., manually, using a specific function, etc.) or what format we are expecting the results to be in (e.g., a table, a list, a chart, etc.). It's possible that these missing details would be obvious to most people in context, for example, perhaps the entire lesson is about using the `table()` function, and the `table()` function can only return results in a single format, but at the very least, we should always critically examine our assumptions about what should be obvious.
  With regard to the data: "Next, let's determine the number of states that fall into each region of the United States using the `table()` function." These instructions clearly communicate the process we want learners to use to conduct the analysis, but but they say little about which data source we want them to use or what format we are expecting the result to be in (e.g., a table, a list, a chart, etc.). It's possible that these missing details would be obvious to most people in context, for example, perhaps the `census` data frame is on only data frame available in the lesson and the contents of the `region_f` column have been discussed extensively, but we should always critically examine our assumptions about what should be obvious. 
  With regard to the result/outcome: "Next, let's create a bar chart showing the number of observations that fall into each category of the `region_f` column of the `census` data frame." These instructions clearly communicate the result we want learners to arrive at - a bar chart, and the data we want them to analyze - the `region_f` column of the `census` data frame. However, they say little about which function we want them to use. For example, base R, `ggplot2`, or something else. It's possible that these missing details would be obvious to most people in context, for example, perhaps the entire lesson is about creating bar charts with the `ggpot2` package, but at the very least, we should always critically examine our assumptions about what should be obvious. 
  
Overly prescriptive (no room for critical thinking): Suboptimal questions aren't always suboptimal because of what they've left out. It's possible for them to be so detailed and prescriptive that they don't leave any room for critical thinking. For example, "Next, let's determine the number of states that fall into each region of the United States by calculating the number of observations that fall into each category of the `region_f` column of the `census` data frame. To do so, please type `table(census$region_f)` into the code block below." These instructions are clear and leave little room for ambiguity, but they also leave little room for critical thinking and knowledge acquisition. Of course, there are be times when this level of prescriptiveness is appropriate - typically, when introducing a new concept, but as a rule we want to guide learners towards solutions rather than give them solutions when it makes pedagogical sense to do so. 

Not enough context: 

Of course, context matters. For example, a set of instructions that are overly prescriptive or overly technical in an early lesson introducing a topic for the first time may be totally appropriate in a more advanced lesson. Or, there may only be one data frame used in the lesson and going into detail about which data frame to use could be unnecessary. Additionally, the amount and quality of code scaffolding (discussed below) will frequently determine the content of our instructions. 

To summarize:
- <!-- 🔴 Ask ChatGPT so summarize. -->

### 2. Code scaffolding

Code scaffolding is the fully or partially completed solution to the coding exercise that is pre-written into exercise code blocks. In addition to providing clear instructions, code scaffolding helps learners develop a clearer picture of the expected solution they are being guided toward. 

There are three ways exercise code blocks can initially be presented to learners when they open a new lesson:

1. An exercise code block can initially include **the fully complete** expected solution code (i.e., complete code scaffolding). We also refer to these code blocks as **No Modification Code Blocks**. For example:

````r
Next, submit the code below to determine the number of states that fall into each region of the United States using the factor version of the `region` column we created above.

```{r}
census |> count(region_f)
```
````

In the example above, the exercise code block is initially presented to learners with the fully complete expected solution code pre-written. The learners don't need to write new code or edit the existing code. They simply need to view the code, press the submit button, the view the results.

Why would we provide learners with fully complete code scaffolding? There are typically two circumstances where this might make sense:
1. When we are introducing a brand-new concept for the first time and we want learners to simply see the correct code and returned result. In this case, the course author should generally also provide some explanatory narrative text explaining what the code does, as well as the significance of the returned result.
2. The code uses a concept that has already been covered extensively, is a necessary intermediate step that needs to be run to get to the next code block containing the code of greater interest, but we don't want it to distract learners for the concept that the lesson is really trying to focus on. 

Also notice that we were able to make the instructions more succinct given this additional context.

2. An exercise code block can initially include **part** of the expected solution code (i.e., partial code scaffolding). For example:

````r
Next, let's determine the number of states that fall into each region of the United States using the factor version of the `region` column we created above.

```{r}
census |> count(____)
```
````

In the example above, the exercise code block is initially presented to learners with a significant portion of the expected solution pre-written. We use four consecutive underscores (`____`) as a visual cue to learner indicating the portion of the code they need to edit. In this example, it is clear that we want them to use the census data frame and the `count()` function. Given this additional context, we were also able to make the instructions more succinct.

In the example above we are really testing learners' understanding of which column of `census` to use to complete the task, and possibly their knowledge of how to use the `count()` function. If we instead wanted to instead test to make sure that they knew which function to select to complete the task, we could modify the exercise like this:

````r
Next, let's determine the number of states that fall into each region of the United States using the factor version of the `region` column we created above. Please replace the blank in the code below with the function from the `dplyr` package we've been using to calaculate the count of observations within each level of a categorical variable.

```{r}
census |> ____(region_f)
```
````

Notice that we once again changed the instructions in response to the change in the code scaffolding.

> [!WARNING]
> - Each exercise code block within a lesson **must be unique**.
> - The CSTs may not function correctly if two or more exercise code blocks within a lesson have contain the same code.
> - One option for getting around this issue is to use a different number of underscores in partially scaffolded code for each code block that would otherwise wouldn't be unique. For example `census |> ____(region_f)` (four underscores) and `census |> _____(region_f)` (five underscores).
> - However, `census |> ____(region_f)` (four underscores) and `census |> ____(age_60_f)` (also four underscores) is fine. Although, they both contain four underscores, they are still unique.

3. An exercise code block can initially include **none** of the expected solution code (i.e., no code scaffolding). For example:

````r
Next, let's determine the number of states that fall into each region of the United States by calculating the number of observations that fall into each category of the `region_f` column of the `census` data frame.

```{r}
____
```
````

> [!WARNING]
> - Exercise code blocks cannot be completely blank. 
> - If they are, the EWB parser will return the following error: `Code Block not found`. 
> - The next best option is to add four underscores `____` and nothing else.
> - If more than one empty code block is needed within a single lesson, the number of underscores used must be different in each of them.

Presenting learners with an empty code block provides the greatest challenge to learners, but it also has the greatest potential to create frustration - both for the learner and the course author(s). For a given coding exercise, there can often be more than one valid solution. Therefore, presenting learners with an empty code block can invite ambiguity. For instance, the following solutions to the example above are just some of the possible solutions that could be considered correct:

````r
Next, let's determine the number of states that fall into each region of the United States by calculating the number of observations that fall into each category of the `region_f` column of the `census` data frame.

```{r}
table(census$region_f)
```

```{r}
table(census["region_f"])
```

```{r}
table(census[["region_f"]])
```

```{r}
census |> count(region_f)
```

```{r}
census |> CrossTable(region_f)
```
````

Not only is it possible that this level of ambiguity will increase the likelihood of learner frustration because they don't know what solution we are looking for, but it can also create frustration for course authors. We now have to consider a much larger set of possible solutions to write CSTs for than if we were slightly more directive about the solution we are looking for.

In general, course authors should strive to use partial code scaffolding more than complete code scaffolding and no code scaffolding.

To summarize:
- <!-- 🔴 Ask ChatGPT so summarize. -->

### 3. More code blocks over longer code blocks 

As a general rule, it's better for a lesson to include more exercise code blocks that focus on teaching or practicing a limited number of concepts than it is to write long, complicated code blocks that test many concepts simultaneously. "Long," "Complicated," and "Many concepts" are admittedly ambiguous. As a rule of thumb, if you need more than three blanks in your partially scaffolded code, you may want to consider breaking it up into multiple code blocks. Likewise, if you need more than 5 or so CSTs, or you are having trouble getting your CSTs to work correctly, you may want to consider breaking the code up into multiple code blocks.

<!-- 🔴 Add an example of a long code block vs. more code blocks. -->

[Top](#top)

# Solution Code Blocks

-   Solution code blocks contain the solution code for the preceding exercise code block.
-   They are used by course authors to document the desired solution, or set of solutions, for each exercise code block.
-   They are invisible to learners and ignored by the EWB parser.
-   Use the `type=solution` code block option in the code block header to designate a solution code block.
-   Optionally insert a solution code block into the active Quarto lesson file at the current cursor location using the `Insert Solution Code Block` RStudio Addin after installing the [EWBTemplates](https://github.com/epi-workbench/EWBTemplates) package.

## Example solution code block syntax

```` r
```{r, type=solution}
# Assign the value 15 to an R object named `x`.
x <- 15
```
````

[Top](#top)

# Hidden code blocks

-   Hidden code blocks are executable locally, but are not executed on the EWB platform.
-   Hidden code blocks are *not* visible to learners in the rendered lesson.
-   Hidden code blocks are primarily used during lesson development when course creators need to run or verify code without exposing it to learners.
-   A common use case is to experiment with Code Submission Tests (CSTs).
-   Use the `type=hide` code block option in the code block header to designate a hidden code block.
-   Optionally insert a hidden code block into the active Quarto lesson file at the current cursor location using the `Insert Hidden Code Block` RStudio Addin after installing the [EWBTemplates](https://github.com/epi-workbench/EWBTemplates) package.

## Example hidden code block syntax

```` r
```{r, type=hide}
# Hidden Block for Local Testing Only
# -----------------------------------------------------------------------------

# Setup the simulated learner environment
learner_env <- new.env()
rm(list = ls(envir = learner_env), envir = learner_env)

# Simulated learner submissions
correct <- 'library(dplyr, warn.conflicts = FALSE)'
correct_without_warn_conflicts <- 'library(dplyr)'
correct_quoted_pkg <- 'library("dplyr")'
wrong_no_change <- 'library(____, warn.conflicts = FALSE)'
wrong_missing_pkg <- 'library(ggplot2)'
wrong_fn <- 'paste(dplyr)'
wrong_require <- 'require(dplyr)' # Not best practice, but it works

# Set the active submission
learner_code <- correct

# Gracefully evaluate code (prevents early error from stopping tests)
try(eval(parse(text = learner_code), envir = learner_env), silent = TRUE)

# Code Submission Tests (CSTs)
# -----------------------------------------------------------------------------

# 1 - Check that `____` was replaced with something
test_that("Did you replace the blanks in the code block?", {
  if (grepl("____", learner_code, fixed = TRUE)) {
    fail("It looks like your submission still contains `____`. Please replace `____` to complete the code.")
  } else {
    succeed()
  }
})

# 2 - Check to make sure the code is submitted without modification
# Since the learner is only expected to click submit and not modify the
# scaffolded code, a single exact match test is sufficient.
test_that("Submit `library(dplyr)` exactly", {
  if (trimws(learner_code) != "library(dplyr)") {
    fail("This code block already contains the correct code. Please submit it without making any changes. 
If you accidentally modified the code, click the reset button (🔁) on the toolbar to restore the original version. 
Want to experiment or try something different? Open the interactive code console (</>) to explore safely without affecting your submission.")
  } else {
    succeed()
  }
})
```
````

While hidden code blocks aren't strictly necessary - the EWB platform ignores them and learners never see them - they are **strongly** encouraged because they are be best way to locally experiment with CSTs. Here are the components of a standard hidden code block for developing CSTs:

- Setup the simulated learner environment: This creates a separate environment where stimulated learner submission code can be run with disrupting, or being disrupted by, the global environment. This is similar to what happens on the EWB platform.

- Simulated learner submissions: Write and use these simulated learner submissions to test your CSTs. If you are having trouble coming up with learner submissions, LLMs like ChatGPT and Gemini can often be helpful.

- Set the active submission: Replace the simulated learner submission name on the right side of the assignment arrow when you want to test a different simulated learner submission. For example to test what happens when the learner submits `library(ggplot2)` above, change `learner_code <- correct` to `wrong_missing_pkg`.

- Gracefully evaluate code (prevents early error from stopping tests): This tells R to run the simulated learner submission in the simulated learner environment.

- Code Submission Tests (CSTs): This is where you write your code submission tests. If you are having trouble writing CSTS, LLMs like ChatGPT and Gemini can often be a helpful place to start or get feedback on error messages.

[Top](#top)

# Test code blocks

-   Test code blocks contain Code Submission Tests (CSTs) used by the EWB platform to evaluate the correctness of the code submitted in exercise code blocks.
-   The EWB platform checks the correctness of the exercise block code using the CSTs in the test code block.
-   Test code blocks must follow an exercise code block, and will automatically be associated with the exercise code block it most closely follows.
-   Use the `type=test` code block option in the code block header to designate a test code block.
-   Optionally insert a test code block into the active Quarto lesson file at the current cursor location using the `Insert Test Code Block` RStudio Addin after installing the [EWBTemplates](https://github.com/epi-workbench/EWBTemplates) package.

## Example solution code block syntax

```` r
```{r, type=test}
# 1 - Check that `____` was replaced with something
test_that("Did you replace the blanks in the code block?", {
  if (grepl("____", learner_code, fixed = TRUE)) {
    fail("It looks like your submission still contains `____`. Please replace `____` to complete the code.")
  } else {
    succeed()
  }
})

# 2 - Check to make sure the code is submitted without modification
# Since the learner is only expected to click submit and not modify the
# scaffolded code, a single exact match test is sufficient.
test_that("Submit `library(dplyr)` exactly", {
  if (trimws(learner_code) != "library(dplyr)") {
    fail("This code block already contains the correct code. Please submit it without making any changes. 
If you accidentally modified the code, click the reset button (🔁) on the toolbar to restore the original version. 
Want to experiment or try something different? Open the interactive code console (</>) to explore safely without affecting your submission.")
  } else {
    succeed()
  }
})
```
````

A good workflow is to write all of your CSTs in the hidden code block and then copy and paste them into the test code block. Just the CSTs, not the other components of the hidden code block. If you want to make changes to your CSTs later for some reason, make them first in the hidden code block, then copy and paste them into the test code block again.

More generally, we suggest that every coding exercise follow this format:
1. Exercise code block. This is what learners will see.
2. Solution code block. Document the expected solution(s) for course author(s) and maintainer(s).
3. Hidden code block. Experiment with, and document, CSTs.
4. Test code block. Contain the CSTs the EWB platform will use to evaluate the exercise code block.

[Top](#top)

# Non-Evaluated code blocks

-   Non-Evaluated Code Blocks (noeval code blocks for short) are a flexible tool for teaching code that may not run successfully. These blocks are visible to learners and can be executed like any other code block, but they are **not checked for correctness**, and aren't worth knowledge points; however, **they must still be run before  learners can move on to the next lesson.**
-   Noeval code blocks are visible to learners and can be executed.
-   Useful for showing code that is expected to produce an error (e.g., to teach error handling).
-   Can serve as a flexible alternative to verbatim code blocks, allowing learners to experiment with editable examples.
-   Use the `type=noeval` code block option in the header.
-   The left edge of noeval code blocks are shaded light yellow until they are successfully completed, then it turns dark yellow. This is a visual cue for learners, showing them which noeval code blocks still need to be completed before they can move on to the next lesson. Although, noeval code blocks aren't graded and don't count for KP, they still have to be run before the learner can move on to the next lesson.
-   Optionally insert a non-evaluated code block into the active Quarto lesson file at the current cursor location using the `Insert No Evaluation Code Block` RStudio Addin after installing the [EWBTemplates](https://github.com/epi-workbench/EWBTemplates) package.

## Example no evaluation code block syntax

````r
```{r, type=noeval}
# R is a case-sensitive language
# The code below will return an error
x <- 2
X
```
````

## Choosing between non-evaluated code blocks and no-modification exercise code blocks

When designing exercises, it's important to choose the right type of code block based on the learning goal. Two special-case formats you may consider are non-evaluated (noeval) code blocks and no-modification blocks (i.e., regular `{r}` blocks that contain the solution by default). This section outlines when to use each one — and when to skip both.

Similarities:
- Both types of code blocks are visible to learners. 
- Both types of code blocks can be modified and run.
- Both types of code blocks must be completed before the learner move on to the next lesson.
 
 Differences:
- noeval code blocks generally contain the correct solution when initially presented to the learner, but they don't necessarily have to. The EWB platform only checks to make sure the code block is run, not that it contained any particular code when it was run. In theory, a course author could create a noeval code block they wanted the learner to complete -- including one that errors. In practice, there is rarely, if ever a reason to do this. No-modification code blocks, on the other hand, contain the solution when initially presented to the learner by definition. 
- noeval code blocks do not count for KP, but no-modification code blocks do.
- Course authors can write CSTs and hints for no-modification code blocks. They can not write CSTs and hints for noeval code blocks. So, the only feedback that noeval code blocks will return is the feedback that comes directly from the R parser.
- A noeval code block that produces an error will not prevent the learner from moving to the next lesson. A no-modification code block the produces and error will prevent the learner from moving on to the next lesson.

Use a Noeval Block (`{r, type=noeval}`) when:
- The block is intended to produce an error, such as when teaching debugging, exploring bad input, or demonstrating improper syntax.
- In general, we encourage learners to use the interactive coding console for experimenting with code. However, there may be times when a course author wants to encourage open experimentation without a specific solution in mind. In these cases, a noeval code block can be used. Learners can see and experiment with code without it being evaluated — the goal is vaguely guided experimentation.

Use a No Modification Block (regular `{r}` block containing the full correct solution) when:
- The course author is introducing a new concept and wants to ensure that the learner runs the correct code before moving on to the next lesson.
- The lesson is in an early course, and the course author wants to award learners KP for running the correct code, but don't expect them to have the skills yet to write the code from scratch.
    
Outside of code blocks that are known to error, and a few other edge cases like those described above, no modification code blocks should be course author's first choice in most cases.

Use Neither (Use a regular exercise block with CSTs) when:
- If the code block does not introduce a new concept, or only adds a new twist on a concept that has already been demonstrated. In this case, then figure out a way to add at least one blank to the code scaffolding and write CSTs.

> [!TIP]  
> Use the No Modification hidden block template to write CSTs that check for unchanged code.
> 📍 Insert it via the Addins menu: `Addins` → `Insert Hidden Code Block` → `No Modification`.

[Top](#top)

# Verbatim code blocks

-   Verbatim code blocks are used to display example code to learners for instructional purposes only.
-   Learners can view the code in verbatim code blocks, but they cannot execute or submit the code.
-   Therefore, verbatim code blocks never generate results.
-   To create a verbatim code block, wrap a exercise code block with four backticks and the name of the programming language *without* curly braces.
-   Example verbatim code block: <code>```r</code>

## Example verbatim code block syntax

````r
```r
# This code block can be viewed, but not run.
mean(c(1, 2, 3))
```
````

## Choosing between verbatim code blocks and non-evaluated code blocks

- Visible to learners, but cannot be modified or run.

Similarties to noeval and no-modification code blocks:
- The code is visible to learners.

Differences between verbatim code blocks and noeval and no-modification code blocks:
- Verbatim code blocks cannot be modified or submitted to the R parser. They are just text with special formatting.
- There is no process for verifying that verbatim code blocks were read or understood.

Use a verbatim code block
- In very few cases. It is almost always better to use another option because there is no way to verify that a verbatim code block was seen.
- One use case is to remind learners of code that was used earlier in the lesson or in a previous lesson. For example, "above, we saw that this code prints our data frame: [insert verbatim code block]." In this case, there may not be much benefit to having the learner run the code again. We just want to remind them what happened above without making the scroll up.

# Interactive Coding Console

-   The interactive coding console isn't a code block type, per se, and can't be inserted into coding exercises. However, it is available to learners by default in all coding exercises when they click the `</>` button on course toolbar. 
-   Learners can use the interactive coding console for free experimentation, and they can write and run any code they want. 
-   Students cannot write to disk using the interactive coding console.
-   The interactive coding console resets when closed. Nothing persists between uses.
-   The interactive coding console does not affect whether students can move on to future lessons.

<!-- 🔴 After refining this with ChatGPT, add a bullet about it to the top of the page where we outline the code block types. -->

[Top](#top)
