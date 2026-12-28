# Bengaluru_complaints
Here we have 13.2 Lakhs row of data which had the complaints from overall Bengaluru area.

# Bengaluru Civic Complaint Intelligence

Finding where civic complaints pile up in Bengaluru, what stays open and what is likely to rise next.

**Status:** in progress (data cleaning).

## Planned work
- [ ] Data cleaning (Python, pandas)
- [ ] SQL analysis (PostgreSQL)
- [ ] Dashboard
- [ ] Monthly forecast for the top three categories
- [ ] Plain-English question agent, with measured accuracy

## Data
[Vonter/bbmp-citizen-grievances](https://github.com/Vonter/bbmp-citizen-grievances), made available under the ODbL licence.
The data is not stored in this repository.

## Run it
1. `pip install pandas jupyter`
2. Download [citizen-grievances.csv.gz](https://github.com/Vonter/bbmp-citizen-grievances/raw/refs/heads/main/data/citizen-grievances.csv.gz), extract it and place the CSV in `Data/`.
3. Run `Data_cleaning/01_data_cleaning.ipynb` from top to bottom.

## Limitations
- No resolution dates, so resolution time cannot be measured.
- No citizen-written complaint text.
- "Closed" does not prove the problem was fixed.
- More complaints can mean more reporting, not worse conditions.
