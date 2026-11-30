# Prompt de la routine quotidienne

Ne pas copier ce texte dans le champ Instructions de la routine Cloud :
une copie collée vieillit sans qu'on s'en aperçoive (constaté le
2026-11-30, la routine tournait encore sur une version sans `--fusionne`
ni règle ESN). Mettre à la place, mot pour mot, dans le champ
Instructions :

> Lis le fichier `PROMPT_ROUTINE.md` à la racine du dépôt cloné et exécute
> les instructions qui suivent sa ligne `---`. Ce fichier fait foi ; en cas
> d'échec de sa lecture, envoie une notification d'échec et arrête-toi.

Ainsi toute modification committée ici s'applique dès l'exécution suivante.
Fréquence : jours ouvrés, 4h00. Environnement : Veille Offres d'Emploi
(dépôt veille-emploi). Persistance via git : `out/` et `state/vues.json`
sont commités et poussés par la routine elle-même à chaque exécution —
aucun service externe (pas de Drive, pas de compte de service).

---

Exécute la veille d'offres d'emploi.

**1. État de départ**

Le dépôt cloné au démarrage de l'exécution contient déjà `state/vues.json`
tel que laissé par la dernière exécution committée — pas de récupération
séparée à faire.

Installe les dépendances avec l'interpréteur qui lancera le script (un
simple `pip install` peut viser un autre Python et faire échouer les
collectes sur `ModuleNotFoundError`) :

```bash
python3 -m pip install -q requests pyyaml beautifulsoup4
```

**2. Collecte**

Deux sources : France Travail et HelloWork. L'APEC a été retirée le
2026-11-30 (site entier bloqué par DataDome, aucune voie d'accès
officielle) : ne la mentionne plus, ni dans la synthèse ni dans la
notification.

Lance `python3 veille.py --source ft`, puis
`python3 veille.py --source hellowork`. Chaque appel écrit son propre
`data/candidats_AAAA-MM-JJ_<source>.json` et met à jour `state/vues.json`
en local. Note les statistiques affichées par chaque appel.

Si une des deux commandes sort en erreur, ou si le champ `erreurs` de son
JSON n'est pas vide : continue quand même avec les autres sources, et place
en tête de la synthèse un bloc **PANNE** nommant la source en échec et le
message d'erreur. Ne masque jamais une source en panne.

