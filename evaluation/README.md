# MedDiag IA · Évaluation sur huit vignettes synthétiques

> La [vidéo du portfolio](../docs/demo-video.md) présente une observation publiée, adaptée et anonymisée. Elle est distincte des huit vignettes et du scénario historique de capture. Sa [revue technique](../docs/demo-review.md) décrit les huit appels à Qwen 3.5 2B et les contrôles réalisés.

## Périmètre

Huit vignettes synthétiques en français, rédigées pour ce test à partir des tableaux généraux décrits par le NHS (liens dans `cases.json`). Les chiffres, examens et formulations sont inventés. Ces cas ne proviennent pas de dossiers patients et n'ont pas été validés par un clinicien. Le jeu favorise des présentations typiques ; il est trop petit et trop simple pour estimer la performance clinique ou la généralisation. Les sources sont des références pédagogiques, pas une validation du benchmark.

Le protocole évalue l'extraction puis le graphe complet. Aucun label attendu n'est transmis aux modèles. Une tentative par vignette, avec les reprises internes du programme conservées. Tous les échecs sont enregistrés. Les modèles effectivement utilisés, leurs paramètres, le commit, le hash des cas, les sorties et les durées sont conservés. Aucun score n'est inventé si les appels ne peuvent pas être exécutés.

## Exécution du protocole synthétique

Configurer `GROQ_API_KEY` dans le fichier `.env` local du projet MedDiag, jamais dans Git ou dans une conversation. Les appels utilisent le quota du compte. Prévoir environ 56 appels pour les huit cas, hors reprises internes. Ne pas relancer en sélectionnant seulement les bons résultats.

```sh
python3 evaluation/run.py --repo /chemin/meddiag --output /chemin/prive/run-01.json --dry-run
python3 evaluation/run.py --repo /chemin/meddiag --output /chemin/prive/run-01.json
```

## Notation à réaliser sur les sorties réelles

Le mode pédagogique renvoie une seule hypothèse. Évaluer le premier rang. L’analyse des trois premières hypothèses concerne uniquement les sorties historiques qui en comportent au moins trois. Accepter un synonyme direct du diagnostic attendu ; ne pas compter un diagnostic plus général comme une correspondance (par exemple « infection urinaire » à la place de « pyélonéphrite »). Pour la méningite, ne pas exiger une étiologie bactérienne ou virale absente du cas. Toute ambiguïté reste signalée, sans modifier les labels après observation des réponses.

Rapporter séparément le nombre de réponses exploitables / 8, concordances au rang 1 / 8, concordances dans les trois premières / 8 si applicable, échecs techniques / 8. Chaque erreur technique reste dans le dénominateur global. Décrire aussi les erreurs de diagnostic, pas seulement les succès. La revue par l'assistant n'est pas une adjudication clinique indépendante. Les traitements, l'urgence, la sécurité et la calibration des scores ne sont pas évalués par ce chiffre.

## Outils historiques de démonstration

Ces scripts restent disponibles pour le scénario fictif initial. Ils ne reproduisent pas la vidéo actuelle.

- `run.py --demo-only` enrichit la première vignette de pneumonie avec des constantes et un examen fictifs. Ce cas guidé reste hors du calcul des performances.
- `check_demo.py` attend une exécution de ce scénario avec sept appels. Son option `--manifest` produit un fichier spécifique à ce format. Conserver cette sortie dans un dossier de travail privé pour préserver le [manifeste de la vidéo publiée](../docs/demo-provenance.json).
- `record-demo.cjs` utilise Playwright et la variable `EVAL_RUN` pour rejouer le cas `case-01` à partir d’une exécution enregistrée. Le script distinct `scripts/record-demo.cjs` à la racine du dépôt simule les réponses de l’API.

Les journaux, les clés d’accès et les enregistrements de travail restent locaux.
