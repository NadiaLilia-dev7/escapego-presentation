# Spécifications fonctionnelles – AeroMarket

| | |
| --- | --- |
| **Produit** | EscapeGo, plateforme B2B d'analyse des routes aériennes |
| **Module** | AeroMarket, le catalogue des routes d'un aéroport |
| **Site** | [escapego.tech](https://escapego.tech) |
| **Auteure** | Nadia Gharbi |
| **Version** | 1.0 – décembre 2026 |
| **Référence** | Cahier des charges – EscapeGo, version 1.0 |

> Ce document a été rédigé après la mise en service. Il décrit le comportement du module AeroMarket existant : ce que
> l'utilisateur voit, ce qu'il peut faire, et ce qui se passe dans chaque cas. Le cahier des charges fait référence : aucune
> règle ne doit le contredire.

## Sommaire

1. [Objet et périmètre](#1-objet-et-périmètre)
2. [Utilisateurs](#2-utilisateurs)
3. [Parcours](#3-parcours)
4. [Écrans](#4-écrans)
5. [Règles de gestion](#5-règles-de-gestion)
6. [Cas particuliers](#6-cas-particuliers)
7. [Critères d'acceptation](#7-critères-dacceptation)
8. [Traçabilité](#8-traçabilité)

## 1. Objet et périmètre

AeroMarket répond à une question : parmi toutes les routes d'un aéroport, lesquelles méritent une étude ? Il affiche
toutes les routes au départ d'un aéroport sur une seule page, avec leurs indicateurs de marché. L'utilisateur trie,
filtre, puis ouvre la fiche d'une route.

| Inclus | Exclu |
| --- | --- |
| La recherche d'un aéroport | Le suivi d'une route dans le temps (AeroDiscovery) |
| Le résumé de l'aéroport et le catalogue de ses routes, avec tri et filtre | La comparaison de routes et l'historique (AeroAudit) |
| Les alertes de marché des dernières 24 heures | L'évolution des retards et des annulations dans le temps (AeroDiscovery, AeroAudit) |
| La fiche d'une route : type de marché, scores, opérateurs, prix du dernier relevé | |

Besoins couverts : BES-01 à BES-09, BES-12, BES-13, BES-15 et BES-16.

## 2. Utilisateurs

| Profil | Ce qu'il cherche dans AeroMarket | Exemple d'usage |
| --- | --- | --- |
| Équipes de développement de lignes des petits et moyens aéroports | Leur portefeuille de routes, les monopoles, les routes fragiles | Lister les routes tenues par une seule compagnie |
| Petites compagnies aériennes | La concurrence sur une route avant de l'ouvrir ou de la renforcer | Repérer les routes partagées entre peu d'opérateurs |
| Analystes de routes | Les routes qui méritent une étude approfondie | Trier par vulnérabilité pour isoler les routes fragiles |

## 3. Parcours

Condition préalable : l'utilisateur est connecté (CT-01).

| Étape | Action de l'utilisateur | Ce qu'il obtient | Besoins |
| --- | --- | --- | --- |
| 1 | Saisir le code ou le nom d'un aéroport, puis choisir une suggestion | Le résumé et le catalogue de cet aéroport | BES-01 |
| 2 | Lire le catalogue | Toutes les routes, chacune avec son type de marché et ses scores | BES-01 à BES-08 |
| 3 | Trier et filtrer | Les routes qui l'intéressent remontent en tête | BES-01, BES-06 |
| 4 | Ouvrir une route | La fiche de la route : type de marché, scores, opérateurs, prix | BES-02 à BES-08 |

**Exemple.** Sur Paris-Charles-de-Gaulle, l'utilisateur trie par dominance décroissante et filtre sur « Verrouillé ».
Les routes les plus dominées remontent en tête. Un clic sur l'une d'elles ouvre sa fiche.

## 4. Écrans

Les écrans sont conçus pour une utilisation sur ordinateur (CT-05).

### E-01 – Recherche d'un aéroport

| Élément | Description |
| --- | --- |
| **Affiche** | Un champ « Rechercher un aéroport — CDG, MAD, IST… ». Pendant la saisie, des suggestions prises parmi les 128 aéroports du périmètre. |
| **Actions** | Saisir un code, une ville, un nom d'aéroport ou un pays ; choisir une suggestion. |
| **Messages** | Aucun aéroport du périmètre ne correspond : un message indique la zone couverte et propose de contacter EscapeGo. |

### E-02 – Résumé et catalogue d'un aéroport

**Bandeau de date.** « Données du [date] · 24h complètes », ou la mention « fenêtre incomplète » si la journée affichée
n'est pas complète.

**Résumé de l'aéroport.**

| Indicateur | Sens |
| --- | --- |
| Routes analysées | Nombre de routes au départ de l'aéroport |
| Concentration moyenne sur 14 jours | Le marché de l'aéroport est-il partagé ou concentré ? |
| Opérateurs distincts | Nombre de compagnies présentes récemment |
| Niveau de confiance moyen | Fiabilité moyenne des données de l'aéroport |
| Nombre de routes par type de marché | Verrouillé, Risque combiné, Intermédiaire, Volatil ouvert, Compétitif sain |

**Catalogue.** Une ligne par route.

| Colonne | Sens |
| --- | --- |
| Route | Aéroport de départ et destination |
| Classification | Type de marché de la route, « Monopole » ou « Non classé » |
| Dominance | Domination de la route par un seul acteur, de 0 à 100 |
| Vulnérabilité | Fragilité de la route, de 0 à 100 |
| Niveau de confiance | Fiabilité de la donnée pour cette route |
| Opérateurs sur 14 jours | Nombre de compagnies qui opèrent réellement la route (1 = monopole) |
| Vols de la veille | Nombre de vols la veille |
| Vols sur 7 jours | Nombre de vols sur les 7 derniers jours |
| Pouvoir de prix | Latitude de l'acteur dominant pour tenir ses prix |

| Élément | Description |
| --- | --- |
| **Trier** | Par route, dominance, vulnérabilité, capacité, niveau de confiance, concentration, part du premier opérateur, pouvoir de prix ou nombre d'opérateurs. Un second clic inverse l'ordre (▼ / ▲). |
| **Filtrer** | « Tout (N) », puis un bouton par type de marché présent, avec son nombre de routes, « Non classé » compris. Plusieurs types peuvent être choisis ensemble. |
| **Aide** | Un astérisque sur chaque en-tête de colonne ouvre une bulle qui explique l'indicateur. |
| **Ouvrir** | Un clic sur une ligne ouvre la fiche de la route. |

**Alertes de marché.** Un panneau « Alertes marché · 24h » liste, pour l'aéroport choisi, les changements des dernières
24 heures : route, type d'alerte, sévérité, variation et date.

### E-03 – Fiche d'une route

La fiche s'ouvre au clic sur une route. Elle est organisée en cartes.

| Carte | Ce qu'elle affiche |
| --- | --- |
| **Classification** | Le type de marché de la route, le même que dans le catalogue. |
| **Scores de la route** | Dominance, vulnérabilité, tendance de capacité et niveau de confiance. La ligne « Confiance des scores » signale les lectures à prendre avec recul, par exemple « Capacité estimée ». |
| **Vulnérabilité** | Les retards et les annulations qui expliquent le score. |
| **Indicateurs de marché** | Concentration, part du premier opérateur, pouvoir de prix, sièges offerts, taille moyenne des avions. |
| **Opérateurs** | Les compagnies présentes récemment : groupe aérien, part de l'offre en sièges, sièges par vol, vols, capacité, types d'avion. |
| **Prix du dernier relevé** | Par compagnie : escales, prix en euros, durée du trajet, horizon (jours entre le relevé et le départ). |

| Élément | Description |
| --- | --- |
| **Actions** | Agrandir la carte des prix ; fermer la fiche et revenir au catalogue. |
| **Aide** | Dans la carte des prix, une bulle précise que la compagnie est celle qui vend le billet, pas forcément celle qui opère le vol. |

## 5. Règles de gestion

| N° | Règle | Besoin |
| --- | --- | --- |
| RG-01 | Seuls les 128 aéroports du périmètre sont proposés à la recherche. | BES-01 |
| RG-02 | Le catalogue affiche toutes les routes au départ de l'aéroport choisi. | BES-01 |
| RG-03 | Le résumé affiche le nombre de routes, la concentration moyenne, les opérateurs distincts, le niveau de confiance moyen et le nombre de routes par type de marché. | BES-01, BES-06 |
| RG-04 | Le tri s'applique à un indicateur à la fois, dans l'ordre croissant ou décroissant. | BES-01 |
| RG-05 | Le filtre n'affiche que les routes des types de marché choisis ; « Tout » les affiche toutes. | BES-01, BES-06 |
| RG-06 | Un vol est attribué à la compagnie qui l'opère réellement ; le partage de code et les vols cargo sont écartés. | BES-02 |
| RG-07 | La fiche liste les compagnies présentes, avec leur groupe aérien et leur part de l'offre, mesurée en sièges. | BES-02, BES-03 |
| RG-08 | Le nombre d'opérateurs se lit sur 14 jours, pour ne pas conclure à partir d'une seule journée. | BES-03, BES-13 |
| RG-09 | Une route opérée par une seule compagnie sur 14 jours est signalée comme monopole : la colonne « Opérateurs sur 14 jours » affiche 1. Si la route n'est pas classée, la mention « Monopole » remplace « Non classé ». | BES-03 |
| RG-10 | La vulnérabilité s'affiche de 0 (route stable) à 100 (route fragile). | BES-04 |
| RG-11 | La tendance de capacité s'affiche de −100 (contraction) à +100 (expansion) : c'est une tendance, pas un volume. | BES-05 |
| RG-12 | Une capacité estimée est signalée par la mention « Capacité estimée ». | BES-05, BES-08 |
| RG-13 | Chaque route reçoit un type de marché qui croise domination et fragilité : Verrouillé, Risque combiné, Compétitif sain, Volatil ouvert ou Intermédiaire. | BES-06 |
| RG-14 | Le suffixe « +E » signale une offre en expansion, le suffixe « −C » une offre en contraction. | BES-05, BES-06 |
| RG-15 | Une route aux données insuffisantes reste visible avec la mention « Non classé », sauf dans le cas du monopole (RG-09). « Non classé » n'est jamais compté comme un type de marché. | BES-01, BES-06 |
| RG-16 | Les prix du dernier relevé s'affichent par compagnie, à titre indicatif : ils ne constituent pas une offre. | BES-07 |
| RG-17 | Dans la carte des prix, la compagnie est celle qui vend le billet, correspondances et partages de code inclus. | BES-07 |
| RG-18 | Chaque route affiche son niveau de confiance. | BES-08 |
| RG-19 | Une donnée absente ou trop mince s'affiche « — », jamais 0. | BES-08 |
| RG-20 | Les alertes de marché portent sur les dernières 24 heures. | BES-09 |
| RG-21 | Le bandeau de date indique la date des données affichées et si la journée est complète. | BES-12, BES-13 |
| RG-22 | AeroMarket est réservé aux utilisateurs connectés. Sans connexion, le visiteur est renvoyé vers la page de connexion. | BES-15 |
| RG-23 | Aucun écran d'AeroMarket ne nomme une source de données. | BES-16 |
| RG-24 | Un indicateur de retard calculé sur peu de vols affiche le nombre de vols sur lequel il repose. | BES-04, BES-08 |
| RG-25 | Une alerte signale le changement de type de marché d'une route entre deux mises à jour successives. Une même alerte n'est pas répétée. | BES-09 |
| RG-26 | Les données des 128 aéroports sont mises à jour deux fois par jour. | BES-12 |
| RG-27 | Tous les aéroports sont lus sur une même période, malgré les fuseaux horaires et les changements d'heure. | BES-13 |
| RG-28 | Le nombre de demandes est limité sur une courte durée, pour protéger le service. | BES-15 |

## 6. Cas particuliers

| N° | Situation | Comportement attendu | Règles |
| --- | --- | --- | --- |
| CP-01 | L'aéroport cherché est hors des 128 du périmètre | Aucune suggestion. Un message indique la zone couverte et propose de contacter EscapeGo. | RG-01 |
| CP-02 | L'aéroport n'a aucune route à afficher | « Aucune route trouvée pour [aéroport]. » | RG-02 |
| CP-03 | Une donnée est absente ou trop mince | La case affiche « — ». | RG-19 |
| CP-04 | Les données d'une route ne suffisent pas à la classer | « Non classé », ou « Monopole » si un seul opérateur réel est présent sur 14 jours. | RG-09, RG-15 |
| CP-05 | Les opérateurs d'une route sont indisponibles | « Opérateurs — données indisponibles ». Aucune compagnie n'est inventée. | RG-07 |
| CP-06 | Les vols observés sont trop peu nombreux pour mesurer les retards et les annulations | « Données insuffisantes sur 14 jours. » | RG-19 |
| CP-07 | Un visiteur non connecté ouvre AeroMarket | Il est renvoyé vers la page de connexion. | RG-22 |
| CP-08 | Aucun prix ou aucune alerte n'est disponible | « Prix non disponibles pour cette route », ou « Aucune alerte sur la période (24h) ». | RG-16, RG-20 |
| CP-09 | Trop de demandes en peu de temps | « Trop de requêtes, réessayez dans une minute. » | RG-28 |
| CP-10 | Le chargement échoue | « Erreur lors du chargement des données. » ou « Impossible de contacter le serveur. Vérifiez votre connexion. » | RG-02 |

## 7. Critères d'acceptation

Ces critères complètent les critères de réussite (CS) du cahier des charges. Chacun est vérifié dans le cahier de recette.

| N° | Critère | Besoin |
| --- | --- | --- |
| CA-01 | Quand l'utilisateur ouvre une route, la fiche affiche les compagnies qui l'opèrent réellement, sans vol cargo ni doublon de partage de code. | BES-02 |
| CA-02 | La vulnérabilité affichée est comprise entre 0 et 100. Si les vols observés sont peu nombreux, l'écran le signale. | BES-04 |
| CA-03 | La tendance de capacité affichée est comprise entre −100 et +100. Une capacité estimée porte la mention « Capacité estimée ». | BES-05 |
| CA-04 | Une route a le même type de marché dans le catalogue et dans sa fiche. | BES-06 |
| CA-05 | Quand l'utilisateur filtre sur un type de marché, seules les routes de ce type s'affichent et leur nombre correspond à celui du bouton. | BES-06 |
| CA-06 | Les prix s'affichent par compagnie et sont présentés comme indicatifs. Sans prix disponible, un message l'indique. | BES-07 |
| CA-07 | Quand une route change de type de marché, une seule alerte apparaît pour ce changement. | BES-09 |
| CA-08 | Lors d'un changement d'heure, la période affichée reste la même pour tous les aéroports. | BES-13 |

## 8. Traçabilité

| Besoin | Règles de gestion | Critères à vérifier |
| --- | --- | --- |
| BES-01 Catalogue d'un aéroport | RG-01, RG-02, RG-03, RG-04, RG-05, RG-15 | CS-01 |
| BES-02 Fiche d'une route | RG-06, RG-07 | CA-01 |
| BES-03 Concurrence | RG-07, RG-08, RG-09 | CS-02 |
| BES-04 Fragilité | RG-10, RG-24 | CA-02 |
| BES-05 Offre | RG-11, RG-12, RG-14 | CA-03 |
| BES-06 Type de marché | RG-03, RG-05, RG-13, RG-14, RG-15 | CA-04, CA-05 |
| BES-07 Prix | RG-16, RG-17 | CA-06 |
| BES-08 Confiance | RG-12, RG-18, RG-19, RG-24 | CS-03 |
| BES-09 Alertes | RG-20, RG-25 | CA-07 |
| BES-12 Actualisation | RG-21, RG-26 | CS-04 |
| BES-13 Période commune | RG-08, RG-21, RG-27 | CA-08 |
| BES-15 Accès protégés | RG-22, RG-28 | CS-06 |
| BES-16 Documentation publique | RG-23 | CS-07 |

Les termes du métier sont définis dans le glossaire du cahier des charges.
