# Cahier de recette – EscapeGo

| | |
| --- | --- |
| **Produit** | EscapeGo, plateforme B2B d'analyse des routes aériennes |
| **Site** | [escapego.tech](https://escapego.tech) |
| **Auteure** | Nadia Gharbi |
| **Version** | 1.0 – décembre 2026 |
| **Références** | Cahier des charges – EscapeGo, version 1.0 ; Spécifications fonctionnelles – AeroMarket, version 1.0 |

> Ce document montre comment j'ai traité deux problèmes réels rencontrés après la mise en ligne : ce qui n'allait pas,
> comment j'ai cherché, ce que j'ai testé et ce qui a changé. Il présente ensuite le plan de recette : un scénario par
> critère de réussite du cahier des charges (CS) et par critère d'acceptation des spécifications (CA).

## Sommaire

1. [Problème 1 – Comparer des données sur la même fenêtre de temps](#1-problème-1--comparer-des-données-sur-la-même-fenêtre-de-temps)
2. [Problème 2 – S'assurer que ce qu'affiche EscapeGo correspond à la réalité](#2-problème-2--sassurer-que-ce-quaffiche-escapego-correspond-à-la-réalité)
3. [Plan de recette](#3-plan-de-recette)
4. [Traçabilité](#4-traçabilité)
5. [Glossaire](#5-glossaire)

## 1. Problème 1 – Comparer des données sur la même fenêtre de temps

Besoin lié : BES-13 · Règle : RG-27 · Critère : CA-08.

### 1.0 Le contexte : l'heure est la base de tout

Mes calculs portent sur la veille, une journée complète de 24 heures. Les données sont collectées par des tâches
planifiées, deux fois par jour, puis enregistrées dans une base de données. On calcule la veille une fois la journée
terminée.

Pourquoi 24 heures ? En mai 2026, sur une fenêtre de 12 heures, la route Paris-Orly – Alger affichait une compagnie le
matin et trois le soir. C'était un faux monopole, qui dépendait de l'heure du calcul. Sur 24 heures, la lecture est
cohérente. J'ai donc imposé les 24 heures.

### 1.1 Le problème rencontré

Les données sont collectées à heures fixes, deux fois par jour, sur 128 aéroports situés dans plusieurs fuseaux
horaires. Chaque collecte couvre une demi-journée.

J'ai constaté que « la veille » ne correspondait pas à une vraie journée. Le calcul lisait une fenêtre glissante : il
recollait l'après-midi de la veille et le matin du jour. Parfois, il n'avait qu'une demi-journée.

Pour l'utilisateur, c'était gênant : une journée mélangeait deux dates. Un jour ne pouvait donc pas être comparé au
suivant. La mesure, faite sur 30 aéroports et 13 jours, l'a confirmé : seulement **2,3 %** des journées étaient
complètes.

### 1.2 Le cheminement

| Étape | Ce que j'ai fait |
| --- | --- |
| Première piste | Une première analyse concluait que la collecte était mal placée dans le temps. Elle proposait de refaire la collecte et de collecter à nouveau tout l'historique. |
| Fausse piste | Cette analyse était faussée : des heures enregistrées en temps universel (UTC) avaient été lues comme des heures de Paris. Le décalage qu'elle voyait n'existait pas. |
| Mon insistance | J'ai insisté sur un point : les traitements démarrent à heures fixes. Il faut attendre la fin de la journée, puis calculer la veille. Cette remarque a fait tomber la fausse piste. |
| Vraie cause | La collecte était déjà bien placée, et les données étaient là. C'est la fenêtre de lecture, au moment du calcul, qui était mal placée. |
| Ma décision | Corriger la lecture, pas la collecte. Depuis le 11/06/2026, la veille est lue sur la même journée pour tous les aéroports, de minuit à minuit, heure de Paris. Une correction complémentaire pour l'heure d'hiver a été mise en service le 11/12/2026. |

Ne pas toucher à la collecte avait un avantage : les données de la veille étaient déjà enregistrées. Les journées
complètes ont donc été disponibles dès le premier traitement, sans trou de transition.

### 1.3 Les précautions prises pour limiter les risques

| Précaution | Ce que je fais |
| --- | --- |
| Consignes écrites | Pour chaque assistant IA, une consigne écrite (prompt) : le besoin, ce qui doit changer, ce qui ne doit surtout pas changer, les tests exigés, et l'arrêt avant toute modification. |
| Revue du plan | Un plan, critiqué par une seconde IA, puis validé par moi (partie 8 du cahier des charges). |
| Rejeu sans nouvelle collecte | Les données étant enregistrées en base, j'ai pu rejouer le calcul sur les mêmes données, avant et après, sans nouvelle collecte. |
| Retour en arrière | Chaque étape est enregistrée et datée dans l'historique des versions, ce qui permet de revenir à l'état précédent. |

**Un choix étudié : ne pas faire tourner deux versions en parallèle**

Une autre stratégie consistait à faire tourner l'ancienne et la nouvelle version côte à côte. Je l'ai utilisée en mai 2026
pour un autre indicateur. Je ne l'ai pas retenue ici, car deux versions d'un même calcul demandent un suivi
supplémentaire et peuvent créer des doublons. J'ai choisi une correction directe, vérifiée par un rejeu et par des
contrôles automatiques.

### 1.4 Les tests mis en place

| Test | Comment | Ce qu'il vérifie |
| --- | --- | --- |
| Rejeu avant et après | J'ai fait tourner l'ancienne et la nouvelle lecture sur les mêmes données : 233 routes de deux aéroports. | Seul ce qui devait changer a changé : les indicateurs de la veille. La fréquence, les sièges, la vulnérabilité, la dominance et le type de marché sont restés identiques. |
| Changement d'heure | Tests automatiques en heure d'été et en heure d'hiver. | La veille reste lue de minuit à minuit, heure de Paris, dans les deux cas. |
| Cas limites | Tests automatiques : un traitement qui démarre avec un léger retard, une veille incomplète, le retour du défaut corrigé. | La lecture reste juste, et le défaut ne revient pas. |
| Non-régression | Les tests existants ont été relancés. | Aucune régression. |
| Contrôle après la mise en service | Le jour même, contrôle en lecture seule des données de production pour Paris-Charles-de-Gaulle, Paris-Orly et Nice. | La lecture prend bien les deux demi-journées de la veille. |

### 1.5 Le résultat

| Mesure | Avant | Après |
| --- | --- | --- |
| Journées complètes, sur 30 aéroports et 13 jours | 2,3 % | 92,4 % |
| Complétude du trafic de la veille, contrôle du 11/06/2026 sur trois aéroports | entre 2,5 % et 10,6 % | entre 90 % et 99 % environ |

La veille est désormais une vraie journée, la même pour tous les aéroports. Un jour peut être comparé au suivant.
Quand une journée n'est pas complète, le bandeau de date le signale par la mention « fenêtre incomplète ».

Un défaut lié à l'heure d'hiver, découvert en décembre 2026, a été corrigé le 11/12/2026.

## 2. Problème 2 – S'assurer que ce qu'affiche EscapeGo correspond à la réalité

Besoin lié : BES-14 · Contrainte : CT-03.

### 2.1 Le problème rencontré

Un indicateur n'a de valeur que s'il reflète le terrain. Un utilisateur qui lit « monopole » ou « trois compagnies »
doit pouvoir s'y fier pour étudier une route.

Mes chiffres viennent d'une source principale. Si cette source se trompe, ou si mon calcul se trompe, l'écran affiche
une erreur sans le savoir. C'est pourquoi je contrôle régulièrement le rendu d'EscapeGo en le comparant à d'autres
sources, pour le faire progresser.

### 2.2 Le cheminement

**a) D'avril à septembre 2026 : une seconde source de vols**

| Étape | Ce que j'ai fait |
| --- | --- |
| Contrôle quotidien | J'ai collecté chaque jour une seconde source de vols, payante, sur 30 grands aéroports. |
| Premier résultat | Une première étude, sur 14 jours du 10/06 au 23/06/2026, affichait 37 % de désaccord sur le trafic. |
| Fausse piste | Ce chiffre laissait croire que les deux sources ne voyaient pas les mêmes vols. |
| Vraie cause | L'erreur venait du test lui-même. Il comparait les vols jour par jour, avec une règle trop stricte pour de petits nombres : sur une route à quelques vols par jour, un très petit écart suffisait à conclure au désaccord. |
| Ma décision | Corriger le test : comparer les deux sources sur des semaines entières, identiques pour les deux. Puis refaire la mesure sur trois semaines, du 22/06 au 12/07/2026. |

Le même travail a montré qu'un bon score apparent sur les annulations ne prouvait rien : la seconde source ne
fournissait pas ce signal. Cette source a pris fin en septembre 2026.

**b) Décembre 2026 : une source ouverte de vols réellement effectués**

J'ai repris le contrôle avec une source ouverte, qui enregistre les vols réellement effectués. Elle est différente de
celle qui fournit les chiffres contrôlés : la comparaison n'est donc pas circulaire.

### 2.3 Les tests mis en place

**a) Seconde source de vols**

| Test | Comment |
| --- | --- |
| Comparaison quotidienne | Chaque jour, sur 30 aéroports, les deux sources sont comparées route par route : trafic, compagnies présentes, retards et annulations. |
| Routes trop minces | Une route qui n'a pas assez de vols d'un côté est comptée à part. Elle n'est jamais comptée comme un accord. |
| Test du test | Comparaison sur des semaines entières, identiques pour les deux sources, et vérification que l'accord reste stable d'une semaine à l'autre. |

**b) Contrôle du 10/12/2026**

| Élément | Ce que j'ai fait |
| --- | --- |
| Échantillon | 9 routes tirées au sort. |
| Période | 14 jours, du 26/11 au 09/12/2026. |
| Chiffres comparés | 3 par route : les compagnies présentes sur 14 jours, le nombre de vols sur 7 jours et la part de la première compagnie. |
| Méthode | Chaque vol affiché est rapproché, un par un, d'un vol réellement observé. |
| Critères d'accord | Fixés avant la mesure, pour ne pas les ajuster au résultat. |
| Accès | Un compte séparé, créé pour ce contrôle, avec un nombre de requêtes plafonné. |
| Traçabilité | Les chiffres affichés à l'écran recalculés depuis la base, pour 12 routes. |

### 2.4 Le résultat

**a) Seconde source de vols, mesure refaite sur trois semaines**

| Chiffre comparé | Accord |
| --- | --- |
| Nombre de vols | Fort, et stable d'une semaine à l'autre |
| Compagnies présentes | Fort |
| Retards | Modéré |
| Annulations | Non comparables : jamais présentées comme vérifiées |

Le désaccord de 37 % venait du test, pas des données.

**b) Contrôle du 10/12/2026**

