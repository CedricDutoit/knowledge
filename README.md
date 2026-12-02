# Référentiel documentaire DGNSI — conversion Markdown

Corpus : sept PDF fournis, 257 pages. Un fichier Markdown par directive ; index ci-dessous. Aucun texte officiel n’a été mis à jour ou remplacé par une interprétation.

## Documents

| Document | Identifiant | Version | Date | Classification (source) | Statut (source) | Pages |
|---|---|---|---|---|---|---:|
| [Standard d’implémentation des bases de données relationnelles](DSI-03.2-1600-bases-de-donnees-relationnelles.md) | DSI-03.2-1600 | 2.6 | 14.05.2018 | Public | Validé | 15 |
| [Standard de déploiement](DSI-03.2-1601-deploiement.md) | DSI-03.2-1601 | 3.0.1 | 30.11.2022 | Public | Validé | 21 |
| [Standards technologiques](DSI-03.2-1608-standards-technologiques.md) | DSI-03.2-1608 | 6.0 | 03.03.2026 | Public (couverture) / Interne DGNSI (en-tête) | Validé | 140 |
| [Standard développements spécifiques](DSI-03.2-1800-developpements-specifiques.md) | DSI-03.2-1800 | 2.4 | 30.11.2022 | Public | Validé | 34 |
| [Standard échanges et intégration](DSI-03.2-1801-echanges-et-integration.md) | DSI-03.2-1801 | 1.0 | 15.10.2024 | Interne DSI | En rédaction (couverture) / Validé (en-tête) | 18 |
| [Standard d’interface utilisateur](DSI-03.2-1808-interface-utilisateur.md) | DSI-03.2-1808 | 3.4 | 26.09.2025 | Public | Validé | 12 |
| [Usage acceptable des ressources informatiques étatiques](DGNSI-05.2-SX3046-usage-acceptable.md) | DGNSI-05.2-SX3046 | 2.4 | 04.08.2026 | Publique | Validé | 17 |

## Points de vigilance

- DSI-03.2-1608 : classification discordante entre couverture et en-têtes. Vérifier l’autorisation de diffusion avant tout dépôt GitHub.

- DSI-03.2-1801 : statut discordant entre couverture et en-têtes ; vérifier la version officiellement validée.

- DSI-03.2-1800 : le PDF joint est la version 2.4 de 2022. Vérifier si une version plus récente est en vigueur avant usage normatif.

- Les versions et statuts sont ceux des PDF remis, non une vérification de leur validité actuelle.

- Les tableaux complexes restent en blocs de texte à colonnes alignées, pour éviter des associations de cellules inventées. Les césures de mots sont conservées. Les figures et matrices sélectionnées sont jointes comme images de pages ; leur contenu exclusivement graphique n’est pas converti en texte.

- Les en-têtes/pieds de page répétitifs ont été retirés du corps ; les métadonnées de référence et la pagination sont conservées. Conversion automatique à contrôler sur les PDF avant une décision normative.

## Instructions suggérées pour Copilot Space

```text
Réponds exclusivement à partir des documents de ce référentiel.
Pour chaque affirmation normative, cite l’identifiant, la version, la section et la page du PDF.
Distingue exigences, recommandations et exceptions.
Ne déduis pas une obligation d’un exemple. Ne complète pas les lacunes par des connaissances générales.
Signale les contradictions et les versions potentiellement obsolètes.
Si une information n’est pas présente ou si un tableau est ambigu, indique-le et renvoie au PDF officiel.
```
