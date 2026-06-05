---
title: "Module 3 — Data wrangling"
format: html
editor: source
execute:
  warning: false
  message: false
---

> *Your mode for this exercise.* Group A: **agentic** — describe each step to Pi and let it write the code. Group B: **manual** — write each step yourself. A chat LLM may answer conceptual questions but should not edit this notebook or run commands. Exercise 2 flips the modes.


::: {.cell}

```{.r .cell-code}
library(tidyverse)
library(here)

table_02 <- read_csv(here("data/instructional_dataset/02_visit_clinical_measurements_UKZN_workshop_2023.csv"))
```
:::


## Part 1 — Predict (no code)

Take a look at `table_02` (run the cell above first). Answer in plain words below — no code yet.


::: {.cell}

```{.r .cell-code}
table_02 |> head()
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 6 × 6
  pid    time_point arm     nugent_score crp_blood    ph
  <chr>  <chr>      <chr>          <dbl>     <dbl> <dbl>
1 pid_01 baseline   placebo            8      0.44   5.7
2 pid_01 week_1     placebo            7      1.66   5.2
3 pid_01 week_7     placebo            7      1.44   5.4
4 pid_02 baseline   placebo            7      1.55   5.2
5 pid_02 week_1     placebo            7      0.75   4.8
6 pid_02 week_7     placebo            4      1.17   4.2
```


:::

```{.r .cell-code}
table_02 |>
 head() |>
 nrow()
```

::: {.cell-output .cell-output-stdout}

```
[1] 6
```


:::

```{.r .cell-code}
 table_02 |> 
 filter(time_point == "baseline")
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 44 × 6
   pid    time_point arm       nugent_score crp_blood    ph
   <chr>  <chr>      <chr>            <dbl>     <dbl> <dbl>
 1 pid_01 baseline   placebo              8      0.44   5.7
 2 pid_02 baseline   placebo              7      1.55   5.2
 3 pid_03 baseline   placebo              6      1.78   4.8
 4 pid_04 baseline   placebo              5      1.76   4.8
 5 pid_05 baseline   treatment            8      0.95   4.9
 6 pid_06 baseline   placebo             10      4.03   5.3
 7 pid_07 baseline   placebo              7      0.1    5.2
 8 pid_08 baseline   placebo              9      3.18   5.4
 9 pid_09 baseline   treatment            5      2.13   4.9
10 pid_10 baseline   treatment            8      0.98   4.9
# ℹ 34 more rows
```


:::

```{.r .cell-code}
  table_02 |> 
 filter(time_point == "baseline") |>
 nrow()
```

::: {.cell-output .cell-output-stdout}

```
[1] 44
```


:::

```{.r .cell-code}
 table_02 |> count(arm)
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 2 × 2
  arm           n
  <chr>     <int>
1 placebo      69
2 treatment    63
```


:::
:::


**1. How many rows? What does one row represent?**

*6 rows: represents each participnt at different timepoints*

**2. After `table_02 |> filter(time_point == "baseline")`, how many rows? What does each row represent now?**

*44 rows:each row represents participants at baseline*

**3. After `table_02 |> count(arm)`, how many rows? What does each row represent now?**

* 2 rows: represents the number of each treatment arms *

## Part 2 — Build the pipeline

Each step adds one verb on top of the previous pipeline. Run after each step.


::: {.cell}

```{.r .cell-code}
# step 1: pipe table_02 into head()

table_02 |> head()
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 6 × 6
  pid    time_point arm     nugent_score crp_blood    ph
  <chr>  <chr>      <chr>          <dbl>     <dbl> <dbl>
1 pid_01 baseline   placebo            8      0.44   5.7
2 pid_01 week_1     placebo            7      1.66   5.2
3 pid_01 week_7     placebo            7      1.44   5.4
4 pid_02 baseline   placebo            7      1.55   5.2
5 pid_02 week_1     placebo            7      0.75   4.8
6 pid_02 week_7     placebo            4      1.17   4.2
```


:::
:::



::: {.cell}

```{.r .cell-code}
# step 2: filter to the baseline time point
table_02 |> 
 filter(time_point == "baseline")
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 44 × 6
   pid    time_point arm       nugent_score crp_blood    ph
   <chr>  <chr>      <chr>            <dbl>     <dbl> <dbl>
 1 pid_01 baseline   placebo              8      0.44   5.7
 2 pid_02 baseline   placebo              7      1.55   5.2
 3 pid_03 baseline   placebo              6      1.78   4.8
 4 pid_04 baseline   placebo              5      1.76   4.8
 5 pid_05 baseline   treatment            8      0.95   4.9
 6 pid_06 baseline   placebo             10      4.03   5.3
 7 pid_07 baseline   placebo              7      0.1    5.2
 8 pid_08 baseline   placebo              9      3.18   5.4
 9 pid_09 baseline   treatment            5      2.13   4.9
10 pid_10 baseline   treatment            8      0.98   4.9
# ℹ 34 more rows
```


:::
:::



::: {.cell}

