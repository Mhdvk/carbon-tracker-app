# Carbon Tracker App

A web application for monitoring deforestation in Indonesia through an interactive map and visualizations of forest-cover change that can be explored by region.

## Features

- Interactive forest-cover map built with Leaflet
- Regional data filtering and comparison
- Regional comparison charts with Recharts
- Data stored in PostgreSQL, with analytics through Metabase

## Tech Stack

- Next.js
- React
- TypeScript
- Tailwind CSS
- Leaflet
- Recharts
- PostgreSQL
- Metabase

## Running the Project

```bash
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

- `app/` — Next.js pages and routing
- `components/` — UI components
- `context/` — global application state
- `data/` and `csv_indonesia/` — forest-cover data by region
- `hooks/`, `lib/`, `utils/` — supporting logic
- `scripts/` — data-processing scripts
