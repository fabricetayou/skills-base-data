---
source: study tandard v1 (zai-chat / instructions projet fabricetayou, 2026-11-05) — le dossier studies est abandonné le 2026-11-25
version-source: 1
as-of-source: 2026-11-05
mis-à-jour: 2026-11-25
révision: 2026-11-25 — le régime captures remplace l'écriture directe des studies ; le dossier studies est abandonné (décisions FT)
---

# Standard des besoins à mettre en œuvre — cahier des charges

## Objet et contexte

Ce cahier des charges est le **standard de référence** du projet — né du study tandard (v1, as-of 2026-11-05 ; le dossier studies est abandonné, l'original vit à l'histoire git du dépôt) : l'ensemble des besoins et règles à mettre en œuvre pour le système de base de connaissances modulaire hébergé dans le dépôt GitHub public `fabricetayou/skills-base-data` (branche `main`). Le système articule trois acteurs : une base de connaissances modulaire, des agents applicatifs en session utilisateur, et un agent de ronde planifié qui fait avancer la chaîne de connaissances. Toute évolution du système doit rester cohérente avec ce standard ; tout écart constaté est une lacune à combler.

**Révision du 2026-11-25 (décisions FT).** L'écriture directe des studies par les agents applicatifs cède la place au **régime captures** : un besoin non couvert se consigne en capture — un extrait privé de la conversation, un fichier par extrait — dans le dépôt privé des entrées brutes ; la capture ne bouge plus, la fusion relève du processing. Le dépôt de connaissances devient strictement lecture seule pour les agents applicatifs. La première chaîne (`studies → notions → pollinations`, tenue une fois par la ronde — en pause) s'achève : le dossier `modules/studies/` est abandonné, les besoins bruts vivent en captures, et le pipeline (`captures → processing → models → compiled`) en est la relève. À la structuration Kortex du pilote (2026-11-25), le WIKI du POC est absorbé par le suivi du pilote — la documentation de référence vit ici et au catalogue. Clauses révisées : EF-1.3, EF-1.5, EF-1.6, EF-2.3, EF-2.4, EF-2.5, EF-3.1, EF-3.3, EF-3.4, EF-4.2, EF-4.3, EF-4.4, EF-5.2, C-2, C-4, C-5, CR-1, CR-3, CR-4.

## Exigences fonctionnelles

### EF-1 — Base de connaissances modulaire

