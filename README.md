# tide-ride-notices

Local Notice to Mariners data for the **Tide & Ride** widget on [dumptruckguy.com](https://dumptruckguy.com).

- `notices.json` is the only file the widget needs. It is fetched in the browser from  
  `https://glennc6-star.github.io/tide-ride-notices/notices.json`
- It holds plain-English notices and light/marker outages for 10 Gulf Coast regions (Pensacola to Bay St. Louis, plus Grand Bay), with an `asOf` date, `generated_at` timestamp and `source_week` (the USCG Local Notice to Mariners week it was checked against).
- Data comes from the U.S. Coast Guard NAVCEN Local Notice to Mariners (Heartland / Gulf District) and the NAVCEN MSI feed. The file is rebuilt automatically each week, and midweek when something urgent shows up. It is a convenience summary, **not official**. Always check the official USCG notices before you run a channel.
- If the file is more than 9 days old the widget shows an "old data" warning, and if the fetch fails it falls back to a snapshot built into the widget.

Nothing else lives here. No secrets.
