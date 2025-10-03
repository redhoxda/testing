# test-app (Vite + React + Tailwind)

## Quick start
```bash
npm i
npm run dev
```

## Build
```bash
npm run build
```

## Deploy to GitHub Pages
Repo: https://github.com/redhoxd/test-app

1. Set remote & push
```bash
git init
git remote add origin https://github.com/redhoxd/test-app.git
git branch -M main
git add .
git commit -m "first deploy"
git push -u origin main
```

2. Deploy
```bash
npm run deploy
```

3. GitHub Pages
- Settings → Pages → Source: **gh-pages**, Folder: **/(root)**
- URL: https://redhoxd.github.io/test-app