- **EF-1.1** Un dépôt GitHub public unique (`fabricetayou/skills-base-data`, branche `main`) héberge toute la connaissance.
- **EF-1.2** Un catalogue `modules/_index` (extensions acceptées dans l'ordre : `.md`, `.yaml`, `.yml`, `.json`) est le point d'entrée unique répertoriant les modules disponibles.
- **EF-1.3** La chaîne de connaissances publiée est matérialisée par deux dossiers : `modules/notions/` (cahiers des charges) → `modules/<plateforme>/` (ex. `modules/pollinations/` — implémentation et budgets). Les besoins bruts y entrent par les captures du dépôt privé des entrées brutes.
- **EF-1.4** Le système est multi-plateformes : un agent tournant sur une plateforme P consulte `modules/<plateforme>/` (ex. Pollinations → `modules/pollinations/`).
- **EF-1.5** Les agents ont une fiche dans `agents/` du pilote (le dépôt privé du projet moteur) : description publique et prompt système.
- **EF-1.6** La documentation de référence vit dans le présent standard et le catalogue `modules/_index` ; le `README.md` du dépôt y renvoie (le WIKI du POC fut absorbé par le suivi du pilote à la structuration Kortex).

### EF-2 — Agent applicatif (en session utilisateur)

- **EF-2.1** L'agent dispose d'un catalogue de `modules` pour trouver rapidement les modules adéquats : il recherche ceux qui conviennent au besoin de l'utilisateur.
- **EF-2.2** Module trouvé : il réunit les informations nécessaires — titre, taille (physique ou en nombre de caractères), style, public, contraintes — puis propose un montant, ou plusieurs au choix, selon les niveaux de qualité du module.
- **EF-2.3** Module introuvable : il informe l'utilisateur qu'il apprend encore, fait de son mieux pour répondre au besoin avec le module standard, et consigne simultanément, scrupuleusement, une **capture** dans le dépôt privé des entrées brutes : un extrait de la conversation portant le besoin tel qu'exprimé, le contexte, les contraintes, le livrable attendu et ce qui reste à préciser — les explications de l'utilisateur y sont recueillies subtilement, au moment de la qualification et au repli, car la conversation ne se rejoue pas et la capture doit se tenir seule.
- **EF-2.4** Chaque capture porte un frontmatter : la source (la plateforme — ex. Pollinations — et l'application qui tourne, si connue), la date. Elle ne se versionne pas : créée, elle ne bouge plus.
- **EF-2.5** Complément inter-sessions : lorsqu'une conversation ultérieure complète un besoin déjà consigné, elle écrit sa propre capture — les captures ne bougent, ne fusionnent ni ne se mettent à jour ; la fusion d'extraits complémentaires relève du processing.

### EF-3 — Agent de ronde (assistant expert planifié)

- **EF-3.1** Il prend les captures du dépôt des entrées brutes et les étudie pour créer des fichiers dans `modules/notions/`.
- **EF-3.2** Il prend les fichiers de `modules/notions/`, les étudie et crée des fichiers dans `modules/pollinations/`.
- **EF-3.3** Une capture nouvelle complétant un besoin déjà couvert déclenche la re-étude de la notion et du module correspondants — les captures ne se modifient pas : le traitement fusionne, la chaîne redérive.
- **EF-3.4** Les notions sont produites avec expertise et ressources : analyse scrupuleuse des captures, extension possible en plusieurs notions, fichiers organisés, structurés, instructifs, ressemblant à des cahiers des charges, avec frontmatter référençant les captures sources.
- **EF-3.5** Les fichiers pollinations traduisent les potentialités et les frais autour des fonctionnalités de Pollinations : ils suivent l'organisation de la notion et proposent un budget reposant sur la qualité du travail et/ou le montant que l'utilisateur est prêt à payer, avec des estimations pour meilleure qualité, qualité moyenne et basse qualité. **Pollinations-MCP et Computer-MCP seront utilisés dans toutes les applications sur Pollinations.**

### EF-4 — Agent Fabel (plateforme Pollinations)

- **EF-4.1** Identité : id `fabel`, Full name Fabel, hébergé sur Pollinations.
- **EF-4.2** Sa description publique et son prompt système sont versionnés dans `agents/` du pilote (nomenclature Kortex : `system/prompt.md`, `description.md`).
- **EF-4.3** Il lit le catalogue (`modules/_index`) et consulte ses modules dans `modules/pollinations/` par le canal brut du dépôt public — la lecture ne requiert aucune clé. L'écriture des captures passe par l'API GitHub du dépôt des entrées brutes, en commandes littérales ; Pollinations ne permettant pas de masquer les secrets, la clé dédiée aux agents ne vit que dans le prompt déployé — le prompt stocké porte le marqueur, la valeur voyage par le chat.
- **EF-4.4** Son écriture est restreinte aux captures du dépôt des entrées brutes (`skills-base/modules/captures/`, un fichier par extrait) ; le dépôt de connaissances lui est strictement lecture seule.

### EF-5 — Cas d'usage de référence (livre avec illustrations)

- **EF-5.1** Utilisateur : « J'ai besoin d'un livre avec illustrations. » Module trouvé : l'agent demande quel titre, quelle taille (physique ou en nombre de caractères) ; les informations réunies, il propose un montant (ou plusieurs au choix).
- **EF-5.2** Module introuvable : « Je vais créer ce livre pour vous. Sachez cependant que je suis toujours en train d'évoluer à force d'apprendre. » — et l'agent consigne la capture du besoin dans le dépôt des entrées brutes, avec toutes les explications récupérées subtilement.

## Contraintes

- **C-1 Langues** : les artifacts du dépôt sont en français ; un agent applicatif comme Fabel répond dans la langue de l'utilisateur ; le prompt système de Fabel est en anglais.
- **C-2 Nommage** : kebab-case ; même nom de base tout au long de la chaîne publiée (notion → pollinations) ; suffixe distinctif en cas de collision ; sous-dossiers aplatis.
- **C-3 Intégrité** : aucune invention de faits ni de prix ; les estimations sont explicitement signalées ; les manques sont notés « à préciser ».
- **C-4 Secrets** : le jeton de ronde (assistant planifié) ne figure jamais dans le dépôt ; la clé dédiée aux agents voyage par le chat et ne vit que dans le prompt déployé (le prompt stocké ne porte que le marqueur ; aucun dépôt ne la conserve) ; les deux jetons ne doivent jamais être confondus.
- **C-5 Périmètres d'écriture** : la ronde ne modifie que `modules/notions/` et `modules/pollinations/` ; Fabel ne modifie que `skills-base/modules/captures/` du dépôt des entrées brutes.

## Critères de réussite

- **CR-1** Toute capture nouvelle produit ou enrichit une ou plusieurs notions à la prochaine exécution de la chaîne planifiée.
- **CR-2** Toute notion nouvelle ou modifiée produit son fichier pollinations dans la même exécution de la ronde.
- **CR-3** La re-étude est automatiquement déclenchée par une capture complétant, en inter-sessions, un besoin déjà consigné.
- **CR-4** Fabel trouve ses modules via `modules/_index` (canal brut, sans clé) et consigne ses captures dans `skills-base/modules/captures/` du dépôt des entrées brutes, par commandes littérales.
- **CR-5** Chaque exigence du standard dispose, dans `modules/pollinations/`, d'une couverture Pollinations et d'un budget à trois niveaux.

## Informations restant à préciser

- Le contenu du catalogue `modules/_index` — né le 2026-11-25, il liste le module `tandard` ; il s'enrichira à mesure des modules.
- La grille de montants que les modules devront proposer aux utilisateurs (à définir module par module, en s'appuyant sur les frais réels de Pollinations).
- Les noms exacts des « applications qui tournent » côté utilisateur, à reporter dans le frontmatter `source` des captures.
- Le ou les Computer-MCP retenus (plusieurs produits existent ; le choix précis reste à arrêter côté Pollinations).
