# Veille offres PO / Chef de projet - Nantes

Collecte quotidienne des offres sur deux sources (France Travail,
HelloWork), dedoublonnage, filtrage objectif, puis scoring et synthese par
Claude.

Repartition assumee : Python collecte et filtre sur des criteres binaires.
Claude juge le contenu. Aucun scoring par mots-cles dans le script, il
produirait du bruit.

Persistance : via git. La routine committe et pousse elle-meme
`out/synthese_AAAA-MM-JJ.md` et `state/vues.json` a chaque execution.
Pas de service externe (pas de Google Drive, pas de compte de service).

## Arborescence

```
veille-emploi/
  veille.py            collecte + dedoublonnage + filtres durs
  config.yaml           requete, filtres, grille de scoring, profil
  PROMPT_ROUTINE.md      prompt a coller dans la routine
  state/vues.json        historique 30 jours (dedoublonnage inter-jours),
                          commite par la routine
  data/                  JSON de collecte, un par jour, jamais commite
                          (fichiers de travail, purges par execution)
  out/                   syntheses markdown, commitees par la routine
```

Le suivi des candidatures, lui, ne vit pas dans le depot : c'est un
Artifact (voir plus bas).

## Pipeline de candidatures

La synthese quotidienne est une photo : elle ne montre que les offres
parues ce jour-la. Le pipeline est la memoire du systeme — chaque offre a
50 ou plus y est ajoutee une fois, et n'en sort jamais. C'est la qu'on
retrouve une offre reperee la semaine derniere.

URL fixe, qui ne change jamais :
<https://claude.ai/code/artifact/f10d0942-3cf4-4501-a313-f0589d326fd5>

