Welcome to the ProtPipe2 wiki!
---
title: "Protpipe Wiki Example"
output: github_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(knitr)
library(dplyr)
```

### Example Analysis Output

Here is an example table showing protein quantification results. To include this in your wiki:
1.  **Knit** this R Markdown file. This will produce a `.md` file.
2.  **Open** the generated `.md` file.
3.  **Copy** the Markdown table text from the `.md` file and **paste** it into your GitHub wiki editor.

```{r protein-results-table, echo=FALSE, results='asis'}
# 1. Create a sample data frame that looks like your analysis output
# This could be protein abundance, differential expression results, etc.
protein_results <- data.frame(
  Protein_ID = c("P02768", "P62258", "P01903", "Q9Y260"),
  Gene_Name = c("ALB", "ACTB", "HLA-A", "PCNA"),
  log2_Fold_Change = c(1.58, -0.21, 2.05, 0.95),
  p_value = c(0.0012, 0.6530, 0.0004, 0.0450),
  Significant = c("Yes", "No", "Yes", "Yes")
)

# 2. Use knitr::kable() to generate the Markdown table
# The caption provides a title for the table.
# The `digits` argument helps in rounding the numeric columns.
kable(
  protein_results,
  format = "pipe", # "pipe" is the default for github_document but it's good to be explicit
  caption = "Table 1: Differential protein abundance results.",
  digits = 4
)
```

#### What this code does:
1.  **YAML Header**: `output: github_document` is crucial. It tells R Markdown to generate a clean Markdown (`.md`) file suitable for GitHub.
2.  **Sample Data**: We create a `data.frame` called `protein_results` to simulate your data.
3.  **`knitr::kable()`**: This function takes your data frame and converts it into a Markdown table.
    * `caption`: Adds a title to your table.
    * `digits`: A handy way to format the number of decimal places for numeric columns.
    * `echo=FALSE`: This chunk option prevents the R code itself from appearing in the final document, showing only the table.
    * `results='asis'`: This tells knitr to pass the raw text output (the Markdown table) directly into the document.

### How to Get it on Your Wiki

1.  Save the code above as a file, for example, `wiki_tables.Rmd`.
2.  In RStudio, click the **Knit** button. This will run the code and create a `wiki_tables.md` file.
3.  Open `wiki_tables.md`. You will see the plain text Markdown table:

    ```markdown
    Table 1: Differential protein abundance results.

    |Protein_ID |Gene_Name | log2_Fold_Change| p_value|Significant |
    |:----------|:---------|----------------:|-------:|:-----------|
    |P02768     |ALB       |           1.5800|  0.0012|Yes         |
    |P62258     |ACTB      |          -0.2100|  0.6530|No          |
    |P01903     |HLA-A     |           2.0500|  0.0004|Yes         |
    |Q9Y260     |PCNA      |           0.9500|  0.0450|Yes         |
    ```
4.  Copy this entire block of text and paste it directly into the GitHub wiki editor. GitHub will render it as a nicely formatted table.

---

### More Advanced / Interactive Tables (With a Caveat)

While you can create more advanced tables in R Markdown using packages like `DT` (for interactive tables with sorting/searching) or `kableExtra` (for styling), these **will not render on a GitHub wiki**. They generate complex HTML and JavaScript, which GitHub sanitizes for security reasons.

These are fantastic options if you are generating a standalone HTML report or a website, but for a GitHub wiki, you should stick with the simple Markdown output from **`knitr::kable()`**.
