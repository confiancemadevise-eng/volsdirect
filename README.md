# VOLS DIRECT
1. `npm install`
2. Copiez `.env.example` en `.env.local` et collez votre jeton Duffel dans `DUFFEL_TOKEN`.
3. `npm run dev` puis ouvrez http://localhost:3000
Sans jeton, le site reste en mode démonstration.

## Publier gratuitement sur Vercel
1. Mettez le dossier sur GitHub.
2. vercel.com > Add New Project > importez le dépôt.
3. Settings > Environment Variables : ajoutez `DUFFEL_TOKEN`.
4. Deploy : vous obtenez une adresse `xxx.vercel.app`.

Note : un jeton `duffel_test_` renvoie des vols de test (sandbox), pas de vrais prix.
