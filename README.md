# Dream Team Transfers

**An independent Premier League transfer-window simulator · 2026/27 edition**

Pick one of 20 Premier League clubs and take charge of its summer window. Sell players to fund new signings, scout eight European leagues within a club-specific budget, and build a starting XI you can share.

[Play Dream Team Transfers](https://dream-team-transfers.netlify.app/)

## Why I built it

As a Manchester United fan, I’d spent enough summers refreshing transfer news and debating how I’d rebuild the squad. Football Manager inspired me to turn that question into a focused summer-window simulator. I built the Python data pipeline and React app around the decisions I wanted to make as a fan. Who should go, where should I scout, and what would my starting XI look like when the window closed?

## Run your summer window

1. **Set your starting XI.** Choose a formation and place players on the pitch by dragging them on desktop or selecting them from the player picker on mobile. [Starting Eleven](dream_team_transfers/src/components/DreamTeam/StartingEleven/StartingEleven.js)
2. **Sell players from your squad.** A sale credits the player’s listed market value to your budget, reduces your squad valuation, and clears their lineup slot if assigned. [Squad List](dream_team_transfers/src/components/DreamTeam/SquadList/SquadList.js)
3. **Scout and sign players.** Search by name or filter by league, club, nationality, position, and price. Your club starts with a configured budget in euros, and signings are limited by the remaining balance. [Player Market](dream_team_transfers/src/components/DreamTeam/PlayerMarket/PlayerMarket.js) · [Club budgets](dream_team_transfers/src/constants/pl-team-infos.js)
4. **Review your transfer business.** See arrivals, departures, fees paid and received, net spend or profit, remaining budget, and squad valuation. [Transfer Summary](dream_team_transfers/src/components/DreamTeam/TransferSummary/TransferSummary.js)
5. **Export and share your team.** Download a PNG of your starting XI in its selected formation. The browser’s Canvas API draws the pitch, club crest, and player cards using bundled assets. [Lineup export](dream_team_transfers/src/components/DreamTeam/StartingEleven/StartingEleven.js#L605) · [Asset generator](dream_team_transfers/scripts/generate-export-assets.mjs)

## Preparing the transfer market

I configured league membership and squad sourcing independently so the **2026/27 edition** could reflect promotion and relegation while using **2025/26 squad pages** to seed the summer rebuild. The pipeline fetches Transfermarkt’s HTML with **Requests**, extracts club and player data with **Beautiful Soup**, and uses **pandas** to produce five linked CSVs for players, teams, leagues, positions, and nations. [Scraper pipeline](transfermarkt_scraper/README.md) · [Season configuration](transfermarkt_scraper/constants/scrape_config.py)

The bundled snapshot has **6,170 player records across 156 clubs** in the Premier League, Championship, La Liga, Bundesliga, Serie A, Ligue 1, Liga Portugal, and Eredivisie. The simulator uses listed market values as transfer fees and configured club budgets as spending limits. [Bundled data](dream_team_transfers/public)

## Saving a rebuild in the browser

I separated the market snapshot from each fan’s rebuild. **React** loads the bundled CSVs with the browser’s **Fetch API**, and **PouchDB** stores a single save document in **IndexedDB**. The save holds the club, budget, squad value, formation, eleven lineup slots, kit-number edits, and signed and sold player IDs. The app combines those IDs with the original roster to reconstruct the current squad after a reload. [CSV loader](dream_team_transfers/src/utils/parse-csv.js) · [Save model and transfer operations](dream_team_transfers/src/db/db-utils.js)

## Run locally

From the repository root, install the app dependencies and start the development server.

```bash
cd dream_team_transfers
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000). Run `npm run build` from the app directory to create the production bundle.

[Application setup and smoke test](dream_team_transfers/README.md) · [Season refresh workflow](transfermarkt_scraper/README.md)
