# Cahier des charges – EscapeGo

| | |
| --- | --- |
| **Produit** | EscapeGo, plateforme B2B d'analyse des routes aériennes |
| **Site** | [escapego.tech](https://escapego.tech) |
| **Auteure** | Nadia Gharbi |
| **Version** | 1.0 – décembre 2026 |
| **Statut** | Produit en service, non commercialisé à ce jour |

> Ce document a été rédigé après la mise en service. Il formalise les besoins, les règles et les contraintes du produit
> existant.

## Sommaire

1. [Contexte et problème](#1-contexte-et-problème)
2. [Objectifs](#2-objectifs)
3. [Acteurs et utilisateurs](#3-acteurs-et-utilisateurs)
4. [Périmètre](#4-périmètre)
5. [Besoins fonctionnels](#5-besoins-fonctionnels)
6. [Contraintes techniques et sécurité](#6-contraintes-techniques-et-sécurité)
7. [Risques](#7-risques)
8. [Conduite des changements](#8-conduite-des-changements)
9. [Maîtrise des coûts](#9-maîtrise-des-coûts)
10. [Étapes du projet](#10-étapes-du-projet)
11. [Critères de réussite](#11-critères-de-réussite)
12. [Références](#12-références)
13. [Glossaire](#13-glossaire)

## 1. Contexte et problème

Pour étudier une route aérienne, un professionnel doit répondre à plusieurs questions. Quelles compagnies l'opèrent
réellement ? La route est-elle disputée ou en monopole ? Est-elle stable ou fragile ? L'offre augmente-t-elle ou
diminue-t-elle ?

Ces informations existent, mais elles sont dispersées. Les réunir et les recouper à la main prend du temps. L'étude de
marché menée pour ce projet a aussi montré que les outils spécialisés s'adressent surtout aux grandes structures et que
leur coût est difficile à supporter pour les petits acteurs.

EscapeGo répond à ce problème en réunissant ces informations dans une lecture unique, comparable d'une route à l'autre.

## 2. Objectifs

### 2.1 Objectifs métier

- **OBJ-01** : repérer, depuis une seule page, les routes d'un aéroport qui méritent une étude.
- **OBJ-02** : comprendre la situation d'une route : concurrence, fragilité, offre et prix.
- **OBJ-03** : suivre l'évolution d'une route dans le temps et la comparer à d'autres.
- **OBJ-04** : rendre cette lecture accessible aux petites compagnies, aux petits et moyens aéroports et aux assureurs.

### 2.2 Objectifs de qualité

- **OBJ-05** : fournir des données comparables d'une route à l'autre et régulièrement mises à jour.
- **OBJ-06** : indiquer à l'utilisateur le niveau de confiance de ce qu'il lit.
- **OBJ-07** : produire des résultats que l'on peut recalculer à partir des données enregistrées.
- **OBJ-08** : protéger les accès et maîtriser les coûts.

## 3. Acteurs et utilisateurs

### 3.1 Acteurs du projet

| Rôle | Acteur | Responsabilité |
| --- | --- | --- |
| Maîtrise d'ouvrage et pilotage | Nadia Gharbi | Étude du besoin, règles de gestion, priorités, décisions, recette |
| Réalisation | Assistants IA, dirigés par la maîtrise d'ouvrage | Développement selon les règles définies |
| Contrôle | Second outil d'IA, distinct de celui qui réalise | Revue critique des plans et des règles de calcul |

La décision finale revient toujours à la maîtrise d'ouvrage.

### 3.2 Utilisateurs visés

| Profil | Besoin principal | Module principal |
| --- | --- | --- |
| Équipes de développement de lignes des petits et moyens aéroports | Connaître leurs routes, repérer les monopoles et les routes fragiles | AeroMarket |
| Petites compagnies aériennes | Mesurer la concurrence avant d'ouvrir ou de renforcer une route | AeroMarket, AeroAudit |
| Assureurs | Apprécier la fragilité d'une route : retards, annulations | AeroAudit |
| Analystes de routes | Suivre l'évolution d'une route et de sa concurrence | AeroDiscovery |

Ces profils et ces besoins ont été définis à partir de l'étude de marché et de la documentation du métier.

### 3.3 Les trois modules

- **AeroMarket** : le catalogue des routes d'un aéroport.
- **AeroDiscovery** : le suivi d'une route dans le temps.
- **AeroAudit** : l'analyse approfondie et la comparaison de routes.

## 4. Périmètre

| Inclus | Exclu |
| --- | --- |
| 128 aéroports : Europe, Maghreb, Égypte, Méditerranée orientale et Golfe | Les autres régions du monde |
| Les vols de passagers, attribués à la compagnie qui les opère | Les vols cargo et les doublons dus au partage de code |
| L'analyse de l'offre, de la concurrence, de la fragilité et des prix | L'étude de la demande et le calcul de rentabilité d'une route |
| Des repères de prix | La vente de billets et la garantie d'un tarif |
| Une aide à la lecture du marché | La recommandation d'ouvrir, de fermer ou de négocier une route |

Les sources de données et les méthodes de calcul détaillées sont confidentielles. Elles ne figurent pas dans ce document.

## 5. Besoins fonctionnels

Chaque besoin porte un numéro BES-xx, repris dans les spécifications fonctionnelles et dans le cahier de recette.

**Priorités**

- **Essentiel** : sans ce besoin, le produit ne remplit pas sa mission.
- **Important** : forte valeur pour l'utilisateur, mais le produit reste utilisable sans lui.
- **Souhaitable** : amélioration à étudier.

### 5.1 Consulter un marché

| N° | Besoin | Pour qui | Priorité | Règle ou cas limite |
| --- | --- | --- | --- | --- |
| BES-01 | **Catalogue d'un aéroport** : consulter toutes ses routes sur une page, les trier et les filtrer par type de marché. | Aéroports, analystes | Essentiel | Une route aux données insuffisantes reste visible, avec la mention « Non classé ». |
| BES-02 | **Fiche d'une route** : connaître les compagnies qui l'opèrent réellement et leur part de l'offre. | Tous | Essentiel | Le partage de code et les vols cargo sont écartés. Une donnée manquante est signalée. |
| BES-03 | **Concurrence** : savoir si une route est disputée, dominée ou en monopole. | Aéroports, petites compagnies | Essentiel | Le monopole se lit sur 14 jours, pour ne pas conclure à partir d'une seule journée. |
| BES-04 | **Fragilité** : savoir si une route est stable ou exposée aux retards et aux annulations. | Assureurs, analystes | Essentiel | Un résultat calculé sur peu de vols est signalé. |
| BES-05 | **Offre** : connaître les sièges proposés et leur évolution. | Aéroports, petites compagnies | Essentiel | Une capacité estimée est signalée comme telle. |
| BES-06 | **Type de marché** : obtenir une lecture de synthèse qui croise domination et fragilité. | Tous | Essentiel | « Non classé » signifie que les données sont insuffisantes. |
| BES-07 | **Prix** : consulter des repères de tarifs par compagnie. | Analystes, petites compagnies | Important | Les tarifs sont indicatifs. Ils ne constituent pas une offre. |

### 5.2 Suivre et analyser

| N° | Besoin | Pour qui | Priorité | Règle ou cas limite |
| --- | --- | --- | --- | --- |
| BES-09 | **Alertes** : être averti quand une route change de type de marché. | Analystes, aéroports | Important | Une même alerte n'est pas répétée. |
| BES-10 | **Suivi d'une route** : consulter ses tendances, ses signaux et l'évolution de ses prix. | Analystes, petites compagnies | Important | Une donnée absente s'affiche « — ». |
| BES-11 | **Analyse approfondie** : comparer plusieurs routes, consulter leur historique et les monopoles d'un aéroport. | Aéroports, assureurs | Important | Les routes sont comparées sur les mêmes indicateurs. |

### 5.3 Garantir la fiabilité et l'exploitation

| N° | Besoin | Pour qui | Priorité | Règle ou cas limite |
| --- | --- | --- | --- | --- |
| BES-08 | **Confiance** : connaître le niveau de confiance de chaque lecture. | Tous | Essentiel | Si la donnée est trop mince, l'écran affiche « — » au lieu d'un chiffre. |
| BES-12 | **Actualisation** : disposer de données mises à jour deux fois par jour pour les 128 aéroports. | Tous | Essentiel | Une mise à jour en échec est signalée dans un rapport de fin de traitement. |
| BES-13 | **Période commune** : comparer les jours entre eux malgré les fuseaux horaires. | Tous | Essentiel | Les jours de changement d'heure sont pris en compte. |
| BES-14 | **Contrôles** : vérifier la cohérence des données à chaque mise à jour et les comparer à d'autres sources. | Tous | Essentiel | Une donnée sans autre source de comparaison n'est jamais présentée comme vérifiée. |
| BES-15 | **Accès protégés** : réserver les modules aux utilisateurs autorisés. | Tous | Essentiel | Sans connexion, l'accès à une donnée réservée est refusé. |
| BES-16 | **Documentation publique** : comprendre chaque module et savoir lire ses résultats. | Visiteurs | Important | Aucune page publique ne nomme une source de données. |
| BES-19 | **Suivi d'audience** : mesurer la fréquentation du site et les inscriptions. | Maîtrise d'ouvrage | Souhaitable | La mesure respecte la politique de confidentialité (CT-10). |

### 5.4 Évolutions envisagées

| N° | Besoin | Pour qui | Priorité | Condition préalable |
| --- | --- | --- | --- | --- |
| BES-17 | **Élargir le périmètre** à de nouveaux aéroports et à de nouvelles destinations. | Tous | Souhaitable | Vérifier la disponibilité, la qualité et le coût des données. |
| BES-18 | **Renforcer les données de prix** avec une source complémentaire. | Analystes, petites compagnies | Souhaitable | Étudier la fiabilité, le coût et les conditions d'utilisation de la source. |

## 6. Contraintes techniques et sécurité

Cette partie présente les principes à respecter. Les détails de configuration ne sont pas publiés, pour des raisons de
sécurité.

- **CT-01 – Accès** : les modules doivent être réservés aux utilisateurs authentifiés.
- **CT-02 – Confidentialité** : aucun mot de passe ni aucune clé d'accès ne doit figurer dans le code ou dans les
  documents.
- **CT-03 – Fiabilité** : les données de vol doivent être comparées à une autre source lorsqu'elle est disponible.
- **CT-04 – Actualisation** : la collecte des données doit être automatique, deux fois par jour.
- **CT-05 – Support** : l'outil est conçu pour une utilisation sur ordinateur.
- **CT-06 – Sources** : l'utilisation des données doit respecter les conditions fixées par chaque source.
- **CT-07 – Séparation** : l'interface ne doit jamais communiquer directement avec le moteur de calcul. Toutes les
  demandes passent par une passerelle qui contrôle les accès.
- **CT-08 – Administration** : les fonctions d'administration doivent être réservées aux personnes autorisées.
- **CT-09 – Exposition** : les éléments internes ne doivent pas être accessibles depuis l'interface publique.
- **CT-10 – Données personnelles** : leur traitement doit être décrit dans la
  [politique de confidentialité](https://escapego.tech/confidentialite) du site.

## 7. Risques

| Risque | Conséquence | Réponse prévue |
| --- | --- | --- |
| Une source de données est indisponible | Mise à jour incomplète | Signalement dans le rapport de fin de traitement (BES-12) |
| Les données d'une route sont insuffisantes | Mauvaise interprétation | Mention « Non classé » ou « — » (BES-01, BES-08) |
| Un vol est compté plusieurs fois à cause du partage de code | Concurrence surestimée | Attribution du vol à la compagnie qui l'opère (BES-02) |
| Une modification dégrade un calcul existant | Résultats faux sans message d'erreur | Analyse d'impact et comparaison avant et après (partie 8) |
| Les appels aux sources payantes augmentent | Dépassement de budget | Plafonds et réutilisation des réponses déjà obtenues (partie 9) |
| L'utilisateur prend un résultat pour une recommandation | Décision mal fondée | Limites d'usage indiquées dans la documentation (BES-16) |

## 8. Conduite des changements

Tout changement important est étudié avant d'être réalisé. Il suit le même ordre :

1. **Besoin** : quel problème faut-il résoudre, et pour quel utilisateur ?
2. **Étude de l'existant** : lecture des documents du projet et recherche dans des sources reconnues.
3. **Analyse d'impact** : gain attendu, enjeux, risques, défaillances silencieuses et effets en cascade. Si le gain n'est
   pas démontré, le changement est abandonné.
4. **Plan d'action** : étapes, tests prévus, critères d'acceptation et solution de retour en arrière.
5. **Revue critique** : le plan est soumis à un second outil d'IA pour repérer les oublis et les contradictions.
6. **Décision** : la maîtrise d'ouvrage valide, demande une correction ou refuse.
7. **Recette et suivi** : vérification du résultat, correction des anomalies et trace de la décision.

## 9. Maîtrise des coûts

Les montants ne sont pas publiés. Les principes sont les suivants :

- Les réponses déjà obtenues sont conservées dans un cache, pour limiter les appels aux sources payantes.
- Des plafonds bloquent les dépassements.
- Tout nouvel usage payant est soumis à l'accord de la maîtrise d'ouvrage.

## 10. Étapes du projet

| Étape | Résultat attendu |
| --- | --- |
| 1. Étude de marché | Un besoin identifié et des utilisateurs visés |
| 2. Étude des besoins | Les informations utiles à chaque profil |
| 3. Étude du métier et des publications spécialisées | Les fondements des indicateurs |
| 4. Définition des règles de gestion et de calcul | Des règles écrites et contrôlées |
| 5. Développement | Les trois modules |
| 6. Tests et recette | Des anomalies corrigées et des résultats vérifiés |
| 7. Mise en ligne, en avril 2026 | Un produit accessible sur escapego.tech |
| 8. Contrôle et amélioration | Des comparaisons régulières avec d'autres sources |

Les étapes 4 à 6 ont été répétées à chaque évolution importante.

## 11. Critères de réussite

Chaque critère est vérifié dans le cahier de recette.

| N° | Critère | Besoins liés |
| --- | --- | --- |
| CS-01 | Toutes les routes suivies d'un aéroport sont visibles sur une page, avec tri et filtre. | BES-01 |
| CS-02 | Une route opérée par une seule compagnie sur la période de référence est signalée comme monopole. | BES-03 |
| CS-03 | Chaque lecture affiche son niveau de confiance, ou « — » si la donnée est insuffisante. | BES-08 |
| CS-04 | Les 128 aéroports sont mis à jour deux fois par jour. | BES-12 |
| CS-05 | Un nouveau calcul sur les mêmes données donne les mêmes résultats. | BES-14 |
| CS-06 | Un visiteur non connecté ne peut pas accéder à une donnée réservée. | BES-15 |
| CS-07 | Aucune page publique ne nomme une source de données. | BES-16 |

## 12. Références

Les règles de gestion s'appuient notamment sur les publications suivantes :

- Borenstein, S. (1989). « Hubs and High Fares: Dominance and Market Power in the U.S. Airline Industry ». *RAND Journal
  of Economics*, 20(3), 344-365.
- Brueckner, J. K., Lee, D. et Singer, E. S. (2013). « Airline competition and domestic US airfares: A comprehensive
  reappraisal ». *Economics of Transportation*, 2(1), 1-17.
- Doganis, R. (2010). *Flying Off Course: Airline Economics and Marketing*, 4e édition. Routledge.

## 13. Glossaire

| Terme | Définition |
| --- | --- |
| Cache | Mémoire qui conserve les réponses déjà obtenues, pour éviter de les redemander. |
| Capacité | Offre de sièges sur une route. Sa tendance indique une hausse ou une baisse. |
| Concentration | Répartition du marché d'une route entre peu ou beaucoup de compagnies. |
| Développement de lignes | Travail d'un aéroport pour attirer de nouvelles routes et de nouvelles compagnies. |
| Dominance | Degré de domination d'une route par une seule compagnie. |
| Monopole | Situation d'une route opérée par une seule compagnie. |
| Opérateur réel | Compagnie qui fait réellement voler l'avion. |
| Partage de code | Même vol vendu par plusieurs compagnies, sous plusieurs numéros. Une seule l'opère. |
| Passerelle | Point de passage unique entre l'interface et le moteur de calcul. |
| Recette | Vérification que le produit répond aux besoins définis. |
| Route | Liaison régulière entre deux aéroports. |
| Type de marché | Synthèse de la situation d'une route, qui croise domination et fragilité. |
| Vulnérabilité | Fragilité d'une route face aux retards et aux annulations. |