Le code de la page (HTML/CSS/JS) ne vit que dans cet Artifact en ligne,
pas dans le depot : la routine ne recree jamais l'artifact et ne le
reecrit jamais depuis un fichier local (voir "Comment la persistance
fonctionne" ci-dessous), donc garder une copie versionnee du fichier
n'apportait rien de fiable — elle divergeait silencieusement du contenu
reel a chaque execution.

Trois champs se modifient a la main, directement dans la page :

- **Favori** : l'etoile, independante du statut
- **Statut** : `À traiter` (pose a l'ajout), `Postulée`, `Contacts en
  cours`, `Candidature rejetée`, `Exclue`
- **Notes** : texte libre

### Comment la persistance fonctionne

La page declare la capacite `artifact` : son etat vit dans un ilot JSON
(`<script type="application/json" id="state">`) a l'interieur du document,
et chaque modification republie le document entier a la **meme URL**. La
recherche et les filtres, eux, ne sont pas persistes — ils restent propres
a la session de lecture.

La routine ne reecrit jamais la page : elle lit la version en ligne,
remplace le seul contenu de l'ilot JSON par l'etat fusionne, et republie
sur la meme URL. C'est ce qui garantit que les statuts saisis a la main
survivent a chaque execution.

Deux consequences a connaitre :

- **Ne jamais recreer l'artifact.** Un artifact recree a une URL neuve et
  perd tout l'historique. En cas d'echec de lecture ou de republication, la
  routine doit signaler l'erreur et ne rien faire d'autre.
- Si la page est ouverte pendant que la routine republie, la vue se
  recharge sur la version de la routine. Une modification en cours de
  saisie a cet instant precis peut etre perdue : la routine tournant a 7h,
  le risque est theorique.

## Installation

```bash
python3 -m pip install -r requirements.txt
```

## 1. Credentials France Travail

C'est la seule etape qui demande du temps, environ 15 minutes.

1. Compte sur https://francetravail.io
2. Creer une application dans l'espace developpeur
3. Souscrire a l'API **Offres d'emploi v2**
4. Recuperer client_id et client_secret

Exposer les deux valeurs dans l'environnement du shell qui lance la routine :

```bash
export FT_CLIENT_ID="..."
export FT_CLIENT_SECRET="..."
```

Ne pas les mettre dans `config.yaml` : ce fichier a vocation a etre modifie
souvent et potentiellement versionne.

Details techniques verifies :
- token : `https://entreprise.francetravail.fr/connexion/oauth2/access_token?realm=/partenaire`
- recherche : `https://api.francetravail.io/partenaire/offresdemploi/v2/offres/search`
- scope : `api_offresdemploiv2 o2dsoffre` (le script tente d'abord avec
  `application_{client_id}` en plus, puis se rabat en cas de 400)

Un HTTP 204 signifie zero resultat, pas une erreur. Le script le gere.

## 2. APEC : retiree le 2026-11-30

L'APEC etait collectee via l'endpoint interne de son front
(`POST /cms/webservices/rechercheOffre`), sans API publique. Depuis le
2026-10-23, tout le site est protege par DataDome : 403 et page captcha
jusque sur `robots.txt`. Contourner cette protection est exclu.

Voies legitimes verifiees le 2026-11-30, sans resultat :

- **API officielle APEC** : aucune. L'APEC ne publie aucune API sur
  data.gouv.fr ; sa diffusion vers des tiers passe par l'abonnement ADEP,
  reserve aux recruteurs et editeurs d'ATS qui publient des offres, pas a
  la lecture.
- **API France Travail** : elle relaie les offres de nombreux partenaires
  (Meteojob, Indeed, Directemploi, Ouest-France, PMEJob...), mais aucune
  offre d'origine APEC sur 31 jours de "chef de projet" autour de Nantes.

L'adaptateur a donc ete supprime (il reste dans l'historique git). Une
partie des offres cadres APEC est de toute facon multidiffusee sur
HelloWork ou France Travail. A reevaluer si l'APEC leve DataDome ou ouvre
une API.

## 3. Adaptateur HelloWork

HelloWork n'expose pas d'API publique documentee, mais sa page de
resultats est rendue cote serveur
(Rails/Turbo) : les offres sont directement dans le HTML retourne par
`GET https://www.hellowork.com/fr-fr/emploi/recherche.html?k=...`. Pas
d'endpoint interne a reverse-engineer, mais un parsing HTML (BeautifulSoup)
cible sur des attributs `data-cy` normalement stables (`offerTitle`,
`localisationCard`, `contractCard`...).

Deux points construits par hypothese, a verifier a la premiere execution
reelle :

- **`k_autocomplete` est omis.** Le champ `k` (texte libre) suffit a priori
  a faire la recherche ; `k_autocomplete` semble n'etre qu'un raccourci
  quand l'utilisateur clique une suggestion d'autocompletion. Si une
  recherche remonte 0 resultat de facon suspecte, c'est le premier
  parametre a re-verifier via DevTools.
- **Le parametre `l` (libelle de commune) est cosmetique.** Le vrai filtre
  geographique semble porte par `l_autocomplete` (URI referentiel construit
  a partir de `commune_insee`). `hellowork_lieu_label` dans `config.yaml`
  doit juste rester coherent avec `commune_insee` si tu changes de commune
  cible.

**La description complete n'est pas dans la page de resultats**, seulement
sur la fiche de chaque offre (`hellowork.com/fr-fr/emplois/<id>.html`).
Comme une recherche large peut lister plusieurs centaines d'offres (la
plupart hors sujet), `veille.py` ne va chercher la description que pour
les offres deja retenues par les filtres durs (titre/lieu/salaire, tous
disponibles depuis la liste) — pour limiter le nombre de requetes
supplementaires a ce qui compte vraiment.

La description est lue dans les sections "Les missions du poste" et "Le
profil recherche", ou "Detail du poste" pour les fiches de grands comptes
(Onepoint, CGI, Thales...). Une fiche dont aucune section n'est reconnue
produit un avertissement dans le JSON : c'est le signe qu'HelloWork a
introduit une nouvelle mise en page, a ajouter dans `hw_fetch_detail`.

Contrairement a France Travail, HelloWork n'offre pas de vrai filtre par
anciennete cote source (`d=all` est utilise systematiquement) : c'est
`state/vues.json` qui evite de re-presenter une
offre deja vue d'un jour sur l'autre. **La toute premiere execution va donc
remonter un gros volume d'offres** (tout l'historique disponible sans
filtre de date), qui se tarira des le lendemain.

