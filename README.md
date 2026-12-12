# portfolio-data

Small public datasets and pages for Jeremy Loukas's data portfolio, updated by automated jobs.

## Rain map (`rain/`)

[Will it rain today?](https://jloukas.github.io/portfolio-data/rain/) — chance of rain for the rest of the
day (National Weather Service hourly forecast) and rain measured so far at each city's airport station
(Iowa Environmental Mesonet observations), for about 38 US cities. Updated hourly.

- `rain/latest.csv`: one row per city, overwritten each hour
- `rain/days/YYYY-MM-DD.csv`: the same rows for each local day (the last update of the day stays),
  for comparing forecasts with what fell

Government weather data only. Each city's day runs midnight to midnight local standard time.
