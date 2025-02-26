This is a little bit of a "how to" guide for making Wikis on GitHub.

# Page contents

-   [Example wikis](#example-wikis)
-   [Cloning the wiki locally](#cloning-the-wiki-locally)
-   [Wiki headings](#wiki-headings)
-   [Creating new wiki pages](#creating-new-Wiki-pages)
-   [Table of contents](#table-of-contents)
-   [Sidebars](#sidebars)
-   [Footers](#footers)
-   [Links](#links)

# Quick start

Here is some code you can copy and paste to quickly create a wiki page. This assumes that you have opened a new text file in RStudio and will save it as a .md file with the name you want to appear in the sidebar.

``` markdown
A quick overview of what this page is about.

# Page contents

-   [Section 1](#section-1)

# Section 1

Some content

[Top](#top)
```

[Top](#top)

# Example wikis

-   [R4Epi wiki](https://github.com/brad-cannell/r4epi/wiki)

[Top](#top)

# Cloning the wiki locally

If we don't *need* to clone the wiki locally, then it we may not want to. Cloning it locally does give you some added functionality (e.g., more control over the sidebar, easier to add graphics, easier to track versions), but that additional functionality comes with some additional overhead to maintain (i.e., commit, push, pull).

Creating, updating, and maintaining a wiki that hasn't been cloned to the local repository is fairly self explanatory. So, the rest of this page assumes that we have cloned the wiki to a local repo on our computer.

To clone the wiki locally

1.  First, create the wiki on GitHub.

2.  Copy the `Clone this wiki locally` link in the bottom-right hand corner of the screen.

3.  Use that link to clone the wiki locally. I tend to use GitKraken.

    1.  Click `Clone a repo` .

    2.  Chose a location on the local machine for the repo.

    3.  Paste in the URL you copied from GitHub.

    4.  Open a new RStudio session.

    5.  Create a new R Project from an existing directory. It isn't necessary to make it an R Project, but I think that makes it easier to work with and it doesn't hurt anything.

[Top](#top)

# Wiki headings

This section assumes that the wiki has been cloned to the local computer and is being edited there.

On GitHub,

-   The first header displayed (e.g., "Home") comes from the .qmd/.md file name (e.g., `Home.qmd`).

-   The second header displayed (e.g., "Welcome to the Test Quarto Book wiki!") comes from title in the yaml header of the the .qmd file name. For example, `title: "Welcome to the Test Quarto Book wiki!"`. **Often, we won't want to add a title to the Quarto file. It isn't required and it creates a weird "second" page title.**

-   The remaining headers come from headers embedded in the .qmd document. For example, `# Wiki headers`.

[Top](#top)

# Creating new Wiki pages

1.  We typically want to create new pages as .md files. However, if you need rendered code to appear on your wiki page, which is actually pretty rare, then create the wiki page using a .qmd document. All that needs to be in the yaml header at the top of the .qmd file is `format: gfm`. You should also add this comment to line 5 of the .qmd document: `<!-- This .md file is generated from a .qmd of the same name. Please edit that file -->`.

    -   Remember that the .md file name is what will appear in the sidebar table of contents and as the title at the top of the page.

    -   The primary reason I don't recommend using .qmd files most of the time is that doing so makes it difficult (impossible?) to update a wiki page directly in GitHub and then pull the changes down to my local machine. However, making changes that way can be really useful and expedient sometimes.
    
    -   You can still use the visual editor in RStudio when working with .md files.

2.  Create a `Page contents` section at the top of the page. Link to sections on the page using this syntax: `* What is contained in this wiki?` .

3.  Create sections using markdown headings like normal. Start with level-one headings.

4.  If using a .qmd document, click `Render` to generate the .md files that will actually appear on the wiki.

5.  If the page is long, it can be helpful to add a quick link to the top of the page at the end of each section `[Top](#top)`.

6.  After creating a new page, don't for get to explicitly add it to the `_sidebar`.

[Top](#top)

# Table of contents

I think I should call these sections `Page contents` instead `Table of contents`. The sidebar is already the main table of contents. 

Here is what the markdown for the `Page contents` section of this page looked like at the time of this writing:

``` markdown
# Page contents

-   [Example wikis](#example-wikis)
-   [Cloning the wiki locally](#cloning-the-wiki-locally)
-   [Wiki headings](#wiki-headings)
-   [Creating new wiki pages](#creating-new-Wiki-pages)
-   [Table of contents](#table-of-contents)
-   [Sidebars](#sidebars)
-   [Footers](#footers)
```

[Top](#top)

# Sidebars

We can create a customized table of contents as a sidebar. Do not use a .qmd file to create the sidebar. Instead, use a specific file called `_Sidebar.md`. Here is an example of what the `_Sidebar.md` file from the [R4Epi wiki](https://github.com/brad-cannell/r4epi/wiki) looks like.

``` markdown
<img src="r4epi_icon.png" alt="R4Epi hex logo" width="100" height="115" style="margin: 0 1em 0 1em">

# R for Epidemiology Wiki

* [[Home]]

## Authoring Procedures

* [[Structure]]   
* [[Formatting]]  
* [[Emphasizing Text]]  
* [[Cache]]
* [[Ideas]]   
* [[Publishing]]

## Wiki maintenance

* [[Wiki SOP]]
```

You can also look at the `_sidebar.md` file for this wiki.

[Top](#top)

# Footers

We can create a customized footer. Do not use a .qmd file to create the footer. Instead, use a specific file called `_Footer.md`. Here is an example of what the `_Footer.md` file from the [R4Epi wiki](https://github.com/brad-cannell/r4epi/wiki) looks like.

``` markdown
<img align="left" src="r4epi_icon.png.png" alt="R4Epi hex logo" width="50" height="58" style="margin: 0 1em 0 1em"> [R for Epidemiology](https://www.r4epi.com) &bull; [Contributor Guide](https://www.contributor-covenant.org/version/2/0/code_of_conduct/) &bull; [Wiki Home](https://github.com/brad-cannell/r4epi/wiki) &bull; [Author Website](www.bradcannell.com)
```

You can also look at the `_Footer.md` file for this wiki.

[Top](#top)

# Links

Here are some notes creating links in the wiki.

## External links

You can use normal markdown syntax to create external links (e.g., to websites).

```{markdown}
Here is a link to [R for Epidemiology](https://www.r4epi.com)
```

Here is a link to [R for Epidemiology](https://www.r4epi.com)

## Section links

You can link to a section header within a page using the following syntax.

```{markdown}
[Displayed text](#section-header-name)
```

When using the above syntax, start with the pound symbol, use every word in the section header, each word must start with a lowercase letter, and each word must be separated with a dash. If there are punctuation symbols in the section header, just ignore them in the link.

**NOTE: THIS METHOD DOESN'T WORK. Just leaving it for posterity.** Alternatively, you can add a section id behind the section name and use it to create a link. For example, we could write the `My file structure` section header like this.

```{markdown}
# My file structure {#files}
```

And then link to it like this.


```{markdown}
[link to the file structure section](#files)
```

## Wiki page links

In the sidebar, you can create links to pages within the wiki using this syntax. 

```{markdown}
[[Home]]
```

It also works within a wiki page. For example:

[[Home]]

To add a link to another wiki page using descriptive text, use this syntax.

```{markdown}
[[Link to the home page|Home]]
```

[[Link to the home page|Home]]

[Top](#top)