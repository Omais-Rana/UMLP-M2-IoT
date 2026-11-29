# Anonymization of the Mental Health and Social Media Dataset

**Author:** Muhammad Omais Rana

## 1. Summary; a TLDR provided at the end

The released file has **5,000 rows and no direct identifiers**. It is **11-anonymous** (target k = 10): anyone who knows a person's age band, gender, platform and year of participation finds at least 11 matching rows, so the chance of picking the right row is at most 9.1% (2.9% on average). No row had to be deleted. Behaviour and health values were kept as close to the original as possible, so the dataset stays useful for general analysis.

The weak point is **attribute disclosure**: the sensitive columns (mental_state, anxiety, stress, mood) are strongly determined by age and platform in this dataset. Section 5 explains why I accepted this and what I measured before deciding.

## 2. What the data contains

5,000 rows, 15 columns, no missing values, no duplicates, dated from January 2024 to November 2025.

| Column(s)                                                                    | Role                                               | Treatment                                                                 |
| ---------------------------------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------- |
| `person_name`                                                                | Direct identifier                                  | Removed completely.                                                       |
| `age`                                                                        | Quasi-identifier                                   | 5 bands: 13-17, 18-24, 25-34, 35-44, 45-69                                |
| `gender`                                                                     | Quasi-identifier                                   | Kept (Female, Male, Other)                                                |
| `platform`                                                                   | Quasi-identifier                                   | Kept (7 values)                                                           |
| `date`                                                                       | Quasi-identifier                                   | Generalized to year                                                       |
| `mental_state`, `anxiety_level`, `stress_level`, `mood_level`                | Sensitive (health data, GDPR Article 9)            | Kept unchanged                                                            |
| screen time, social media time, sleep, physical activity, interaction counts | Behaviour (not assumed to be known by an attacker) | Rounded: times to 30 min, activity to 10 min, sleep to 0.5 h; counts kept |

Findings that shaped the design:

- **Names are not a reliable person ID.** 891 distinct names appear over 5,000 rows, and one name carries up to 12 different ages and several genders. I therefore removed the name entirely and kept no pseudonym, so rows cannot be linked to each other (this removes the linkability risk).
- **Raw data is almost fully unique.** 4,910 of 5,000 rows are unique on exact (age, gender, platform, date), so k = 1 before any work.
- **Minors are present** (499 rows aged 13-17) and the data is mental-health data, so I treated this as a public release of special-category data and chose a high target k.
- **Several columns carry the same information.** Screen time, sleep and physical activity are almost perfectly correlated (|r| about 1.0). Coarsening only one of them would be useless, so all three are rounded together.

## 3. Threat model

I assume an attacker who knows a target's **age, gender, platform and roughly when they took part** (public profiles, acquaintances, scraped data, possibly AI-assisted linking), and who wants to find the target's row or learn their mental-health values. I did not treat the behaviour columns as quasi-identifiers because they are hard to know from outside, but I measured the residual risk if they are known (Section 4).

## 4. Strategy and why

1. **Remove the direct identifier** (name). No replacement id is added, and the rows keep the order of the original file.
2. **Generalize quasi-identifiers** (global recoding): age to five bands (the minors stay in their own band, which keeps their analysis possible) and date to year. A finer date level was tested and rejected: with platform kept, quarters would have forced about 39% of rows to be suppressed at k = 10.
3. **Local recoding for the small group gender = "Other"** (99 rows, 2%). With global recoding this group is too small, and enforcing k = 10 would have deleted **all 99 rows**, erasing non-binary respondents from the data. Instead their rows get coarser values: age bands 13-24 / 25-34 / 35-69, platform in two families (Visual/Video, Social/Messaging) and year "2024-2025". All 99 rows survive, at the cost of less precision for this group. The platform column therefore holds 9 labels (7 platforms plus the 2 family labels).
4. **Round the behaviour columns** to reduce fingerprinting (a technique of generalization). Raw data has 606 rows with a unique combination of the six numeric values. After rounding, only 5 remain.
5. **Enforce k by suppression** (delete rows in classes smaller than 10). After steps 2 and 3, nothing needed to be deleted.
6. **Measure** k, distinct and entropy l-diversity and t-closeness for all four sensitive columns, then check utility.

**Why k = 10:** the course range for public releases is 10 or more, and this is sensitive health data about minors and adults. Higher k would need coarser age and platform and would damage utility.

## 5. Results and analysis of the approach

| Measure                                                             | Value                                                              |
| ------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Rows kept                                                           | 5,000 of 5,000 (0% suppressed)                                     |
| Equivalence classes                                                 | 146 (sizes 11 to 76, median 28)                                    |
| k-anonymity                                                         | **11** (max re-identification probability 9.1%; average risk 2.9%) |
| Distinct l-diversity                                                | 1 for all four sensitive columns                                   |
| Entropy l-diversity                                                 | 1.00 for all four                                                  |
| t-closeness (worst class)                                           | mental_state 0.93, anxiety 0.91, stress 0.93, mood 0.93            |
| Rows unique on the 4 quasi-identifiers plus the 6 behaviour columns | 366 (7.3%)                                                         |

Removing the id column changes none of the numbers above: it was never a quasi-identifier or a sensitive column.

