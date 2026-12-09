# Dream Team Transfers app

The React app lets Premier League fans rebuild a squad in the 2026/27 edition. It runs the transfer rules and saves progress in the browser. [Project overview](../README.md) · [Hosted simulator](https://dream-team-transfers.netlify.app/)

## Run locally

From this directory, use Node.js and npm to install the dependencies pinned in the lockfile.

```bash
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000). Run `npm run build` to produce the static bundle in `build/`. For static hosting, configure a fallback to `index.html` so React Router can handle direct visits and refreshes on app routes.

## App workflows

- **Starting Eleven** renders the selected formation and pitch. Desktop users drag players into slots. Mobile users tap a slot and choose from the squad. [Lineup and formations](src/components/DreamTeam/StartingEleven/StartingEleven.js) · [Formation definitions](src/utils/formations.js)
- **Squad List** displays the active roster and allows sales and kit-number changes. Selling a player moves their listed value from squad valuation to the available budget and clears any lineup slot they occupy. [Squad List](src/components/DreamTeam/SquadList/SquadList.js)
- **Player Market** filters the catalog by name, league, club, nationality, position, and listed value. The saved budget is checked before a signing is written. [Player Market](src/components/DreamTeam/PlayerMarket/PlayerMarket.js) · [Transfer operations](src/db/db-utils.js)
- **Transfer Summary** looks up bought and sold players by ID and adds up their listed values to calculate net spend or profit. Selling a player signed during the simulation removes that signing from the summary. [Transfer Summary](src/components/DreamTeam/TransferSummary/TransferSummary.js) · [Sale handling](src/db/db-utils.js)
- **Export Team** uses the browser’s Canvas API to draw the current starting lineup and download a PNG. It prefers bundled WebP crests, flags, and portraits, can try remote image URLs as fallbacks, and uses player initials when a portrait is unavailable. [Lineup export](src/components/DreamTeam/StartingEleven/StartingEleven.js#L605)

## Catalog and save data

The React views load `players.csv`, `teams.csv`, `positions.csv`, and `nations.csv` from `public/` via the browser’s Fetch API. Player records point to club, league, position, and nation IDs. The bundled `leagues.csv` is part of the snapshot, and the market uses its own league labels and filter options. [App data loading and routes](src/components/DreamTeam/DreamTeam.js) · [CSV loader](src/utils/parse-csv.js) · [Player Market](src/components/DreamTeam/PlayerMarket/PlayerMarket.js)

PouchDB opens the browser-local `dtt_database` through IndexedDB. Its `dtt_data` document holds the selected club, budget, squad valuation, formation, lineup slots, kit-number overrides, and lists of bought and sold player IDs. Squad and lineup views combine the original roster with the saved changes. A signing debits the budget and adds the player’s ID in the same document write. [Save and transfer operations](src/db/db-utils.js)

## Regenerate export assets

Run the generator from this directory after a [season refresh](../transfermarkt_scraper/README.md). It reads image URLs from the public CSVs, uses Node.js Fetch to download the images, and resizes and converts them to ID-keyed WebP files with Sharp.

```bash
npm run generate-assets -- --force
```

Review the generator’s failure counts and spot-check the new images before publishing. For a targeted refresh, use flags such as `--only=teams --teams=0`. [Asset generation script](scripts/generate-export-assets.mjs)

## Smoke test

1. Open the app at its root in a fresh browser profile and pick a club. Note its starting budget.
2. Sell a player from the Squad List and sign a player you can afford from the Player Market. Check both entries, the budget, and net spend in Transfer Summary.
3. Choose a formation and assign a player to the starting XI. Reload from the app root and confirm that the formation and assignment return.
4. Select **Export Team** on desktop or **Share Export** on mobile. Open the downloaded PNG and check that it shows the selected formation and players.
