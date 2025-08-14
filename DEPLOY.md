
# Déploiement rapide

## Vercel
1) Importer le dossier sur https://vercel.com/new (ou connecter GitHub).
2) Build Command: `npm run build`
3) Output: `dist`
4) Framework: Vite
-> Cliquez Deploy.

## Netlify (drag & drop possible)
1) https://app.netlify.com/drop
2) Sélectionner le projet (zip ou repo)
3) Build: `npm run build` ; Publish: `dist`
4) Les routes SPA sont déjà gérées par `netlify.toml` (redirect 200).

## Scripts utiles
- `npm run dev` (local)
- `npm run build`
- `npm run preview`
