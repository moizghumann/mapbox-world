# Earthquake Explorer

An interactive Mapbox globe for seeing where earthquakes cluster and zooming in to individual events. It uses Mapbox’s sample earthquake dataset, a snapshot for exploring the interaction.

[Open the globe](https://mapbox-world.vercel.app)

![Earthquake Explorer globe showing earthquake clusters at world scale](public/globe-picture.png)

## How the interaction works

- [Map and source](src/App.tsx) set up the globe and feed sample GeoJSON to Mapbox. Mapbox handles clustering as the viewport changes.
- [Layers](constants/layers.ts) distinguish clusters, counts and individual points.
- [Cluster click](functions/onClusterClick.ts) asks Mapbox for the cluster’s expansion zoom, then animates the camera to that position.
- [Rotation](functions/calculateRotation.ts) slows as readers zoom in and pauses during interaction, so the overview can move without disrupting close inspection.

## Run locally

Use Node.js 18 or later and a public Mapbox access token.

```sh
npm ci
```

Create `.env.local` in the project root with `VITE_MAPBOX_ACCESS_TOKEN=your-public-mapbox-token`, then run `npm run dev`. Open the URL printed by Vite. Run `npm run build` to type-check and bundle the app.

The base map and [sample earthquake data](https://docs.mapbox.com/mapbox-gl-js/assets/earthquakes.geojson) are supplied by Mapbox. The map also displays OpenStreetMap attribution.
