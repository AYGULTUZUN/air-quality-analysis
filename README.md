# Air Quality Analysis

When do air pollutants peak during the day and the year? I analysed 9,357 hourly records from a roadside station in an Italian city, combining Python with my background in chemical engineering and occupational health and safety.

## Key findings

- **Benzene peaks at 19:00** (average 17.74 µg/m³) and is lowest at 04:00 (2.92 µg/m³). The morning and evening peaks match typical commuting hours.
- **40.7%** of valid hourly benzene measurements were at or above 10 µg/m³, the analysis threshold I chose.
- **Benzene and carbon monoxide move together** (correlation 0.93), which suggests a shared source, most likely vehicle exhaust.
- **August 2004 had the lowest monthly average** for all four pollutants.
- **Nitrogen oxides were highest in November 2004** (424 ppb).

## Data

Vito, S. (2008). *Air Quality* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C59K5F

Hourly records from March 2004 to April 2005

## What I did

1. Removed empty rows and columns, and converted the missing-value code (-200) to real missing values
2. Compared benzene levels by hour, month and work shift
3. Compared benzene, carbon monoxide, nitrogen oxides and nitrogen dioxide
4. Checked how the pollutants relate to temperature and humidity
5. Interpreted the results from a chemical engineering perspective

## Limitations

- 10 µg/m³ is an analysis threshold I chose, not a legal limit.
- About 18% of the carbon monoxide, nitrogen oxides and nitrogen dioxide measurements are missing.
- The data has no traffic or heating measurements, so the causes I suggest are interpretations, not proven results.
- Benzene values may have been calculated from a sensor signal, so I interpret them with caution.
- These are outdoor measurements and cannot be compared directly with workplace exposure limits.

## Tools

Python, pandas, NumPy, Matplotlib

## Full notebook

[View on Kaggle](https://www.kaggle.com/code/aygltzn/air-quality-analysis) (notebook text in Turkish)

## Türkçe özet

İtalya'daki bir şehirde, yol seviyesinde ölçülen 9357 saatlik hava kalitesi kaydını inceledim. Benzen ortalaması en yüksek değerine akşam 19'da ulaşıyor. Benzen ile karbon monoksit birlikte artıp azalıyor (0,93). Bu, ortak bir kaynağa, büyük olasılıkla egzoz gazlarına işaret ediyor.
