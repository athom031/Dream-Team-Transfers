# Transfermarkt scraper

This Python pipeline prepares the club and player snapshot used by [Dream Team Transfers](../README.md). It discovers clubs from Transfermarkt’s competition pages, reads each club’s squad page, and writes five CSVs linked by IDs. The React app serves the resulting files as static assets.

## Source seasons and coverage

The 2026/27 edition uses `MEMBERSHIP_SEASON_ID = 2026` to identify which clubs belong in each league and `SQUAD_SEASON_ID = 2025` to pull their preceding season’s squads. The two settings are independent so newly promoted and relegated clubs can be placed in the right competition for the simulation. [Season settings](constants/scrape_config.py)

The eight supported leagues are the Premier League, Championship, La Liga, Bundesliga, Serie A, Ligue 1, Liga Portugal, and Eredivisie. The default mode reads the configured membership pages. The projected mode supports explicit club moves when those pages are incomplete. [League configuration and projected overrides](constants/leagues_to_parse.py)

## Pipeline

1. **Discover clubs.** Requests fetches competition HTML and Beautiful Soup extracts the club name, crest, and squad-page URL. The script writes `scraped_data/supported_teams.csv`. [Club scraper](scraped_data/scrape_and_get_supported_teams.py)
2. **Collect squad records.** The player scraper visits each squad page and extracts names, positions, kit numbers, nationalities, birth dates, market values, and image URLs. Requests uses timeouts and retries. The scraper logs failed squad requests and unreadable player rows, continues with the remaining data, and writes progress in batches. [Player scraper](scraped_data/scrape_and_get_supported_players.py) · [HTTP helper](utils/get_page_soup.py) · [Player parser](utils/get_player_data.py)
3. **Write the app dataset.** pandas deduplicates source rows and writes `players.csv`, `teams.csv`, `leagues.csv`, `positions.csv`, and `nations.csv` under `csvs/`. Each player record links to its club, league, position, and nationality and carries a market value in euros. [CSV writers](utils/csv_writer.py) · [Output CSVs](csvs)

## Refresh the app snapshot

Set the membership and squad seasons, then run these commands from the repository root.

```bash
cd transfermarkt_scraper
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Review the scraper log for skipped clubs or rows. Compare the competition membership and player counts with the current snapshot and check that the player records reference valid club, league, position, and nation IDs. A completed scrape can still contain gaps if individual requests or rows failed.

From `transfermarkt_scraper/`, copy the reviewed files into the app.

```bash
cp csvs/{leagues,nations,players,positions,teams}.csv ../dream_team_transfers/public/
```

Check the club picker IDs against the new team CSV. Player and club IDs are assigned from the dataset, and the browser save and generated assets reference those IDs. Review any ID changes when replacing the snapshot, especially for existing saves. Regenerate the image assets from the refreshed CSVs, then run the app smoke test with a fresh save. [Club picker configuration](../dream_team_transfers/src/constants/pl-team-infos.js) · [Asset regeneration and app smoke test](../dream_team_transfers/README.md)
