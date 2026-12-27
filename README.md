# EscapeGo – présentation du projet

EscapeGo est une plateforme B2B d'analyse des routes aériennes, en ligne sur [escapego.tech](https://escapego.tech).

## EscapeGo en bref

Pour étudier une route aérienne, un professionnel doit réunir des informations dispersées, et les outils spécialisés
coûtent cher aux petits acteurs. EscapeGo réunit ces informations dans une lecture unique, comparable d'une route à
l'autre : comme un GPS, il montre le terrain, et la décision reste à l'utilisateur. Il compte trois modules :
AeroMarket, le catalogue des routes d'un aéroport ; AeroDiscovery, le suivi d'une route dans le temps ; AeroAudit,
l'analyse approfondie et la comparaison de routes. Il couvre 128 aéroports (Europe, Maghreb, Égypte, Méditerranée
orientale et Golfe), mis à jour deux fois par jour.

## Mon rôle

J'ai piloté le projet de bout en bout, en maîtrise d'ouvrage : de l'étude de marché à la mise en ligne, en avril 2026,
puis dans son contrôle et son amélioration. La décision finale me revient toujours.

- **Étude de marché** : le besoin, et les utilisateurs visés (petites compagnies, petits et moyens aéroports, assureurs).
- **Expression des besoins** : 19 besoins numérotés, chacun avec sa priorité.
- **Règles de gestion** : des règles écrites et vérifiables, appuyées sur des publications d'économie du transport aérien.
- **Pilotage des assistants IA** : une consigne écrite pour chaque tâche (le besoin, ce qui doit changer, ce qui ne doit
  surtout pas changer, les tests exigés), et chaque plan critiqué par une seconde IA avant ma décision.
- **Contrôle des données** : je compare régulièrement ce qu'affiche EscapeGo à d'autres sources.
- **Recette** : un scénario de test par critère, et la trace de chaque décision.

## Les documents

| Document | Ce qu'il contient | À quoi il sert en MOA |
| --- | --- | --- |
| [Cahier des charges](CAHIER_DES_CHARGES.md) | Le contexte, les objectifs, les utilisateurs, le périmètre, 19 besoins (BES), les contraintes, les risques, la conduite des changements et 7 critères de réussite (CS). | Exprimer le besoin et cadrer le projet : ce qu'on fait, pour qui, et comment on saura que c'est réussi. |
| [Spécifications fonctionnelles](SPECIFICATIONS_FONCTIONNELLES.md) | Le module AeroMarket : parcours, écrans, 28 règles de gestion (RG), cas particuliers et 8 critères d'acceptation (CA). | Traduire le besoin en règles précises et vérifiables, pour ceux qui réalisent. |
| [Cahier de recette](CAHIER_DE_RECETTE.md) | Deux problèmes réels traités de bout en bout, 15 scénarios de recette (REC), les résultats mesurés et la traçabilité. | Vérifier que le produit répond au besoin, et le prouver. |

**Traçabilité.** Chaque besoin est relié à ses règles de gestion, à son critère, puis à son scénario de recette :
BES → RG → CS/CA → REC. Le tableau complet se trouve dans le cahier de recette.

## Ce que montre ce dossier

- **Journées complètes : de 2,3 % à 92,4 %**, sur 30 aéroports et 13 jours, après la correction de la fenêtre de temps.
- **90,7 % des vols enregistrés retrouvés un par un**, sur 12 aéroports, dans une source ouverte de vols réellement
  effectués.
- **La bonne compagnie en tête sur 9 routes sur 9**, lors du contrôle du 10/12/2026.

## Technologies

- **Interface** : React, Three.js (globe 3D), Recharts (graphiques)
- **Passerelle** : Node.js et Express (contrôle des accès, limitation des demandes)
- **Moteur de calcul** : Python, FastAPI, PostgreSQL, Redis (cache), tests automatiques avec pytest
- **Comptes et audience** : Supabase (connexion), Plausible (audience), Google Search Console

## Aperçu

Captures du module AeroMarket, prises le 27/12/2026 sur les données du 26/12/2026.

### 1. Chercher un aéroport ou une route

Deux entrées. Le champ « Hub » cherche un aéroport parmi les 128 du périmètre, par son code, sa ville ou son nom, et
ouvre le catalogue de toutes ses routes. Le champ « Étude de route » ouvre directement la fiche d'une liaison. En haut à
droite, le bandeau indique la journée affichée et si elle est complète.

![Recherche d'un aéroport ou d'une route dans AeroMarket](captures/01_recherche.png)

### 2. Le catalogue d'un aéroport

C'est l'écran principal d'AeroMarket. Toutes les routes de Paris-Orly tiennent sur une seule page : 72 routes, chacune
avec son type de marché et ses indicateurs. L'utilisateur trie par indicateur, filtre par type de marché, puis ouvre la
fiche d'une route d'un clic. Les routes aux données insuffisantes restent visibles, avec la mention « Non classé ».

![Catalogue des routes de Paris-Orly](captures/02_catalogue_orly.png)

| Libellé à l'écran | Ce qu'il signifie |
| --- | --- |
| HHI | Indice de concentration du marché (indice de Herfindahl-Hirschman) : l'offre d'une route est-elle partagée entre plusieurs compagnies, ou concentrée sur une seule ? Il se lit sur 14 jours. |
| CR1 | Part de l'offre, en sièges, détenue par la première compagnie de la route, sur 14 jours. |
| V2 | Deuxième version des indicateurs de dominance, de vulnérabilité et de capacité, recalibrée en mai 2026. C'est la version en service. |
| Trust Score | Niveau de confiance : la fiabilité de la donnée de la route, en pourcentage. |

### 3. Paris-Orly → Lisbonne : deux compagnies en concurrence

La fiche d'une route réunit sur un seul écran le type de marché, les scores et leur niveau de confiance, le détail des
retards et des annulations, et les compagnies qui opèrent réellement la route. Ici, deux compagnies se partagent l'offre :
la veille, TAP Air Portugal détenait 63,6 % des sièges et Transavia France 36,4 %. Chacune est rattachée à son groupe
aérien.

![Fiche de la route Paris-Orly → Lisbonne](captures/03_fiche_orly_lisbonne.png)

---

Ce dépôt présente la démarche et les documents. Le code d'EscapeGo reste privé.

[Profil LinkedIn de Nadia Gharbi](https://www.linkedin.com/in/nadia-gharbi-01b67b324/)
