# MedDiag IA

Prototype pédagogique de Gabrielle Caneval. À partir d’une anamnèse, MedDiag IA propose une hypothèse et affiche les passages du récit sur lesquels elle s’appuie. L’interface Next.js/React communique avec une API FastAPI qui orchestre les appels aux modèles avec LangGraph.

## Démonstration vidéo

[![Voir la démonstration de MedDiag IA, de l’anamnèse à l’arbitrage des deux analyses](docs/media/meddiag-demo.png)](https://www.gabriellecaneval.fr/media/meddiag-demo.mp4)

[**Voir la vidéo · 2 min 05**](https://www.gabriellecaneval.fr/media/meddiag-demo.mp4) · [MP4 dans le dépôt](docs/media/meddiag-demo.mp4) · [Sous-titres français](docs/media/meddiag-demo.fr.vtt) · [Parcours en images](docs/demo-video.md) · [Portfolio](https://www.gabriellecaneval.fr/#meddiag)

Gabrielle Caneval saisit les symptômes et les deux premiers bilans d’un patient sous identifiant fictif. Le diagnostic de référence et le titre de l’article sont absents de la saisie. La vidéo suit l’extraction des données, les deux analyses en parallèle, l’arbitrage et la vérification des citations. Elle se termine par une relecture simulée et une comparaison avec la publication.

### Résultat observé

L’arbitre a proposé **« Acidocétose diabétique »**. Le diagnostic principal concorde avec celui retenu aux urgences. Les auteurs précisent « sans coma », une distinction que le modèle ne fait pas.

Les deux passages cités reproduisent les bilans saisis. Celui des urgences mentionne notamment une glycémie de 380 mg/dL, des corps cétoniques sanguins positifs et un pH veineux de 7,2. La glycémie reste pourtant absente du champ structuré après extraction.

> **Démonstration pédagogique sans validation clinique.** Ce cas a été sélectionné après plusieurs essais. La concordance observée sur ce seul cas ne permet pas de mesurer la précision diagnostique du système.

### Source du cas

Creighton Kellogg et Louis C. Haenel IV, [The Relationship Between COVID-19 and the Development of Diabetic Ketoacidosis and New-Onset Type 1 Diabetes Mellitus](https://doi.org/10.7759/cureus.60711), *Cureus*, 2024, 16(5), e60711. [Texte intégral et tableaux 1 et 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC11186703/) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/38903308/) · [Licence CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

La vignette est une adaptation française abrégée et anonymisée de l’observation publiée. L’âge est présenté par tranche et le récit s’arrête aux bilans initiaux, avant le traitement.

### Conditions de l’essai

La [version stable du pipeline](https://github.com/gabrielle-caneval/meddiag-ia-portfolio/tree/fafcbd79ec25180d553c8572e664b507e4871a1e) a été utilisée avec Qwen 3.5 2B dans LM Studio via un adaptateur local. Les deux analyses et l’arbitrage utilisent le même modèle. L’adaptateur impose le format JSON et laisse le choix du diagnostic au modèle. Pour raccourcir les attentes, l’interface rejoue les réponses enregistrées lors de l’essai, sans modification.

## Fonctionnement

1. Saisie d’une vignette pédagogique et structuration de l’entrée.
2. Préparation du contexte et analyse préliminaire de ses limites.
3. Deux appels LLM en parallèle, suivis d’un troisième appel d’arbitrage.
4. Affichage pédagogique des hypothèses, citations vérifiées et relecture simulée.

Le parcours pédagogique est activé par défaut. [Contrôles et limites de la démonstration](docs/demo-review.md) · [Saisie, résultat et empreintes des fichiers](docs/demo-provenance.json).

Le changement de rôle et la relecture sont simulés dans le navigateur, sans authentification ni contrôle des autorisations côté serveur. Le résultat pédagogique ne présente aucun score ni prescription.

## Lancement local

La configuration par défaut utilise Groq. L’adaptateur local de la vidéo est externe au dépôt. Python 3.10+ et Node.js 20.9+ sont requis.

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Renseigner sa propre clé GROQ_API_KEY dans .env
uvicorn main:app --reload --port 8000
```

Lancer ensuite le frontend dans un second terminal.

```sh
cd frontend
npm ci
cp .env.example .env.local
npm run dev
```

Ouvrir [l’interface](http://localhost:3000) ou [la documentation de l’API](http://localhost:8000/docs). Les appels nécessitent une clé Groq valide et des modèles accessibles sur le compte utilisé. Ils peuvent consommer le quota de ce compte.

## Périmètre et limites

- Utiliser uniquement des cas fictifs ou des vignettes publiées et anonymisées dont la réutilisation est autorisée. Ne saisir aucune donnée personnelle.
- Aucun usage clinique, aucune garantie diagnostique ou conformité HDS revendiqués.
- Par défaut, l’application envoie les entrées aux modèles externes de Groq. Elle ne contient pas de mécanisme de pseudonymisation ni de journal d’audit.
- Le serveur n’impose aucune validation humaine. Ne pas exposer publiquement le prototype avec une clé API.
- La lecture vocale et la caméra dépendent des permissions et capacités du navigateur. L’analyse d’images nécessite un modèle compatible configuré avec `MEDDIAG_VISION_MODEL`. Elle est désactivée par défaut. Les PDF ne sont pas convertis en images.
- Les exports sont des sorties de démonstration, pas des documents médicaux officiels.
- Aucun modèle n’est entraîné dans ce dépôt. La disponibilité des identifiants de modèles doit être vérifiée auprès du fournisseur.

## Vérification technique

`python -m unittest discover -s tests -v` contrôle le contexte LangGraph, la conservation de la source originale, le rejet des citations inventées, des champs supplémentaires et des arbitrages invalides, avec appels LLM simulés. Le frontend a été compilé avec `npm run build`. Aucun diagnostic réel n’a été validé.

## Droits

Code consultable, tous droits réservés. Voir [LICENSE](LICENSE). La licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) indiquée ci-dessus concerne l’observation clinique publiée.
