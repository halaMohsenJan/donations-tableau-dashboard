# Donations Tableau Dashboard

An interactive Tableau dashboard that analyzes donation activity over time, by initiative category, and by payment method.

## What it answers

- How donation amounts change by year, quarter, and month
- Which initiative categories receive the most donations
- How payment methods are distributed across donations
- Whether donation titles were missing (data-quality flag)

## Data

Three open datasets from the Ehsan platform, published by the Saudi Data and Artificial Intelligence Authority (SDAIA):

1. **إحصائيات التبرعات لمنصة إحسان بشكل ربعي لسنة 2023** (Ehsan Platform Donation Statistics, Quarterly, 2023)
2. **إحصائيات التبرعات لمنصة إحسان بشكل ربعي لسنة 2024** (Ehsan Platform Donation Statistics, Quarterly, 2024)
3. **عينة لتبرعات 1500 معرف على منصة إحسان** (Sample of 1,500 Donor IDs on the Ehsan Platform)

**License:** Open Data License v2.0 (رخصة استخدام البيانات المفتوحة، النسخة 2.0، مارس 2023). A full copy is included in this repository as `LICENSE-Open-Data-License-v2.0.pdf`.

**Scope:** this license does not cover personal data. User IDs in the processed file are anonymized and contain no names, emails, or phone numbers.

**Cleaning:** user IDs are anonymized, and the processed file contains no names, emails, or phone numbers.

**Key fields:** `User_ID`, `Donation_Timestamp`, `Donation_Date`, `Year`, `Month_Name`, `Quarter`, `Donation_Amount`, `Initiative_Category`, `Payment_Method`, `Title_Missing_Flag`

## Tools

- Tableau (Desktop or Public)
- Data cleaning done before import (see the workbook for the processed dataset)

## How to view

Open `Ehsan_Final.twbx` in Tableau Desktop or Tableau Public. The `.twbx` file includes the data, so you don't need a separate download.