| Mesure | Résultat |
| --- | --- |
| Chiffres en accord avec les vols réellement effectués | 24 sur 27 |
| Compagnie en tête | la bonne sur 9 routes sur 9 |
| Chiffres affichés recalculés à l'identique depuis la base | 36 sur 36, sur 12 routes |

Sur les 9 routes contrôlées, la compagnie en tête affichée par EscapeGo est la bonne. Trois chiffres sur 27 présentent un
écart : ce contrôle m'a permis d'affiner le comptage des vols.

Aucun des 3 écarts ne vient du défaut d'heure d'hiver : il n'a touché aucun des aéroports de départ des 9 routes.

**Vols retrouvés, aéroport par aéroport**

Comment je compare : pour chaque aéroport, j'ai pris les vols de passagers enregistrés par EscapeGo sur les 08 et
09/12/2026. Je les ai recherchés un par un dans la source ouverte, par l'avion ou par l'indicatif radio du vol, au départ
du même aéroport et à une heure proche du départ prévu. Un vol compte comme retrouvé s'il y apparaît.

| Aéroport | Vols retrouvés | Détail |
| --- | --- | --- |
| Vilnius | 100 % | 49 sur 49 |
| Birmingham | 99,0 % | 101 sur 102 |
| Dublin | 96,2 % | 379 sur 394 |
| Lisbonne | 95,9 % | 418 sur 436 |
| Bergame | 94,4 % | 102 sur 108 |
| Rome | 93,6 % | 558 sur 596 |
| Trondheim | 91,0 % | 91 sur 100 |
| Zurich | 90,2 % | 513 sur 569 |
| Paris-Charles-de-Gaulle | 89,6 % | 821 sur 916 |
| Stockholm | 89,2 % | 357 sur 400 |
| Francfort | 88,8 % | 774 sur 872 |
| Istanbul | 80,8 % | 362 sur 448 |
| **Total, 12 aéroports** | **90,7 %** | **4 525 sur 4 990** |

