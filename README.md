# Donations Tableau Dashboard

An interactive Tableau dashboard that analyzes donation activity over time, by initiative category, and by payment method.

## What it answers

- How donation amounts change by year, quarter, and month
- Which initiative categories receive the most donations
- How payment methods are distributed across donations
- Whether donation titles were missing (data-quality flag)

## Data

- **Source:** Ehsan platform donation statistics, published as open data by the Saudi Data and Artificial Intelligence Authority (SDAIA). Dataset title: "إحصائيات التبرعات لمنصة إحسان بشكل ربعي لسنة 2024" (Ehsan Platform Donation Statistics, Quarterly, 2024).
- **License:** Saudi Open Data License (رخصة البيانات المفتوحة). Reuse requires attribution to SDAIA.
- **Cleaning:** user IDs are anonymized, and the file contains no names, emails, or phone numbers.
- **Size:** about 40,000 rows
- **Key fields:** `User_ID`, `Donation_Timestamp`, `Donation_Date`, `Year`, `Month_Name`, `Quarter`, `Donation_Amount`, `Initiative_Category`, `Payment_Method`, `Title_Missing_Flag`

## Attribution

Data: Saudi Data and Artificial Intelligence Authority (SDAIA), Ehsan Platform Donation Statistics, licensed under the Saudi Open Data License.

## Tools

- Tableau (Desktop or Public)
- Data cleaning done before import (see the workbook for the processed dataset)

## How to view

Open `Ehsan_Final.twbx` in Tableau Desktop or Tableau Public. The `.twbx` file includes the data, so you don't need a separate download.
