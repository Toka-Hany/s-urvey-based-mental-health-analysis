# Mental Health Survey Dashboard

What 1,167 people in Egypt told us about stress, sleep, and asking for help.

## Overview
An interactive Power BI dashboard built on a custom survey of 1,167 respondents from 26 Egyptian governorates, exploring what drives stress, how people cope, and what stops them from seeking help. The data is modelled as a star schema with one fact table and eight dimension tables.

## Key Insights
- 86% believe therapy works, but only 13% have actually seen a doctor. Another 62% wanted to and never did.
- 82% feel stressed often or always. Their average Psychological Balance Index is 2.21 out of 5, against 3.18 for those who rarely feel stressed.
- Cost is the biggest barrier to getting help (49%), followed by not knowing where the services are (39%).
- Work and study are the most reported stressor (67%), ahead of family and society (50%).
- Sleeping is the most common coping method (60%), while exercise comes last (15%). People who sleep 6-8 hours average a higher index (2.77) than those who sleep under 6 (2.43).

*Based on a survey sample of 1,167 respondents. These figures describe this sample and are not representative statistics for Egypt as a whole.*

## Dashboard Features
- A home page summarising the average index, the top stressor, and the awareness gap.
- A governorate map of Egypt and a sunburst of coping styles.
- A sankey chart linking income level to whether people actually sought help.
- A decomposition tree for drilling into combinations of stressors and barriers.
- A heatmap of self-rated mental health by employment status.
- A funnel of the most common barrier combinations.
- A box-and-whisker view of coping counts by coping style, and a line chart tracking the index across marital status.
- Slicers for gender and age group, with page navigation buttons.

## Dashboard Preview

![Mental Health Survey Dashboard - Overview](images/Screenshot%202026-11-29%20213936.png)

![Mental Health Survey Dashboard - Analysis Page 1](images/Screenshot%202026-11-29%20213920.png)

![Mental Health Survey Dashboard - Analysis Page 2](images/Screenshot%202026-11-29%20213851.png)

## Data Cleaning & Preparation
- Collected 1,167 responses through a Google Forms survey, synced to Google Sheets.
- In Python: cleaned the responses, standardised column names, and encoded the multi-select answers as 0/1 flags.
- Built the derived fields: a scaled Psychological Balance Index (0-5) from self-rated mental health, number of stressors, number of barriers, and number of coping methods; an awareness score (0-4.5); and the sleep-hour and coping-style classifications.
- In Power BI: split the flat table into a star schema (one fact table, eight dimension tables) and assigned the correct data types.

## Tools & Techniques
- Power BI: star-schema data model, custom visuals (decomposition tree, sankey, sunburst, heatmap, funnel, box-and-whisker, map), slicers and page navigation.
- Python (pandas): data cleaning, encoding and score calculation.
- Data modeling: one fact table connected to eight dimension tables.

## Dataset
1,167 survey responses covering age, gender, governorate, residence, education, employment, income, sleep hours, social media hours, self-rated mental health, stress level, stressors, barriers to help, and coping methods.

Primary data collected for this project through a Google Forms survey. No external dataset was used.

**Team:** Adham Wageh, Fatma Behairy, Mohamed Fayed, Shahd Essam, Toka Hany.
