# AI exposure and earnings by college major

Rithik Myla · #TidyTuesday · October 20, 2026 dataset

Across 285 majors, AI exposure and earnings one year after graduation have almost no rank association. Within business the rank correlation is +0.46. Within education it is −0.70. Both signs persist when any single major is dropped. Exposure measures overlap with AI capabilities. These comparisons can't establish whether AI changes pay or causes job loss.

![Rank correlations by field and their ranges after leaving out one major.](AI_and_earnings.png)

[Rendered report with R code](Rithik_Myla_TidyTuesday_Revised.pdf) · [Quarto source](Rithik_Myla_TidyTuesday_Revised.qmd)

## Reproduce the graphic

1. Unzip the folder. Open the QMD in RStudio with R 4.1 or later and Quarto 1.5 or later.
2. If needed, run `install.packages(c("readr", "dplyr", "ggplot2", "knitr", "rmarkdown"))` in the R console.
3. Click **Render**. The first two chunks run the analysis and save the PNG. The last two chunks display the same code by reference in the Typst PDF.

The bundled CSV is a snapshot of [Tony Galvan's TidyTuesday data](https://github.com/rfordatascience/tidytuesday/blob/main/data/2026/2026-10-20/readme.md), combining College Scorecard, AIOE and NCES/BLS data. The code also works online without the snapshot.
