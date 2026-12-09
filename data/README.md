# Private source data

The original full review CSV was not included with the submitted notebooks. It has not been reconstructed from partial examples.

To rerun the analysis, place the original `reviews.csv` here. It must contain `rating`, `iso_date`, and `snippet`. The analysis originally used 200 rows, of which 124 had written text. Keep only those analytical fields; reviewer profiles, account identifiers, links, photos, and other scraped metadata are unnecessary.

This directory's working data files are excluded from Git. Do not publish the source CSV or newly generated text exports without checking and removing personal information. The included aggregate results are in `tables/`.