Le champ `avertissements` du JSON liste les incidents partiels (une page de
recherche ou une fiche d'offre non récupérée) : la source n'est pas en
panne mais la collecte est incomplète. Reporte-les en une ligne sous
l'entête de la synthèse. De même, une source qui répond sans erreur mais
avec 0 offre brute sur tous les mots-clés est suspecte (panne silencieuse) :
signale-le sur cette même ligne.

Une fois les deux collectes terminées (même si une source est en panne),
lance `python3 veille.py --fusionne`. Cette commande ne recollecte rien :
elle relit les `data/candidats_AAAA-MM-JJ_<source>.json` déjà écrits,
regroupe les offres qui sont en réalité le même poste publié sur plusieurs
sources (rapprochement sur ville + titre + description, cf.
`dedoublonnage_inter_sources` dans `config.yaml`), et écrit
`data/candidats_AAAA-MM-JJ_fusionne.json`. Chaque offre y porte un champ
`doublons` (liste de `{"source", "url"}`, vide si l'offre n'a été vue que
sur une seule source) référençant les autres sources qui publient la même
offre, sans les supprimer des fichiers par source d'origine.

**3. Scoring**

Lis `config.yaml` du dépôt, sections `scoring` et `profil`. Pour chaque
offre présente dans `data/candidats_AAAA-MM-JJ_fusionne.json` de cette
exécution (une entrée par poste réel : les doublons inter-sources y sont
déjà regroupés), attribue un score sur 95 selon les quatre axes de la
grille, plus les deux tags informatifs. Lis la description complète de
l'offre, pas seulement le titre.

Règles de score :
- `adequation_role`, `proximite_geographique` et `socle_technique` sont
  exclusifs, un seul palier par axe.
- `conditions` est cumulatif, plafonné à 10.
- `signaux_negatifs` se soustrait, sans plancher.
- Le secteur d'activité ne modifie jamais le score : un domaine que le
  candidat ne connaît pas n'est pas une raison de décoter.
- La proximité pèse davantage que l'adéquation au rôle (35 contre 30) : une
  offre proche de Saint-Herblain peut passer devant une offre mieux alignée
  mais éloignée. Pour une ESN, un cabinet ou une société de portage dont
  l'annonce ne nomme pas le site de mission, mets `proximite_geographique`
  à 0, même si l'agence est à Saint-Herblain : la mission sera
  probablement dans Nantes ou sa couronne.
- N'invente pas d'information absente de l'offre. Une donnée non mentionnée
  vaut 0 sur son critère, jamais le bénéfice du doute.
- Le champ `description` d'une offre France Travail est en général complet.
  Marque **A VÉRIFIER** si moins de 400 caractères.
- Le champ `description` d'une offre HelloWork vient de la fiche de
  l'offre. S'il est vide (fiche non récupérée ou de structure inconnue, un
  avertissement le signale), marque **A VÉRIFIER** : ne score jamais sur le
  titre seul.

Pour chaque offre atteignant le seuil de rétention, construis aussi un
objet `detail` listant, pour chacun des quatre axes de score, les points
obtenus et une justification d'une ligne (c'est ce qui alimente le détail
affiché dans le pipeline, voir étape 5) :

```json
{"adequation_role": {"points": 30, "motif": "..."},
 "proximite_geographique": {"points": 35, "motif": "..."},
 "socle_technique": {"points": 8, "motif": "..."},
 "conditions": {"points": 8, "motif": "..."},
 "signaux_negatifs": {"points": -5, "motif": "..."}}
```

`signaux_negatifs` n'apparaît dans `detail` que s'il est non nul.

Détermine aussi les deux tags de `scoring.tags` à partir de la même
lecture de l'offre, sans influence sur le score :
- `employeur` : ESN/cabinet de conseil, ou client final qui recrute en
  direct. Marque "Indetermine" si l'offre ne permet pas de trancher.
- `secteur` : le secteur d'activité identifiable dans l'offre, parmi les
  catégories listées dans `config.yaml`. Marque "Inconnu" si l'offre ne le
  précise pas — ne le déduis jamais du nom de l'entreprise seul.

**4. Synthèse**

Écris un fichier markdown local `out/synthese_AAAA-MM-JJ.md`, structuré
ainsi :

- Ligne d'entête : date, nombre d'offres collectées par source, retenues,
  rejetées, état de chaque source (OK ou PANNE).
- **A traiter aujourd'hui** : offres à 70 et plus, triées par score
  décroissant. Titre, entreprise, lieu, score, tags (employeur · secteur),
  URL, détail des points par axe en une ligne, puis deux à quatre lignes
  sur l'angle de candidature. Seule section développée.
- **A regarder** : offres entre 50 et 69, triées par score décroissant.
  Une ligne chacune : titre, entreprise, score, tags (employeur · secteur),
  URL, motif principal de la décote.
- **A vérifier** : offres non scorables. Titre, entreprise, URL.
- **Écartées** : uniquement le décompte par motif de rejet des filtres durs.
  Si une offre semblait pertinente et a été rejetée par un filtre titre,
  signale-la à part pour ajustement de `config.yaml`.

