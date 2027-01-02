# Who Chooses What I Watch?

**DSA210 · Fall 2026**

When I open YouTube to look up a song, I usually know what I want to hear. If I keep watching videos afterwards, how often do their titles still match something I searched for?

I compared my YouTube searches with the titles of videos I watched soon afterwards. **2,257 of 15,336 eligible views (14.72%)** matched a search from the previous five minutes. I call those views *search-linked*. An unmatched video could have come from a recommendation, a subscription, a shared link or somewhere else. My history doesn’t show what I clicked.

## What the data shows

**Search-linked views peaked at 31.3% in 2022.** The previous year the share was 11.7%. By 2025 it had fallen to 7.1%. The jump in 2022 complicates the idea of a steady decline. Of that year's 526 linked views, 299 (56.8%) were labeled Music. The changing mix of topics deserves a closer look before attributing the trend to a change in browsing habits.

![Annual share of search-linked views and the two types of unmatched activity](figures/06_search.png)

**Music and gaming show very different patterns.** Of the views eligible for matching with an assigned topic, 37.0% of music views and 5.1% of gaming views matched a recent query. When only title-based topic labels are included, the rates are 37.8% and 8.2%. The matching rule and topic labels both use title words. These are descriptive comparisons, not estimates of recommendation exposure.

![Search-linked share by topic and label source](figures/07_search_topics.png)

**Missing titles limit year-to-year comparisons.** In 2021, 1,506 of 4,775 recorded views (31.5%) lacked titles, the highest rate in this export. Changes in which titles are available may affect both topic shares and the measured search-linked rate. The direction of the bias is unknown.

![Share of unavailable titles by year](figures/09_missing_titles.png)

<details>
<summary>Explore the other six charts</summary>

### Viewing activity

The most active month was June 2021, with 855 recorded views. Across all days, the busiest hour was 20:00–20:59 in Istanbul. Counts include replays and do not measure viewing duration.

![Annual counts](figures/01_annual.png)

![Monthly counts](figures/02_monthly.png)

![Weekday and hour](figures/03_weekly.png)

### Topic mix and diversity

The fraction of views with a topic label varied from 46% to 73% across years. Topic shares use all annual views, while entropy uses only categorized views. Equal-sized samples also show the lowest diversity in 2020. Differences in missing labels remain a limitation.

![Topic assignment sources](figures/04_topics.png)

![Topic shares by year](figures/05_evolution.png)

![Shannon entropy of classified views](figures/08_diversity.png)

</details>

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

## How I matched searches and views

Removing marked ads and 31 other entries without a valid video link left 19,261 views. The search and watch histories overlap for 18,122 of them. I excluded three views too close to the start, 2,782 missing titles and one title with no usable words. That gave me the same 15,336 views for all three time windows.

For each video, I compared its title with every search in the preceding window. Half the score comes from shared words and half from character similarity (TF-IDF cosine similarity). I kept the highest score and used the most recent search to break ties.

| Lookback | Views linked at a score of 0.50 or higher | Share |
| --- | ---: | ---: |
| 2 minutes | 2,102 | 13.71% |
| **5 minutes** | **2,257** | **14.72%** |
| 10 minutes | 2,379 | 15.51% |

At five minutes, 11,153 views had no preceding query in the window and 1,926 had queries below the cutoff. The linked share ranges from 12.42% to 16.93% when varying the cutoff from 0.60 to 0.40. Accepting an exact normalized channel name of at least three non-space characters adds 172 links at the main cutoff (15.84% total). I keep the title rule as the primary measure.

A second implementation checked the candidate lists for every window. These checks verify timing, not whether a query led to a click. Short generic queries can match by chance, while translations and paraphrases may be missed.

### Seven-day time shift

[Notebook 02](notebooks/02_search_watch_matching.ipynb) shifts searches forward seven days without wrapping, keeping weekday and time of day. Both runs use the same 15,306 eligible views after trimming the boundary, the same vocabulary, the same five-minute window and the same cutoff.

| Timing | Linked views | Share |
| --- | ---: | ---: |
| Recorded | 2,256 | 14.74% |
| Searches moved forward seven days | 1 | 0.01% |

The difference is 14.73 percentage points. The matching rule depends strongly on timing in this comparison. A single shift is a negative control, not a p-value or an estimate of the overall false-positive rate.

### Which matches did the rule miss?

I checked three groups of 20 videos in [notebook 02](notebooks/02_search_watch_matching.ipynb). The groups were equal in size by design, so their combined results cannot tell us the overall accuracy.

