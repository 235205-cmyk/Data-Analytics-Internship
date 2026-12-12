# Week 2: Analyse with Formulas

**Intern:** Maiza Fatima

## Dataset
Cleaned Netflix Movies and TV Shows data from Week 1 (8,807 rows).
Source: https://www.kaggle.com/datasets/shivamb/netflix-shows

## Google Sheet
https://docs.google.com/spreadsheets/d/1IM0e_hVqTlmtTgdHuTJy6gqT31qI1HlxyX-sYmOjDLQ/edit?usp=sharing

Tabs: `Original`, `Cleaned`, `Analysis` (formulas), `Pivot_Year` and `Pivot_Type` (pivot tables).

## Formulas used (Analysis tab)
| # | Function | What it finds | Result |
|---|---|---|---|
| 1 | COUNTA | Total titles | 8,807 |
| 2 | COUNTIF | Movies | 6,131 |
| 3 | COUNTIF | TV Shows | 2,676 |
| 4 | Division | Movie percentage | 69.62% |
| 5 | AVERAGEIF + ROUND | Average movie length (min) | 99.6 |
| 6 | MAXIFS | Longest movie (min) | 312 |
| 7 | XLOOKUP | Title of the longest movie | Black Mirror: Bandersnatch |
| 8 | MINIFS | Shortest movie (min) | 3 |
| 9 | SUMIF | Total movie minutes | 610,433 |
| 10 | COUNTIF (wildcard) | Titles with United States | 3,690 |
| 11 | COUNTIF (wildcard) | Titles with India | 1,046 |
| 12 | IF + COUNTIF | Titles released in 2020 or later | 1,545 |
| 13 | VLOOKUP | Release year of show s1 | 2020 |

Two helper columns were added to the Cleaned tab: `year_added` and `release_group` (IF formula).

## Pivot tables
1. **Pivot_Year**: count of titles added per year (answers Question 1).
2. **Pivot_Type**: count and percentage of Movies vs TV Shows (answers Question 2).

## Answers
1. Titles added per year peaked in 2019 with 2,016 titles, followed by 2020 (1,879). 2021 has 1,498 titles but the data ends in September 2021.
2. There are 6,131 movies (69.62%) and 2,676 TV shows (30.38%).
3. The United States appears in 3,690 titles and India in 1,046 (a title can list more than one country).
4. The most common rating is TV-MA with 3,207 titles.
5. The average movie is 99.6 minutes long. The longest is 312 minutes and the shortest is 3 minutes.

## Files
- [Week2_Report_Maiza_Fatima.pdf](./Week2_Report_Maiza_Fatima.pdf) and `.docx`: the full report
- `screenshots/`: formulas and pivot tables
