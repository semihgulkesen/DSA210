# DSA210

## Who Chooses What I Watch?

**Search and discovery in my YouTube history · Fall 2026**

Sometimes I open YouTube to look up a specific video. A few videos later, I might be watching something completely unrelated. How often can I trace what I watch back to something I searched for, and has that changed over time?

My Google Takeout export gives me two timelines, one for searches and one for viewing activity. I can look for connections between them. The export doesn't tell me which recommendation, subscription, shared link or other route led to each view. I'll use **search-linked** and **unmatched** to describe what I can measure. An unmatched view is not proof that a recommendation led me to the video.

## What’s in the export?

I requested my personal YouTube history on December 24, 2026. These are counts from the initial inspection, before checking for missing titles, duplicate events or music activity.

| File | Raw records | Marked as Google Ads | Remaining records | Dates after excluding marked ads (Istanbul) |
| --- | ---: | ---: | ---: | --- |
| Watch history | 24,486 | 5,194 | 19,292 | Jul 29, 2018 – Dec 23, 2026 |
| Search history | 10,018 | 4,508 | 5,510 | Feb 7, 2019 – Dec 24, 2026 |

The remaining search records contain YouTube search results links. Repeated searches count separately. A watch record tells me that a viewing event was logged, not how long I watched.

The two histories overlap from February 7, 2019 to December 23, 2026. The longest gap between recorded searches is 29.3 days. The export alone cannot distinguish inactivity from missing records.

## Research questions

1. What share of viewing events can I link to a recent search?
2. How has that share changed over time?
3. How does it vary by content category and time of day?
4. How diverse are the categories in search-linked and unmatched views?
5. Can recent viewing patterns help predict the next video's category?

## Hypotheses

| | Prediction |
| --- | --- |
| H1 | The weekly share of search-linked views decreases over time. |
| H2 | Educational videos have a higher search-linked share than entertainment videos. |
| H3 | Unmatched views account for a larger share of late-night viewing (00:00–05:59) than daytime viewing (06:00–17:59), Istanbul time. |
| H4 | Category diversity is lower among unmatched views than among search-linked views. |
| H5 | A model using recent viewing history beats the previous-category baseline on macro F1 for later, unseen events. |

## How I'll test the idea

### Matching searches to views

After removing marked ads and 31 other entries without a valid watch link, I had 19,261 views. Of these, 18,122 fell within the shared period. I excluded three without a full ten-minute lookback, 2,782 missing titles and one title with no usable text. This leaves **15,336 eligible views** for all three comparisons.

For each view I scored every strictly earlier query in the window. The score averages character TF-IDF cosine similarity and the fraction of distinct query words in the title. I kept the strongest match, preferring the more recent search in a tie.

| Lookback | Views linked at a score of 0.50 or higher | Share |
| --- | ---: | ---: |
| 2 minutes | 2,102 | 13.71% |
| **5 minutes** | **2,257** | **14.72%** |
| 10 minutes | 2,379 | 15.51% |

At five minutes, 11,153 views had no preceding query in the window and 1,926 had queries below the cutoff. The linked share ranges from 12.42% to 16.93% when varying the cutoff from 0.60 to 0.40. Accepting an exact normalized channel name of at least three non-space characters adds 172 links at the main cutoff (15.84% total). I keep the title rule as the primary measure.

A second implementation checked the candidate lists for every window. These checks verify timing, not whether a query led to a click. Short generic queries can match by chance, while translations and paraphrases may be missed.

### Classifying content

I used Turkish and English topic cues from titles and channel names. Each distinct video gets one label, while each replay remains a separate viewing event. When the title is inconclusive, a channel can supply a label if there is no conflicting evidence. I keep missing titles, ambiguous cases and other recognizable topics separate.

Of 19,261 views, 3,032 lacked a title. The rules assigned topics to **11,298 of 16,229 titled views (69.62%)**. Gaming accounted for 5,186 assigned views, followed by Music (2,297) and Sports (1,394). These counts measure recorded views, not time spent watching.

| Evidence | Views |
| --- | ---: |
| Title | 7,649 |
| Channel fallback | 3,649 |
| Titled but unclassified | 4,931 |
| Missing title | 3,032 |

**Where the rules struggle.** For 200 reserved videos, I compared the rules with automatically generated reference labels based on shortened titles and channel names. Of 183 interpretable examples, 139 agreed with the rules, 40 received no label and 4 differed. This gives 76.0% agreement counting abstentions as misses, with macro F1 of 0.727 across represented reference classes. Both methods use the same text, which can inflate agreement. The sample had just one Technology example and no News examples.

The rules left 19 of 30 Entertainment examples unclassified. Coverage also varied between search-linked views (62.07%) and views with no recent query (73.55%). Of the 15,336 views eligible for matching, **10,778** have topic labels. For H2 and H4, I'll compare results with and without channel fallback and report missing coverage by group.

### Comparing patterns

Consecutive videos often belong to the same session. I'll calculate daily or weekly proportions with the number of eligible views shown alongside them. I'll use a rank correlation for the time trend and compare category and time-of-day shares within the same weeks where possible. I'll report effect sizes, use blocks of consecutive weeks to estimate uncertainty and apply a Holm correction across the main statistical tests.

For H4, I'll measure category diversity with Shannon entropy. To check whether unequal group sizes explain the difference, I'll compare equal-sized samples from the same periods.

### Predicting the next category

I'll compare logistic regression, a decision tree and a random forest with two simple predictions: the most frequent training category and the category of the last video. Features will use only information available before the next view, such as recent categories and gaps between earlier views.

I'll train on earlier events, tune on a later period and reserve the most recent period for testing. I'll report macro F1, accuracy and a confusion matrix, including cases where the simple baselines perform better.

## Progress and presentation

- [x] Export personal data and inspect record counts and dates
- [x] Define research questions and hypotheses
- [x] [Clean records and check coverage](notebooks/01_data_preprocessing.ipynb)
- [x] [Match searches to views and check time windows](notebooks/02_search_watch_matching.ipynb)
- [x] [Assign content categories and check coverage](notebooks/03_content_categorization.ipynb)
- [ ] Review ambiguous matches and category errors before hypothesis testing
- [ ] Compare viewing patterns and test hypotheses
- [ ] Evaluate next-category predictions
- [ ] Publish the main charts, findings and limitations here

I plan to use Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib and Seaborn in Jupyter notebooks. The first plots will show monthly coverage, the share of search-linked views under each time window and category differences.

## Running the notebooks locally

Install the packages in `requirements.txt` with Python 3.10+ and run notebook 01 with `SAVE_LOCAL = True` using the Turkish Takeout files. Run notebook 02 from the same project to read the private CSVs. Set `SAVE_PRIVATE = True` in 02 to create `private/events.json` for notebook 03. Run 03 with the same watch table. Its optional `SAVE_PRIVATE` setting writes `private/topics.json`. Both exports refuse to overwrite existing files. For later joins, use `watch_row` with the same ordered watch table, since a video may appear more than once. Restore the default flags before sharing notebooks.

## Privacy and scope

Raw exports, individual searches and viewing records will stay out of this public repository. I'll share code and aggregate findings. The results describe one account and cannot establish the causal effect of YouTube's recommendation system.
