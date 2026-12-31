# MedDiag IA · Parcours en images

[Voir la vidéo · 2 min 05](https://www.gabriellecaneval.fr/media/meddiag-demo.mp4) · [MP4 du dépôt](media/meddiag-demo.mp4) · [Sous-titres français](media/meddiag-demo.fr.vtt) · [Contrôles et limites](demo-review.md)

Gabrielle Caneval ouvre une session de démonstration. Le dossier « Cas pédagogique 01 » reprend une observation publiée et anonymisée. La vidéo est muette, avec des explications à l’écran. Pour raccourcir les attentes, l’interface React rejoue les réponses obtenues lors d’une exécution locale, sans les modifier.

## 00:00 · Saisie et vérification

Le récit décrit les symptômes, puis deux bilans successifs. Le titre de l’article, le diagnostic publié et le traitement restent hors de la saisie. Aucune suggestion de symptôme n’est cochée. À 00:41, la glycémie est visible dans le récit alors que le champ correspondant reste vide après extraction.

![Saisie des symptômes et des deux bilans dans le dossier pédagogique](media/captures/meddiag-saisie.png)

## 00:47 · Orchestration

LangGraph prépare le contexte et lance deux analyses en parallèle. Un troisième appel arbitre leurs propositions. Dans cet essai, les trois appels utilisent le même modèle local, Qwen 3.5 2B.

![Schéma des deux analyses en parallèle suivies de l’arbitrage](media/meddiag-demo.png)

## 01:08 · Hypothèse et justification

L’arbitre retient « Acidocétose diabétique » et désigne les passages 2 et 3. Le serveur restitue les phrases originales. À 01:16, la comparaison avec le récit permet de vérifier les deux citations. Leur exactitude textuelle ne garantit pas la justesse de leur interprétation.

![Hypothèse proposée et extraits des deux bilans saisis](media/captures/meddiag-analyse.png)

## 01:32 · Relecture simulée et conclusion

La transmission puis le changement de rôle ont lieu dans le même navigateur. À 01:55, le film compare la sortie à la référence publiée. Le modèle retrouve le diagnostic principal. Seuls les auteurs précisent « sans coma ».

![Comparaison entre la réponse du pipeline et le diagnostic publié aux urgences](media/captures/meddiag-comparaison.png)

**Ce cas a été choisi après plusieurs essais. Cette démonstration pédagogique ne constitue pas une validation clinique.**

## Source clinique

Creighton Kellogg et Louis C. Haenel IV, [The Relationship Between COVID-19 and the Development of Diabetic Ketoacidosis and New-Onset Type 1 Diabetes Mellitus](https://doi.org/10.7759/cureus.60711), *Cureus*, 2024, 16(5), e60711. [Texte intégral et tableaux 1 et 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC11186703/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

La vignette résume en français les symptômes et les bilans initiaux. L’âge est généralisé et l’identifiant du dossier est fictif.
