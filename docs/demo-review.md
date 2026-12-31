# MedDiag IA · Contrôles et limites de la démonstration

[Parcours en images et source clinique](demo-video.md) · [Données de l’essai et empreintes des fichiers](demo-provenance.json) · [Version stable utilisée](https://github.com/gabrielle-caneval/meddiag-ia-portfolio/tree/fafcbd79ec25180d553c8572e664b507e4871a1e)

## Comparaison avec la publication

| Élément | Observation |
| --- | --- |
| Réponse exacte de l’arbitre | Acidocétose diabétique |
| Diagnostic de référence aux urgences | Acidocétose diabétique sans coma |
| Passages cités | 2 et 3, correspondant aux bilans initial et hospitalier |
| Portée de la comparaison | Concordance sur le diagnostic principal uniquement |

La référence est l’[observation de Kellogg et Haenel, *Cureus*, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11186703/), adaptée en français, abrégée et anonymisée sous [licence CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Le récit transmis au modèle s’arrête aux examens initiaux. Il exclut le titre de l’article, la conclusion des auteurs et le traitement. Aucun symptôme proposé automatiquement n’a été ajouté.

Le modèle ne précise pas « sans coma ». La comparaison ne porte ni sur le type de diabète ni sur sa cause. **Ce résultat isolé ne constitue pas une validation clinique.**

## Sélection du cas

Quatre essais ont porté sur deux observations publiées. Les deux premiers, sur une autre observation, n’ont donné aucun diagnostic exploitable. Un premier résumé du cas retenu ne comportait que le bilan des urgences. L’arbitre a alors décrit une hyperglycémie avec acidose métabolique sans nommer précisément la complication. La version filmée reprend les deux bilans dans l’ordre de la publication.

Ces essais ont servi à sélectionner une illustration du parcours. Ils ne permettent de calculer aucun taux de réussite. Le [jeu de huit vignettes synthétiques](../evaluation/README.md) relève d’un protocole distinct.

## Exécution et capture

1. Le pipeline a fonctionné en mode pédagogique avec Qwen 3.5 2B dans LM Studio. Un adaptateur local externe au dépôt a imposé la structure JSON des réponses sans prédéfinir le diagnostic ni les numéros de passage. La configuration standard du dépôt utilise Groq.
2. Huit appels au modèle ont abouti, y compris la génération des questions. Les deux analyses parallèles et l’arbitrage ont employé le même modèle. Leur accord ne constitue pas une vérification indépendante.
3. Les trois réponses brutes de ces dernières étapes ont été comparées aux sorties du serveur. L’arbitre a choisi les passages 2 et 3. Le serveur a retrouvé les deux phrases dans la saisie originale et les a restituées mot pour mot.
4. Lors de la capture, les requêtes de l’interface ont été comparées à celles de l’essai. Les réponses enregistrées aux étapes de génération des questions, d’extraction et d’analyse ont été rejouées sans retouche. Les délais raccourcis et les schémas ajoutés au montage ne permettent pas de mesurer la latence.

## Limites observées

Certaines questions générées sont hors sujet. Le champ structuré de glycémie reste vide malgré les valeurs présentes dans le texte. Une note intermédiaire donne un âge précis alors que le récit indique une tranche d’âge. Les contrôles de citations empêchent de présenter un extrait absent du récit comme une citation exacte. Ils ne vérifient ni la pertinence des passages, ni leur interprétation médicale.

Gabrielle Caneval est l’utilisatrice de démonstration. La transmission du dossier et la relecture en mode médecin sont des états locaux du navigateur, sans contrôle d’accès côté serveur. Aucune revue clinique indépendante n’a eu lieu. Ne saisir aucune donnée personnelle et ne pas exposer l’API avec une clé fournisseur.

## Vérifications techniques

Le mode pédagogique par défaut (`MEDDIAG_EDUCATIONAL_MODE=1`) conserve le texte original, contrôle le schéma de sortie et résout les identifiants de passage. Il n’affiche ni score ni prescription dans le résultat final. Le mode historique (`MEDDIAG_EDUCATIONAL_MODE=0`) comporte encore des scores non calibrés, des suggestions thérapeutiques et des exports non validés.

Après installation des dépendances, lancer les tests depuis la racine du dépôt.

```sh
python3 -m unittest discover -s tests -v
```

Les tests simulent les appels aux modèles et contrôlent le comportement du logiciel. Ils ne reproduisent pas l’essai filmé. Les journaux complets et l’adaptateur restent locaux.

Le [manifeste](demo-provenance.json) contient le texte saisi, la réponse affichée, la référence de comparaison et les empreintes SHA-256. Pour vérifier les fichiers publics sur une copie du dépôt, exécuter depuis sa racine la commande suivante.

```sh
python3 - <<'PY'
from hashlib import sha256
from pathlib import Path
import json

manifest = json.loads(Path("docs/demo-provenance.json").read_text(encoding="utf-8"))
for name, expected in manifest["media"]["files_sha256"].items():
    path = Path("docs/media") / name
    if sha256(path.read_bytes()).hexdigest() != expected:
        raise SystemExit(f"Empreinte différente pour {path}")
    print("OK", path)
PY
```

Les empreintes des trois échanges HTTP servent à comparer les enregistrements locaux. Les données brutes de ces échanges ne sont pas publiées. Les [anciens scripts de capture](../evaluation/README.md#outils-historiques-de-démonstration) ciblent un autre scénario.
