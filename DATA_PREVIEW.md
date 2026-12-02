# Netflix Titles Dataset

A quick, readable overview of the dataset used in this project. The full CSV is available for download, and a smaller sample is provided for convenient inspection on GitHub.

## Dataset at a glance

| Measure | Value |
|---|---:|
| Records | 7,787 |
| Movies | 5,377 |
| TV shows | 2,410 |
| Columns | 12 |
| Sample size | 100 records |

## Sample records

The table below shows the first 10 records. The downloadable sample contains the first 100 records.

| ID | Type | Title | Country | Release year | Rating | Duration |
|---|---|---|---|---:|---|---|
| s1 | TV Show | 3% | Brazil | 2020 | TV-MA | 4 Seasons |
| s2 | Movie | 7:19 | Mexico | 2016 | TV-MA | 93 min |
| s3 | Movie | 23:59 | Singapore | 2011 | R | 78 min |
| s4 | Movie | 9 | United States | 2009 | PG-13 | 80 min |
| s5 | Movie | 21 | United States | 2008 | PG-13 | 123 min |
| s6 | TV Show | 46 | Turkey | 2016 | TV-MA | 1 Season |
| s7 | Movie | 122 | Egypt | 2019 | TV-MA | 95 min |
| s8 | Movie | 187 | United States | 1997 | R | 119 min |
| s9 | Movie | 706 | India | 2019 | TV-14 | 118 min |
| s10 | Movie | 1920 | India | 2008 | TV-MA | 143 min |

## Files

- [Full dataset](netflix_titles.csv) - all 7,787 records.
- [100-row sample](netflix_titles_preview.csv) - small enough to preview directly on GitHub.
- [Project dataset copy](data/Netflix_titles.csv) - the copy loaded by the analysis notebook.

GitHub may not render the full CSV in the browser because of its file size. Use the Raw or Download option to access it.

## Columns

| Column | Description |
|---|---|
| `show_id` | Unique identifier for each title |
| `type` | Content type: Movie or TV Show |
| `title` | Title name |
| `director` | Director or directors |
| `cast` | Listed cast members |
| `country` | Production country or countries |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Original release year |
| `rating` | Content maturity rating |
| `duration` | Movie runtime or TV show season count |
| `listed_in` | Genres and catalogue categories |
| `description` | Short title description |

## Data notes

- Blank values are retained where the source does not provide information.
- The exact original download source could not be confirmed.
