# Mrun — Site institutionnel

Site internet de l'association **Mrun** (trail running & course nature).

## Structure

```
.
├── index.html                                # Page d'accueil
├── communiques.html                          # Liste des communiqués
├── communiques/
│   ├── 2026-02-defi-x-sport-drome.html       # Communiqué Défi X Sport Drôme
│   ├── 2026-04-grand-raid-ventoux.html       # Communiqué Grand Raid du Ventoux
│   ├── 2026-06-marathon-mont-blanc.html      # Communiqué Marathon du Mont-Blanc
│   ├── 2026-09-ultra-trail-vercors.html      # Communiqué Ultra Trail du Vercors
│   ├── 2026-10-run-in-lyon.html              # Communiqué semi-marathon Run In Lyon
│   ├── 2026-10-allentrail.html               # Communiqué All'enTrail (Allan)
│   ├── 2026-10-malatarun-trail-de-la-raye.html # Communiqué week-end Malata'Run & Trail de la Raye
│   ├── 2026-11-veni-vici.html                # Communiqué VENI VICI (Uzès → Nîmes)
│   └── 2026-11-saintelyon.html               # Communiqué SaintéLyon — SaintéSprint (Mathilde & Mathieu)
├── matmau.html                               # Page privée (non listée) — plan SaintéSprint
├── UTV26.html                                # Page privée (non listée) — plan de course UTV 84K (généré)
├── utv26-sw.js                               # Service worker de UTV26.html (lecture hors réseau)
├── tools/utv26/                              # Sources et générateur de UTV26.html (voir son README)
├── chantier/                                 # Outil privé (non listé) — documents de chantier, en test
├── public/                                   # Photos (dossier par course : 2026GRV, 2026MMB, 2026RunInLyon, 2026VeniVici, 2026SainteLyon…)
└── assets/
    ├── css/style.css                         # Feuille de style du site
    ├── css/plan.css                          # Feuille de style de la page plan
    ├── js/main.js                            # Interactions (nav, scroll, animations)
    ├── js/plan.js                            # Rendu du plan, des graphiques et de la nav
    ├── js/plan-saintesprint-data.js          # Données du plan (généré depuis le JSON)
    ├── js/plan-comparaison-data.js           # Séries de comparaison v5 vs prépa 2024
    └── data/plan-saintesprint-mm.json        # Source des données du plan
```

## Lancer en local

Site 100% statique. Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```bash
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Ajouter un communiqué

1. Dupliquer `communiques/2026-04-grand-raid-ventoux.html`
2. Renommer le fichier (`AAAA-MM-slug.html`)
3. Mettre à jour le contenu et l'image de couverture
4. Ajouter une carte dans `communiques.html` et `index.html`

Après une modification de `assets/css/style.css` ou `assets/js/main.js`, incrémenter le jeton
`?v=AAAAMMJJ` de leurs balises dans toutes les pages publiques (accueil, Communiqués, pages légales,
communiqués) : sans lui, un navigateur peut garder l'ancienne version en cache et afficher la
nouvelle page avec l'ancien style. `vercel.json` sert aussi ces deux fichiers en `must-revalidate`.

## Page privée — plan d'entraînement

`matmau.html` est un plan d'entraînement personnel (SaintéSprint 2026, version **v5**
— contraintes de septembre intégrées). La page
**n'est liée depuis aucune autre page** du site : elle n'est accessible que par
son URL directe — <https://mrun.fr/matmau.html>.

Elle est aussi marquée `noindex, nofollow` (balise `<meta name="robots">` + en-tête
`X-Robots-Tag` déclaré dans `vercel.json`) pour ne pas remonter dans les moteurs
de recherche. Ce n'est pas une protection par mot de passe : qui a le lien a la page.

Les séances cochées sont stockées dans le `localStorage` du navigateur — rien
n'est envoyé sur un serveur, et la progression est propre à chaque appareil.

### Mettre à jour le plan

1. Remplacer `assets/data/plan-saintesprint-mm.json`
2. Régénérer le fichier JS consommé par la page :

```bash
{ printf 'window.PLAN_SAINTESPRINT = '; cat assets/data/plan-saintesprint-mm.json; printf ';\n'; } \
  > assets/js/plan-saintesprint-data.js