**Identity disclosure is controlled** by k = 11 for an attacker with the assumed knowledge. The residual weakness is an attacker who also knows precise behaviour values (for example from a phone's screen-time report): 366 rows are still unique in that case.

**Attribute disclosure is not controlled, and I measured why.** In this data the sensitive values follow from age and platform: all 3,606 respondents under 35 are "Stressed", while "Healthy" and "At_Risk" appear only from age 35; anxiety of 2 or more always means "Stressed"; stress is nearly determined by social media time. So many classes are homogeneous (l = 1), and some are far from the overall distribution (t up to 0.93). This is the homogeneity and skewness attack from the course.

I tested stricter designs with k of at least 10 (global recoding only):

| Design                                         | l (mental / anxiety / stress / mood) | Worst t (mental / anxiety / stress / mood) | Cost                                      |
| ---------------------------------------------- | ------------------------------------ | ------------------------------------------ | ----------------------------------------- |
| Chosen: 5 age bands, 7 platforms, gender, year | 1 / 1 / 1 / 1                        | 0.93 / 0.91 / 0.93 / 0.93                  | Lowest information loss                   |
| Platform in 2 families                         | 1 / 2 / 2 / 2                        | 0.77 / 0.76 / 0.77 / 0.76                  | Platform detail lost                      |
| 2 age bands, platform in 2 families            | 1 / 2 / 3 / 2                        | 0.54 / 0.55 / 0.65 / 0.55                  | Age and platform detail lost              |
| Platform removed                               | 1 / 2 / 2 / 2                        | 0.40 / 0.53 / 0.71 / 0.41                  | Platform column lost                      |
| Age and gender removed, platform in 2 families | 2 / 3 / 4 / 3                        | 0.09 / 0.30 / 0.19 / 0.18                  | Age, the strongest driver of stress, lost |

Stricter settings raise l from 1 to 2 or 3, but t stays high (0.4 to 0.77) unless age is removed. Since age explains most of the variation in stress and mental state, a low t cannot be reached without destroying the main relationship a researcher would study. I therefore kept the design with the least information loss and documented the limit instead of claiming protection that the data cannot give.

## 6. Utility check (original vs anonymized)

- Gender and mental_state shares are identical; platform shares differ by at most 1.1 points (caused by the 99 "Other" rows moving into platform families).
- Means barely move: screen time 373.06 to 373.04, social media time 175.33 to 175.31, sleep 7.13 to 7.12, activity 22.69 to 22.59.
- The largest change in any pairwise correlation is 0.041. Screen time vs stress: 0.836 to 0.835. Social media time vs anxiety: 0.897 to 0.895.
- Mean stress by age band and by platform changes by at most 0.01 for the Female/Male rows (for example 13-17: 7.71 to 7.71, 45-69: 5.58 to 5.58, TikTok: 7.93 to 7.94).
- Lost detail: exact age, exact dates (only the year remains, and 2025 covers January to November), exact minutes, and exact year and platform for the 99 "Other" rows.

## TLDR

1. Identifiers: who can be named directly
   The only direct identifier is person_name. We removed it completely. In this dataset one name appears with many different ages, so it doesn't point to one real person. That means we didn't need a pseudonym, because nothing needs rows to be linked.

2. Quasi-identifiers: facts that can point to someone
   Age, gender, platform and date aren't names, but together they can single someone out. In the raw data, 4,910 of 5,000 rows were unique on these four, so anyone who knew them could find the right row.

3. Sensitive data: what we must protect
   The mental-health columns (mental_state, anxiety, stress, mood). This is health data, and some of it belongs to minors.

4. Who we imagined as the attacker
   Someone who knows a person's age, gender, platform and roughly when they took part, and wants to find that person's row.

5. What we did about it
   Made the quasi-identifiers vaguer. Exact age became 5 bands (13-17, 18-24, and so on), and exact date became the year.
   Gave the small "Other" gender group special treatment. There are only 99 such rows, and the normal rules would have deleted all of them. They got coarser age bands and platform groups instead, so they stay in the data.
   Rounded the behaviour columns (screen time, sleep, activity). On their own they can fingerprint someone, since 606 rows had a unique combination, and rounding cut that to 5.
   Kept the mental-health values untouched, so the data stays useful for research.

6. How we checked it
   We measured k, the size of the smallest group of look-alike rows. We aimed for at least 10 and got 11. So an attacker who knows the four facts always finds at least 11 matching rows, and has at most a 9.1% chance of picking the right one (2.9% on average). No rows had to be deleted. Utility stayed very close to the original: means moved by 0.1 or less, and correlations by at most 0.041.

## 7. Limitations and recommendations

- The guarantees hold only for the four assumed quasi-identifiers. An attacker with more knowledge faces smaller classes.
- l-diversity and t-closeness are not met (Section 5). Anyone published in a class of homogeneous values can have those values inferred. If a stronger attribute guarantee is required, a different approach is needed, such as differentially private statistics or synthetic data trained with differential privacy, instead of microdata.
- The rows keep the order of the original file and are not shuffled. Whoever holds the original file can match rows by position. Shuffling the rows before release, without publishing a seed, would remove this.
- Membership disclosure (whether a person took part at all) is not addressed.
- Release together with conditions of use (no re-identification, no linking with other datasets), and re-assess the risk if new external datasets appear. Several versions of the same data should not be published, because they can be intersected.
