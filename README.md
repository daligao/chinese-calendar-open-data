# Chinese Calendar & Culture Open Data

Six datasets, including 73,049 daily Gregorian–lunar calendar records covering 1901–2100. The datasets also cover Chinese New Year and Lantern Festival dates, solar terms, zodiac year boundaries, traditional festivals, and the sexagenary cycle.

- [Download v1.0.0](https://github.com/daligao/chinese-calendar-open-data/releases/tag/v1.0.0) as ZIP (CSV, JSON and SQLite) or SQLite.
- [Browse the datasets and data dictionary](https://chinesefortunetools.com/data/).
- [Read the attribution, applicable terms and data limitations](ATTRIBUTION.txt).
- [Open the interactive Python notebook in Colab](https://colab.research.google.com/github/daligao/chinese-calendar-open-data/blob/main/explore-calendar.ipynb) or [preview the notebook on GitHub](explore-calendar.ipynb).

The SQLite database can answer questions such as which festivals fall in February 2027:

```sql
SELECT event_date, event_name_en
FROM calendar_events
WHERE event_date BETWEEN '2027-02-01' AND '2027-02-28'
ORDER BY event_date;
```

The example returns Chinese New Year on February 6 and Lantern Festival on February 20. Calendar records derive from Hong Kong Observatory source data. Solar terms have civil-day precision.
