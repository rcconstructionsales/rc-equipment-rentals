# RC Trucking Website — React + Vite

## Run locally

```bash
npm install
npm run dev
```

Open the local URL shown by Vite (usually http://localhost:5173).

## Add your equipment photos

Put your photos in `public/images/` and use the filenames already referenced by the site, for example:

- `foton-mini-dumptruck.png`
- `10-wheeler-dumptruck.png`
- `foton-forward-hurricane.png`
- `fuso-self-loading-truck.png`
- `hyundai-boom-truck.png`
- `komatsu-pc70-8.png`
- `komatsu-pc130.png`
- `pay-loader.png`
- `mttc-pison-road-roller.png`
- `logo.png`

Because these files live in `public/images`, the existing `images/...` paths work in the React/Vite app.

## Important

The first migration intentionally preserves the existing visual design and content. The next step can split the page into real React components and move the fleet list into data so adding/editing equipment becomes much easier.