Un vol non retrouvé n'est pas forcément une erreur : la source ouverte ne capte pas tous les vols. L'accord réel peut
donc être plus élevé. Ce contrôle vérifie que les vols enregistrés par EscapeGo ont bien eu lieu ; il ne mesure pas les
vols qu'EscapeGo aurait manqués.

## 3. Plan de recette

### 3.1 Scénarios

Ce plan indique, pour chaque critère, le test à réaliser et le résultat attendu. Sauf mention contraire, l'utilisateur est
connecté (CT-01).

| N° | Critère testé | Besoin | Étapes | Résultat attendu |
| --- | --- | --- | --- | --- |
| REC-01 | CS-01 – Toutes les routes suivies d'un aéroport sont visibles sur une page, avec tri et filtre. | BES-01 | 1. Rechercher un aéroport et choisir la suggestion. 2. Parcourir le catalogue. 3. Trier par chaque indicateur, puis cliquer une seconde fois. 4. Filtrer sur un type de marché, puis sur « Tout ». | Toutes les routes de l'aéroport sont sur une seule page, routes « Non classé » comprises. Le tri classe les routes ; le second clic inverse l'ordre. « Tout » réaffiche toutes les routes. |
| REC-02 | CS-02 – Une route opérée par une seule compagnie sur la période de référence est signalée comme monopole. | BES-03 | 1. Ouvrir un aéroport. 2. Trier par nombre d'opérateurs, ordre croissant. 3. Relever les routes à un seul opérateur sur 14 jours. | La colonne « Opérateurs sur 14 jours » affiche 1. Si la route n'est pas classée, « Monopole » remplace « Non classé ». |
| REC-03 | CS-03 – Chaque lecture affiche son niveau de confiance, ou « — » si la donnée est insuffisante. | BES-08 | 1. Ouvrir un aéroport. 2. Lire la colonne « Niveau de confiance » sur toutes les routes. 3. Ouvrir une route « Non classé ». | Chaque route affiche son niveau de confiance. Une donnée absente ou trop mince affiche « — », jamais 0. |
| REC-04 | CS-04 – Les 128 aéroports sont mis à jour deux fois par jour. | BES-12 | 1. Lire le rapport de fin de traitement de chacune des deux mises à jour du jour. 2. Ouvrir des aéroports de régions différentes et lire le bandeau de date. | Chaque rapport couvre les 128 aéroports. Une mise à jour en échec y est signalée. Le bandeau affiche la date des dernières données. |
| REC-05 | CS-05 – Un nouveau calcul sur les mêmes données donne les mêmes résultats. | BES-14 | 1. Figer les données enregistrées d'une journée. 2. Relancer le calcul sur ces données. 3. Comparer chaque indicateur au résultat enregistré. | Aucun écart : chaque indicateur est identique. |
| REC-06 | CS-06 – Un visiteur non connecté ne peut pas accéder à une donnée réservée. | BES-15 | 1. Se déconnecter. 2. Ouvrir AeroMarket, puis AeroDiscovery, puis AeroAudit. 3. Demander directement une donnée réservée, sans connexion. | Chaque module renvoie vers la page de connexion. La demande directe est refusée. |
| REC-07 | CS-07 – Aucune page publique ne nomme une source de données. | BES-16 | 1. Sans connexion, ouvrir chaque page publique : accueil, documentation des trois modules, pages légales. 2. Y chercher le nom de chaque source de données utilisée. | Aucune page publique ne nomme une source de données. |
| REC-08 | CA-01 – La fiche affiche les compagnies qui opèrent réellement la route, sans vol cargo ni doublon de partage de code. | BES-02 | 1. Ouvrir une route où des vols sont vendus en partage de code. 2. Lire la carte « Opérateurs ». 3. Comparer à une source ouverte de vols réellement effectués. | Seules les compagnies qui opèrent réellement la route sont listées. Aucun vol cargo, aucun doublon dû au partage de code. |
| REC-09 | CA-02 – La vulnérabilité est comprise entre 0 et 100 ; peu de vols observés, l'écran le signale. | BES-04 | 1. Ouvrir plusieurs routes, dont une avec peu de vols. 2. Lire la vulnérabilité dans le catalogue et dans la fiche. | La vulnérabilité est comprise entre 0 et 100. Sur une route avec peu de vols, le nombre de vols est affiché, ou le message « Données insuffisantes sur 14 jours. » apparaît. |
| REC-10 | CA-03 – La tendance de capacité est comprise entre −100 et +100 ; une capacité estimée porte la mention « Capacité estimée ». | BES-05 | 1. Ouvrir plusieurs routes. 2. Lire la tendance de capacité dans la carte « Scores de la route ». | La tendance est comprise entre −100 et +100. Une capacité estimée porte la mention « Capacité estimée ». |
| REC-11 | CA-04 – Une route a le même type de marché dans le catalogue et dans sa fiche. | BES-06 | 1. Relever le type de marché de plusieurs routes dans le catalogue. 2. Ouvrir chaque route. 3. Lire la carte « Classification ». | Le type de marché est identique dans le catalogue et dans la fiche. |
| REC-12 | CA-05 – Avec un filtre sur un type de marché, seules les routes de ce type s'affichent, et leur nombre correspond au bouton. | BES-06 | 1. Ouvrir un aéroport. 2. Noter le nombre affiché sur le bouton d'un type de marché. 3. Cliquer ce bouton. 4. Compter les routes affichées. | Seules les routes de ce type s'affichent. Leur nombre est celui du bouton. |
| REC-13 | CA-06 – Les prix s'affichent par compagnie et sont présentés comme indicatifs ; sans prix, un message l'indique. | BES-07 | 1. Ouvrir une route qui a des prix. 2. Lire la carte « Prix du dernier relevé ». 3. Ouvrir une route sans prix. | Les prix s'affichent par compagnie et sont présentés comme indicatifs. Sans prix : « Prix non disponibles pour cette route ». |
| REC-14 | CA-07 – Quand une route change de type de marché, une seule alerte apparaît pour ce changement. | BES-09 | 1. Ouvrir le panneau « Alertes marché · 24h » d'un aéroport. 2. Repérer un changement de type de marché. 3. Revenir après la mise à jour suivante. | Le changement apparaît dans une seule alerte. Il n'est pas répété à la mise à jour suivante. |
| REC-15 | CA-08 – Lors d'un changement d'heure, la période affichée reste la même pour tous les aéroports. | BES-13 | 1. Le lendemain d'un changement d'heure, ouvrir des aéroports situés dans des fuseaux horaires différents. 2. Lire le bandeau de date. | Le bandeau affiche la même date pour tous les aéroports. La période lue est la même journée, malgré le changement d'heure. |