Premiere execution : lance `python veille.py --source hellowork --verbose`.
En cas d'echec : ouvre une recherche HelloWork
reelle dans un navigateur, verifie via DevTools ou Affichage du code source
ce qui a change, et donne-le moi.

## 4. Routine

Routine Cloud, jours ouvres, 4h00, environnement "Veille Offres d'Emploi"
(credentials France Travail en variables d'environnement). Le champ
Instructions ne contient pas le prompt lui-meme mais une consigne de lire
`PROMPT_ROUTINE.md` dans le depot (texte exact en tete de ce fichier) :
une copie collee avait diverge sans qu'on le voie. Toute modification
committee de `PROMPT_ROUTINE.md` s'applique donc des l'execution suivante.

La routine pousse sur une branche dediee puis fusionne elle-meme la pull
request (voir `PROMPT_ROUTINE.md`, etape 6).

**Executions manquees.** L'historique git montre des trous (aucune
execution entre le 2026-11-20 et le 2026-11-30). La fenetre France Travail
(`anciennete_jours`, 14 jours) est dimensionnee pour les absorber ; au-dela,
les offres publiees pendant le trou sont perdues pour France Travail.
Verifier l'historique des executions de la routine sur claude.ai si un
trou se reproduit.

## 5. Reglage

La grille de `config.yaml` est un point de depart, pas un reglage valide.
Elle produira des faux positifs et des faux negatifs la premiere semaine.

Deux arbitrages a surveiller :

**Le filtre `scrum master` dans `titre_exclu`** ecarte aussi les offres
"Product Owner / Scrum Master", qui sont frequentes en PME et pas toujours
sans interet. Si tu constates des rejets injustifies, retire ce motif et
laisse la penalite de scoring faire le tri.

**Le plancher `salaire_min_annuel: 45000`** ne s'applique qu'aux offres
avec salaire annonce, soit une minorite. Il ne filtrera pas grand-chose.

Methode de calibrage : pendant une semaine, lance aussi
`python veille.py --no-state` en fin de journee et parcours la section
`rejetees` du JSON. Chaque rejet que tu juges injustifie est un motif a
retirer de `titre_exclu`.

## Mise a jour des fichiers locaux

Le depot git est clone dans un dossier separe, non synchronise par
Google Drive : `C:\Users\letra\dev\OFFRES EMPLOI`.

```bash
cd "C:\Users\letra\dev\OFFRES EMPLOI"
git add .
git commit -m "description de ce que vous avez change"
git push
```

Attention : depuis que la routine committe elle-meme `out/` et
`state/vues.json` (voir plus haut), fais un `git pull` avant toute
modification manuelle pour eviter un conflit avec ce que la routine a
pousse ce matin-la.

## Limites connues

- **Couverture.** Avec deux sources seulement (APEC retiree), certaines offres (jobboards
  de niche, sites carriere d'entreprise) restent hors radar.
- **Le dedoublonnage inter-sources** repose sur titre + entreprise
  normalises. Une meme offre publiee sous deux intitules differents passera
  deux fois. Une offre publiee par une ESN sans nom d'entreprise ne se
  dedoublonnera pas correctement.
- **L'extraction de salaire France Travail** est heuristique : elle parse un
  libelle texte libre. Verifier avant de se fier a un chiffre.
- **L'historique 30 jours** empeche de revoir une offre deja presentee, meme
  si elle a ete republiee avec une description enrichie. Supprimer
  `state/vues.json` remet le compteur a zero.
- **Consommation.** Chaque execution de la routine consomme des tokens comme
  une session normale. Lire une trentaine de descriptions completes chaque
  matin n'est pas gratuit.
- **Historique git.** Un commit par jour ouvre, contenant la synthese et
  l'etat de dedoublonnage. Sur plusieurs mois, ca alourdit l'historique du
  depot sans beneficier au code lui-meme — a surveiller, un squash
  periodique des commits de routine reste possible si ca devient genant.