| Group | What the review found |
| --- | --- |
| Title matches | 20 of 20 appeared related |
| Additional exact channel matches | 20 of 20 appeared related |
| Below the cutoff after both checks | 8 direct links, 3 broader links, 5 uncertain and 4 unrelated |

Counting broader topics gives **11 out of 20** possible missed links. For example, a search might name a particular game while the video covers another game in the same series.

### Classifying content

I used Turkish and English topic cues from titles and channel names. Each distinct video gets one label, while each replay remains a separate viewing event. When the title is inconclusive, a channel can supply a label if there is no conflicting evidence. I keep missing titles, ambiguous cases and other recognizable topics separate.

Of 19,261 views, 3,032 lacked a title. The rules assigned topics to **11,298 of 16,229 titled views (69.62%)**. Gaming accounted for 5,186 assigned views, followed by Music (2,297) and Sports (1,394). These counts measure recorded views, not time spent watching.

| Evidence | Views |
| --- | ---: |
| Title | 7,649 |
| Channel fallback | 3,649 |
| Titled but unclassified | 4,931 |
| Missing title | 3,032 |

### How I checked the labels

I set aside 200 distinct videos before building the channel profiles. Of the 183 examples with a clear reference category, the rules agreed on 139, left 40 unclassified and assigned a different topic to 4. Counting unclassified cases as misses gives 76.0% agreement and a macro F1 of 0.727 across the represented topics. The sample included only one Technology example and no News examples.

**Review method.** ChatGPT assessed the 60 search examples using the full titles, channel names and recent queries. For the separate [200-video category check](notebooks/03_content_categorization.ipynb), it assigned reference labels from the first 45 characters of each title and 14 of each channel name before seeing the rule predictions. Both methods rely on the same text, so they can make the same mistakes.

The rules left 19 of 30 Entertainment examples unclassified. Coverage also varied between search-linked views (62.07%) and views with no recent query (73.55%). Of the 15,336 views eligible for matching, **10,778** have topic labels. For H2 and H4, I'll compare results with and without channel fallback and report missing coverage by group.

### Comparing patterns

Consecutive videos often belong to the same session. I'll calculate daily or weekly proportions with the number of eligible views shown alongside them. I'll use a rank correlation for the time trend and compare category and time-of-day shares within the same weeks where possible. I'll report effect sizes, use blocks of consecutive weeks to estimate uncertainty and apply a Holm correction across the main statistical tests.

For H4, I'll measure category diversity with Shannon entropy. To check whether unequal group sizes explain the difference, I'll compare equal-sized samples from the same periods.

### Predicting the next category

I'll compare logistic regression, a decision tree and a random forest with two simple predictions: the most frequent training category and the category of the last video. Features will use only information available before the next view, such as recent categories and gaps between earlier views.

I'll train on earlier events, tune on a later period and reserve the most recent period for testing. I'll report macro F1, accuracy and a confusion matrix, including cases where the simple baselines perform better.

## Analysis notebooks

| Step | What it covers |
| --- | --- |
| [01 · Prepare the data](notebooks/01_data_preprocessing.ipynb) | Remove ads, check dates and flag missing titles |
| [02 · Match searches](notebooks/02_search_watch_matching.ipynb) | Compare time windows, shift searches by a week and review 60 examples |
| [03 · Classify videos](notebooks/03_content_categorization.ipynb) | Assign topics and check 200 reference labels |
| [04 · Explore patterns](notebooks/04_exploratory_data_analysis.ipynb) | Reproduce the nine charts and check missing titles by year |

The next steps are to test the hypotheses, check how sensitive the results are to missing data and evaluate predictions on later views.

## Running the analysis locally

Use Python 3.10+ and run `python -m pip install -r requirements.txt`. The notebooks expect a Turkish Google Takeout export. My raw files are private.

1. Put the watch and search JSON files in `data/raw/`. Run 01 with `SAVE_LOCAL = True`.
2. Run 02 with `SAVE_PRIVATE = True` to create `private/events.json`.
3. Run 03 with `SAVE_PRIVATE = True` to create `private/topics.json`.
4. Run 04 to regenerate the charts in `figures/`.

Use the same ordered watch table throughout. A video can appear more than once, so the notebooks join on `watch_row`. Steps 02 and 03 refuse to overwrite existing private files. The saved reference judgments and some checks are specific to this export.

## Privacy and scope

Raw exports, individual searches and viewing records will stay out of this public repository. I'll share code and aggregate findings. The results describe one account and cannot establish the causal effect of YouTube's recommendation system.
