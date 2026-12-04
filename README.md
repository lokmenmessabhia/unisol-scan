# UNISOL — page de scan étudiant

Page statique utilisée par le QR de présence de l’application enseignante UNISOL.

- `scan.html` : connexion étudiant et confirmation de présence.
- `index.html` : redirection vers `scan.html`.

URL de base configurée dans le secret Supabase `APP_PUBLIC_URL` de la fonction
`teacher-api` : `https://lokmenmessabhia.github.io/unisol-scan`.

La page est générée depuis le template `renderScanPage()` de
`Vanguard-1/supabase/functions/teacher-api/index.ts`. Si le template change,
mettez `scan.html` à jour ici.