```

La page se réadapte seule : nombre de semaines, totaux, graphique, compte à rebours
et détection de la semaine en cours sont tous calculés depuis les données.

Champs attendus par semaine : `code_semaine` (S1…S14), `semaine_avant_course` (S-13…S0),
`dates_affichage`, `phase`, `focus`, `contraintes` (optionnel), `renforcement`, `velo`,
les totaux, et une liste `seances` (`code`, `type`, `jour_suggere`, `duree_min`,
`intensite`, `km_estimes`, `denivele_m`, `detail_seance`, `element_en_tete`, `autres`).
Une séance dont le `type` contient « vélo » est traitée comme sans impact : km et D+
s'affichent en « — ».

### Cache des ressources

`matmau.html` charge ses ressources avec un jeton de version (`?v=5.1`) et
`vercel.json` les sert en `must-revalidate` : le navigateur revalide à chaque
visite, donc une mise à jour des données est visible sans vider le cache.
Après une modification de `plan.js`, `plan.css` ou d'un fichier de données,
incrémenter le jeton dans `matmau.html` reste la garantie la plus sûre.

### Mettre à jour le comparatif

`assets/js/plan-comparaison-data.js` contient les séries hebdomadaires du plan actuel
et de la préparation 2024 (durée, km, D+). Dans les deux séries : **course finale exclue**
et **course à pied uniquement** — c'est la seule base comparable, et les totaux affichés
dans cette section diffèrent donc volontairement de ceux du plan complet.

## Page privée — plan de course UTV 84K

`UTV26.html` est le plan de course de Mathilde pour l'**Ultra Trail du Vercors
84K du samedi 12/09/2026** : suivi des 23 points de passage sur 5 scénarios,
organisation des ravitos, plan nutrition, briefing des 13 phases de la journée
et 20 bascules « what if ». Conçue pour être ouverte sur téléphone pendant la
course — mobile d'abord, gros boutons, thème clair/sombre, taille de texte
réglable.

Comme `matmau.html` : **liée depuis aucune autre page**, `noindex, nofollow`
(balise + `X-Robots-Tag` dans `vercel.json`), accessible seulement par son URL
directe — <https://mrun.fr/UTV26.html>. Ce n'est pas une protection par mot de
passe : qui a le lien a la page.

Particularités :

- **Un seul fichier, zéro requête réseau** au chargement (pas de CDN, pas de
  police web, pas d'analytics) : profil du parcours dessiné en SVG inline.
- `utv26-sw.js` est un service worker de **portée limitée à `/UTV26.html`**
  (il n'intercepte rien d'autre sur le site), en stratégie **réseau d'abord** :
  en ligne la page servie est toujours celle du serveur, hors ligne elle se
  recharge depuis la dernière copie — utile en zone blanche dans le Vercors.
- Heures saisies, cases cochées et notes restent dans le `localStorage` de
  l'appareil (clé `utv84k_v3`) : rien n'est envoyé sur un serveur.

### Mettre à jour la page

La page est **générée** : ne pas l'éditer à la main.

```bash
cd tools/utv26 && python3 build.py   # -> ../../UTV26.html
```

Contenu, données de pacing et procédure de vérification : voir
[`tools/utv26/README.md`](tools/utv26/README.md).

## Outil privé — documents de chantier

`chantier/` est un outil web autonome, sans lien avec le reste du site : il sert aux techniciens
des Piscines de l'Olympe à remplir, faire signer et envoyer par e-mail leurs documents de chantier.
Il est hébergé ici le temps des tests, avant sa mise en ligne sur le site de l'entreprise —
<https://mrun.fr/chantier>.

- La page **n'est liée depuis aucune autre page** du site et porte `noindex` (balise dans la page
  et en-tête `X-Robots-Tag` dans `vercel.json`).
- L'accès se fait par compte (un par personne) avec un code à 6 chiffres vérifié par le serveur.
- Le fichier clients est importé par le bureau dans l'outil, déposé dans le stockage privé, puis récupéré automatiquement par les téléphones de l'équipe.
- `api/chantier.js` est la fonction serveur de l'outil : comptes des techniciens, codes personnels et fichier clients partagé. Les données sont dans un stockage Vercel Blob privé (région Paris), jamais dans ce dépôt.
- `chantier/sw.js` est un service worker de **portée limitée à `/chantier/`** (lecture hors réseau).
- `vercel.json` renvoie `/chantier` vers `/chantier/index.html` : sans cela, les fichiers voisins
  de la page ne se chargent pas.
- Le dossier est une copie d'une source tenue hors de ce dépôt : ne pas le modifier ici.