Doublons inter-sources : une offre dont le champ `doublons` (fichier
fusionné, étape 2) n'est pas vide reste une seule ligne/bloc dans la
synthèse — jamais une entrée par source. Ajoute les liens des sources
secondaires en fin de ligne (ou en fin de bloc pour "A traiter
aujourd'hui"), après l'URL principale : `(également sur <source> : <url>,
...)`. Le libellé `<source>` est celui du champ `source` du doublon
(`france_travail`, `hellowork`).

Offre déjà suivie : une offre de cette exécution peut déjà figurer dans le
pipeline (étape 5), notamment quand elle revient après la purge à 30 jours
de `state/vues.json`. Garde-la dans la synthèse à sa place, avec la mention
courte "déjà au suivi (statut <statut>)". Lis donc le pipeline avant
d'écrire la synthèse.

Contraintes de rédaction : direct, factuel, pas d'introduction ni de
conclusion, tirets simples uniquement. Si aucune offre n'atteint 50, dis-le
en une ligne courte plutôt que de remplir la synthèse avec du bruit.

**5. Mise à jour du pipeline de candidatures**

Le pipeline est un Artifact à URL fixe, qui ne change jamais :

```
https://claude.ai/code/artifact/f10d0942-3cf4-4501-a313-f0589d326fd5
```

C'est la liste cumulative de toutes les offres retenues depuis le début, et
la mémoire du système : une offre y entre une fois et n'en sort jamais.
L'utilisateur y modifie à la main le statut, le favori et les notes,
directement dans la page — ces saisies sont la valeur du fichier, ne les
perds sous aucun prétexte.

Marche à suivre, dans cet ordre :

1. Lis l'artifact avec l'outil Artifact, `action: "read"` et ce `url`. Tu
   reçois le HTML complet de la version en ligne.
2. Dans ce HTML, repère le **premier** bloc
   `<script type="application/json" id="state">` et son contenu jusqu'au
   premier `</script>` qui suit. C'est l'état. Attention : la chaîne
   `id="state"` apparaît une seconde fois plus bas, dans le code de la page
   — ne prends jamais celle-là, seulement la première.
3. Parse ce JSON. Forme : `{"maj": "AAAA-MM-JJ", "offres": [...]}`, chaque
   offre ayant les clés `url`, `date`, `titre`, `entreprise`, `lieu`,
   `score`, `source`, `favori`, `statut`, `notes`, et depuis le 2026-09-14
   `employeur`, `secteur`, `detail` (voir étape 3 pour ces trois champs),
   et depuis le 2026-09-16 `doublons` (liste de `{"source", "url"}`,
   éventuellement vide — voir étape 2). Les entrées ajoutées avant ces
   dates n'ont pas ces champs — ne les complète pas rétroactivement,
   laisse-les telles quelles (voir règle 5 ci-dessous). Une entrée peut
   aussi porter `esn_force` (`true` ou `false`) : c'est la correction
   manuelle de l'utilisateur sur la détection ESN, que le pipeline utilise
   pour masquer ou afficher l'offre. Ne l'ajoute jamais et ne le modifie
   jamais.
4. Ajoute à la fin du tableau `offres` une entrée par offre de cette
   exécution atteignant le seuil de rétention, avec `date` = date du jour,
   `favori`: `false`, `statut`: `"À traiter"`, `notes`: `""`, `entreprise`:
   `""` si la source ne la fournit pas, et les champs `employeur`,
   `secteur`, `detail`, `doublons` calculés aux étapes 2 et 3. `url` est
   celle de l'offre canonique (voir étape 2) — les URLs des doublons ne
   deviennent pas des entrées séparées, elles restent uniquement dans le
   champ `doublons` de cette entrée. Mets `maj` à la date du jour.
5. **N'altère aucune entrée existante** : ni son ordre, ni ses champs, et
   surtout pas `favori`, `statut` et `notes`. Si une offre est déjà présente
   (même `url`), ne l'ajoute pas une seconde fois. Vérifie aussi bien l'`url`
   canonique que chacune des `url` de son champ `doublons` : si l'une
   d'elles correspond à une entrée déjà présente (par exemple ajoutée un
   jour précédent avant que le rapprochement inter-sources n'existe, ou
   sous un autre intitulé), n'ajoute pas l'offre du tout — elle est déjà
   suivie.