### 3.2 Résultats mesurés

| Scénario | Date | Contrôle | Résultat | Statut |
| --- | --- | --- | --- | --- |
| REC-04 | Du 13/07 au 12/08/2026 | Suivi des mises à jour des 128 aéroports | 61 mises à jour, sans erreur d'exécution | Conforme |
| REC-05 | 01/10/2026 | Nouveau calcul des résultats de septembre | 394 292 lignes recalculées, aucun écart | Conforme |
| REC-08 | 10/12/2026 | Comparaison de 9 routes avec des vols réellement effectués | Compagnie en tête exacte sur 9 routes sur 9 ; 24 chiffres sur 27 en accord | Conforme avec réserve |

La réserve porte sur les 3 chiffres en écart, signalés en partie 2.4.

## 4. Traçabilité

| Besoin | Règles de gestion | Critère | Scénario |
| --- | --- | --- | --- |
| BES-01 Catalogue d'un aéroport | RG-01, RG-02, RG-03, RG-04, RG-05, RG-15 | CS-01 | REC-01 |
| BES-02 Fiche d'une route | RG-06, RG-07 | CA-01 | REC-08 |
| BES-03 Concurrence | RG-07, RG-08, RG-09 | CS-02 | REC-02 |
| BES-04 Fragilité | RG-10, RG-24 | CA-02 | REC-09 |
| BES-05 Offre | RG-11, RG-12, RG-14 | CA-03 | REC-10 |
| BES-06 Type de marché | RG-03, RG-05, RG-13, RG-14, RG-15 | CA-04, CA-05 | REC-11, REC-12 |
| BES-07 Prix | RG-16, RG-17 | CA-06 | REC-13 |
| BES-08 Confiance | RG-12, RG-18, RG-19, RG-24 | CS-03 | REC-03 |
| BES-09 Alertes | RG-20, RG-25 | CA-07 | REC-14 |
| BES-12 Actualisation | RG-21, RG-26 | CS-04 | REC-04 |
| BES-13 Période commune | RG-08, RG-21, RG-27 | CA-08 | REC-15 |
| BES-14 Contrôles | — | CS-05 | REC-05 |
| BES-15 Accès protégés | RG-22, RG-28 | CS-06 | REC-06 |
| BES-16 Documentation publique | RG-23 | CS-07 | REC-07 |

BES-14 ne fait pas partie des besoins couverts par les spécifications d'AeroMarket : il n'a donc pas de règle de
gestion dans ce tableau.

## 5. Glossaire

Les termes du métier sont définis dans le glossaire du cahier des charges. Ce document y ajoute :

| Terme | Définition |
| --- | --- |
| Prompt | Consigne écrite donnée à un assistant IA, pour décrire le travail attendu et ses limites. |
| Rejeu | Nouveau calcul sur les mêmes données, pour comparer les résultats avant et après un changement. |
| Tâche planifiée | Traitement qui se lance seul, à heures fixes, sans intervention humaine. |