```{.r .cell-code}
# step 3: add select() for pid, arm, ph, nugent_score, crp_blood
table_02 |> 
 filter(time_point == "baseline") |>
 select(pid, arm, ph, nugent_score,crp_blood)
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 44 × 5
   pid    arm          ph nugent_score crp_blood
   <chr>  <chr>     <dbl>        <dbl>     <dbl>
 1 pid_01 placebo     5.7            8      0.44
 2 pid_02 placebo     5.2            7      1.55
 3 pid_03 placebo     4.8            6      1.78
 4 pid_04 placebo     4.8            5      1.76
 5 pid_05 treatment   4.9            8      0.95
 6 pid_06 placebo     5.3           10      4.03
 7 pid_07 placebo     5.2            7      0.1 
 8 pid_08 placebo     5.4            9      3.18
 9 pid_09 treatment   4.9            5      2.13
10 pid_10 treatment   4.9            8      0.98
# ℹ 34 more rows
```


:::
:::



::: {.cell}

```{.r .cell-code}
# step 4: add mutate() for high_ph = if_else(ph >= 4.5, "yes", "no")

table_02 |> 
 filter(time_point == "baseline") |>
 select(pid, arm, ph, nugent_score,crp_blood) |>
 mutate(high_ph = if_else(ph>=4.5, "yes", "no"))
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 44 × 6
   pid    arm          ph nugent_score crp_blood high_ph
   <chr>  <chr>     <dbl>        <dbl>     <dbl> <chr>  
 1 pid_01 placebo     5.7            8      0.44 yes    
 2 pid_02 placebo     5.2            7      1.55 yes    
 3 pid_03 placebo     4.8            6      1.78 yes    
 4 pid_04 placebo     4.8            5      1.76 yes    
 5 pid_05 treatment   4.9            8      0.95 yes    
 6 pid_06 placebo     5.3           10      4.03 yes    
 7 pid_07 placebo     5.2            7      0.1  yes    
 8 pid_08 placebo     5.4            9      3.18 yes    
 9 pid_09 treatment   4.9            5      2.13 yes    
10 pid_10 treatment   4.9            8      0.98 yes    
# ℹ 34 more rows
```


:::
:::



::: {.cell}

```{.r .cell-code}
# step 5: add arrange(desc(ph))
table_02 |> 
 filter(time_point == "baseline") |>
 select(pid, arm, ph, nugent_score,crp_blood) |>
 mutate(high_ph = if_else(ph>=4.5, "yes", "no")) |>
 arrange(desc(ph))
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 44 × 6
   pid    arm          ph nugent_score crp_blood high_ph
   <chr>  <chr>     <dbl>        <dbl>     <dbl> <chr>  
 1 pid_29 placebo     5.8            7      2.39 yes    
 2 pid_01 placebo     5.7            8      0.44 yes    
 3 pid_16 treatment   5.7            6      1.91 yes    
 4 pid_26 treatment   5.6            7      0.94 yes    
 5 pid_27 placebo     5.5            7      1.17 yes    
 6 pid_08 placebo     5.4            9      3.18 yes    
 7 pid_23 placebo     5.4            8      0.99 yes    
 8 pid_34 placebo     5.4            8      3.16 yes    
 9 pid_06 placebo     5.3           10      4.03 yes    
10 pid_14 placebo     5.3            7      0.34 yes    
# ℹ 34 more rows
```


:::
:::



::: {.cell}

```{.r .cell-code}
# step 6: assign the final pipeline to early_visit, then print it
early_visit <- table_02 |> 
 filter(time_point == "baseline") |>
 select(pid, arm, ph, nugent_score,crp_blood) |>
 mutate(high_ph = if_else(ph>=4.5, "yes", "no")) |>
 arrange(desc(ph))
  # replace NULL with the pipeline
early_visit
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 44 × 6
   pid    arm          ph nugent_score crp_blood high_ph
   <chr>  <chr>     <dbl>        <dbl>     <dbl> <chr>  
 1 pid_29 placebo     5.8            7      2.39 yes    
 2 pid_01 placebo     5.7            8      0.44 yes    
 3 pid_16 treatment   5.7            6      1.91 yes    
 4 pid_26 treatment   5.6            7      0.94 yes    
 5 pid_27 placebo     5.5            7      1.17 yes    
 6 pid_08 placebo     5.4            9      3.18 yes    
 7 pid_23 placebo     5.4            8      0.99 yes    
 8 pid_34 placebo     5.4            8      3.16 yes    
 9 pid_06 placebo     5.3           10      4.03 yes    
10 pid_14 placebo     5.3            7      0.34 yes    
# ℹ 34 more rows
```


:::
:::



::: {.cell}

```{.r .cell-code}
# step 7: separately, table_02 |> count(arm)
table_02 |> count(arm)
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 2 × 2
  arm           n
  <chr>     <int>
1 placebo      69
2 treatment    63
```


:::
:::


## Part 3 — Reach (optional)

Add a `nugent_category` column with `case_when()`:

- 0–3 → "normal"
- 4–6 → "intermediate"
- 7–10 → "BV"

Then run `count(arm, nugent_category)`.


::: {.cell}

```{.r .cell-code}
# reach: mutate(nugent_category = case_when(...)) then count(arm, nugent_category)

early_visit |> head() |>
mutate(nugent_category = case_when (nugent_score >= 0 & nugent_score <= 3 ~ "normal",
      nugent_score >= 4 & nugent_score <= 6 ~ "intermediate",
      nugent_score >= 7 & nugent_score <= 10 ~ "BV",)) |>

count(arm, nugent_category)
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 3 × 3
  arm       nugent_category     n
  <chr>     <chr>           <int>
1 placebo   BV                  4
2 treatment BV                  1
3 treatment intermediate        1
```


:::
:::