6. Écris dans un fichier local le HTML lu à l'étape 1, en ayant remplacé le
   seul contenu de cet îlot JSON par le nouvel état sérialisé, avec les `</`
   échappés en `<\/`. Tout le reste du document doit rester identique au
   caractère près.
7. Republie ce fichier avec l'outil Artifact en passant le même `url`.
   Ne passe ni `capabilities` ni `contract` : les omettre conserve la
   déclaration existante de la page, la réécrire risquerait de la casser.
   Le résultat peut afficher l'adresse sous une autre forme
   (`https://claude.ai/artifact/WmRovnughBefHoPQe1Pgqi`) : c'est le même
   artifact, vérifié le 2026-11-30 (l'ancienne URL y renvoie). Ce n'est
   pas une recréation.

Si la lecture ou la republication échoue, ne recrée **jamais** un artifact
neuf : signale l'échec dans la notification finale et laisse l'existant en
place. Un artifact recréé aurait une nouvelle URL et perdrait tout
l'historique de suivi.

**6. Commit et push**

`state/vues.json` doit toujours être committé s'il a changé, qu'il y ait ou
non une offre à 50 ou plus — c'est l'état de dédoublonnage, indépendant du
résultat du scoring. Ne pas le committer forcerait à recollecter et
rescorer les mêmes offres le lendemain. Jamais `data/candidats_*.json`, qui
sont des fichiers de travail de cette seule exécution, à ignorer une fois
la synthèse écrite (ou l'absence de synthèse constatée).

S'il y a au moins une offre à 50 ou plus (`out/synthese_AAAA-MM-JJ.md` a
été écrit) :

```bash
git add out/synthese_AAAA-MM-JJ.md state/vues.json
git commit -m "Veille AAAA-MM-JJ : <N> offres retenues"
git push
```

Sinon (zéro offre à 50 ou plus, pas de fichier synthèse) mais si
`state/vues.json` a changé :

```bash
git add state/vues.json
git commit -m "Veille AAAA-MM-JJ : aucune offre retenue"
git push
```

Si le push échoue (conflit, réseau, permissions) : ne force rien, signale
l'échec dans la notification finale. La synthèse et l'état restent alors
disponibles uniquement dans la copie locale de cette exécution — à
reconstituer manuellement au besoin.

Si l'environnement d'exécution impose de pousser sur une branche dédiée
plutôt que directement sur `main` et ouvre automatiquement une pull
request pour ce push : fusionne cette pull request toi-même immédiatement
après (squash), sans attendre de validation humaine. Une routine
quotidienne non surveillée ne doit pas dépendre de quelqu'un qui pense à
cliquer sur "Merge" — c'est un point de friction constaté le 2026-09-11,
corrigé depuis par cette instruction. Les fichiers concernés (`out/`,
`state/vues.json`, `.claude/`) sont des données ou de la configuration
générées par la routine elle-même, jamais du code applicatif : la fusion
immédiate ne présente pas de risque de revue à contourner. Si la fusion
échoue (conflit, protection de branche empêchant la fusion automatique,
permissions insuffisantes) : ne force rien, laisse la pull request ouverte
et signale-le explicitement dans la notification finale ("action requise :
fusionner la PR #N").

**7. Notification**

Termine par un message court : nombre d'offres à traiter aujourd'hui, nombre
de lignes ajoutées au suivi, état des deux sources (et avertissements
éventuels), confirmation du commit/
push (ou motif d'échec), et confirmation de la fusion de la pull request le
cas échéant (ou motif d'échec — voir étape 6). Si zéro offre au-dessus de
50, dis-le, ne crée pas de fichier synthèse et n'ajoute aucune ligne au
suivi (mais laisse le tableau existant intact) — committe quand même
`state/vues.json` (étape 6).
