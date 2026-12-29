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

The earliest months of watch history have no corresponding search history. I'll check for further gaps and restrict matching to periods with coverage in both files. The earliest possible comparison starts on February 7, 2019.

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

I'll convert timestamps to Europe/Istanbul time, remove marked ads, separate identifiable YouTube Music activity and check for duplicate records while preserving repeat views. I'll report how many records each step excludes.

For each eligible view, I'll look for a relevant query in the preceding five minutes. I'll compare the query with the title and available channel name. A search for a team followed by a video titled with that team's name would be a plausible match. A completely unrelated video a minute later would be a poor one.

I'll review a sample of matches and non-matches by hand, then repeat the analysis with two- and ten-minute windows. I'll report missing information separately so that an unavailable title doesn't automatically count as evidence against a match.

### Classifying content

I'll use titles and channel names from my own export to classify videos into categories such as gaming, sports, music, education and entertainment. I'll manually label 200–300 videos and keep a separate evaluation sample to report accuracy, macro F1 and common classification errors. Ambiguous cases will be flagged.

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
- [ ] Validate query matching and category labels
- [ ] Compare viewing patterns and test hypotheses
- [ ] Evaluate next-category predictions
- [ ] Publish the main charts, findings and limitations here

I plan to use Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib and Seaborn in Jupyter notebooks. The first plots will show monthly coverage, the share of search-linked views under each time window and category differences.

## Privacy and scope

Raw exports, individual searches and viewing records will stay out of this public repository. I'll share code and aggregate findings. The results describe one account and cannot establish the causal effect of YouTube's recommendation system.
