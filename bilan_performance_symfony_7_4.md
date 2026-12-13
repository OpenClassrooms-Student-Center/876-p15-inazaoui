# Bilan d'Audit et d'Optimisation des Performances — Application Symfony 7.4

## 1. Périmètre, Outils et Métriques d'Audit

### 1.1 Outils de diagnostic sélectionnés

- **Symfony Profiler (et Web Debug Toolbar) — Analyse côté serveur :** Indispensable pour disséquer le cycle de vie d'une requête HTTP au sein du framework. Il permet d'isoler le temps passé dans l'initialisation du noyau, le routage, le rendu Twig et les appels à l'ORM Doctrine, tout en mesurant l'empreinte mémoire exacte du processus PHP.

- **Chrome DevTools (onglet Network) et Lighthouse — Analyse côté client :** Complémentaire au Profiler, cet environnement évalue l'expérience utilisateur réelle (rendu visuel, chargement des ressources statiques, cascade réseau) selon les standards web modernes (Core Web Vitals) dans des conditions reproductibles.

### 1.2 Métriques suivies et justifications

| Métrique                             | Côté             | Outil de mesure          | Justification du choix                                                                                                                             |
| ------------------------------------ | ---------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **TTFB** _(Time To First Byte)_      | Serveur / Réseau | Lighthouse / Network     | Mesure la réactivité globale du serveur (exécution PHP + base de données + latence réseau) avant le début de la réception du HTML.                 |
| **Temps d'exécution Symfony**        | Serveur          | Profiler _(Performance)_ | Isole le coût pur du traitement applicatif PHP/Symfony, indépendamment du temps de téléchargement des médias côté navigateur.                      |
| **Nombre de requêtes SQL**           | Serveur          | Profiler _(Doctrine)_    | Indicateur clé de la santé architecturale des accès aux données ; permet de détecter immédiatement les problèmes de requêtes `N+1`.                |
| **Temps cumulé SQL**                 | Serveur          | Profiler _(Doctrine)_    | Évalue l'efficacité des requêtes (indexation, jointures, volume rapatrié) et la charge imposée au SGBD.                                            |
| **Pic de mémoire PHP**               | Serveur          | Profiler _(Performance)_ | Mesure l'empreinte RAM maximale par requête (critique lors de l'hydratation d'objets Doctrine) pour garantir la tenue en charge du serveur.        |
| **LCP** _(Largest Contentful Paint)_ | Client           | Lighthouse               | Indicateur Core Web Vital majeur reflétant la vitesse d'affichage perçue par l'utilisateur (rendu du plus grand élément visible dans le viewport). |
| **Poids total de la page**           | Client           | Lighthouse / Network     | Impacte directement le temps de téléchargement sur réseaux contraints, la consommation de bande passante et les coûts d'hébergement.               |
| **Nombre de requêtes HTTP**          | Client           | Lighthouse / Network     | Évalue le parallélisme réseau et la fragmentation des ressources (scripts, feuilles de style, polices, images).                                    |

### 1.3 Échantillon des pages représentatives

1. **Page d'accueil (`/`) :** Vitrine principale de l'application ; détermine la première impression utilisateur et le chargement initial du socle d'assets communs.

2. **Page Invités (`/guests`) :** Page critique sur le plan de la logique métier et de l'accès aux données (liste volumineuse sollicitant fortement la base de données).

3. **Page Portfolio d'un invité (`/guest/{id}`) :** Page riche en contenu visuel combinant requêtes relationnelles et affichage d'une galerie photo étendue.

4. **Page Portfolio global (`/portofolio`) :** Page la plus lourde en ressources multimédias, idéale pour valider les stratégies de chargement différé des images.

## 2. Protocole Méthodologique

Pour garantir la fiabilité et la reproductibilité des mesures avant et après optimisation, un protocole strict a été appliqué :

- **Neutralisation des biais d'instrumentation :** L'extension **XDebug** a été systématiquement désactivée lors des campagnes de mesure afin d'éviter la surcharge artificielle du moteur Zend (qui peut multiplier les temps d'exécution PHP par 2 à 5).

- **Séparation des environnements selon la nature de la métrique :**
    - **Environnement de production (`APP_ENV=prod`, `APP_DEBUG=0`)** pour les métriques orientées client et réseau (**TTFB, LCP, Poids total, Requêtes HTTP**). Le conteneur de services compilé et l'absence de collecte de profilage reflètent fidèlement les performances réelles en production.

    - **Environnement de développement (`APP_ENV=dev`)** pour les métriques internes (**Temps Symfony, Requêtes SQL, Temps SQL, Mémoire PHP**), seules accessibles via l'instrumentation du Profiler. Bien que les temps absolus incluent le coût du Profiler, leur variation relative reste parfaitement représentative.

- **Neutralisation du cache navigateur et des extensions :** Les tests Lighthouse et Network ont été exécutés en **navigation privée** (sans extensions tierces) en profil **Desktop**, avec l'option **Disable cache** activée dans les DevTools.

- **Stabilisation statistique par la médiane :** Chaque page a été mesurée **5 fois consécutives**. La **médiane** a été retenue comme valeur de référence afin d'éliminer l'impact des micro-latences ponctuelles du système d'exploitation ou du disque (cold start vs warm cache).

## 3. Optimisations Transverses (Socle Applicatif)

Avant de traiter les goulots d'étranglement spécifiques à chaque route, une refonte du socle technique a été menée sur l'ensemble du site :

- **Migration vers Symfony AssetMapper :** Remplacement de la gestion classique des assets par le composant natif `AssetMapper` et adaptation des templates Twig. Cette approche légère et sans étape de build assure le versionnement automatique des fichiers (cache busting par hash) ainsi que le chargement natif via Importmap.

- **Hébergement local des dépendances tierces (Bootstrap & Police DM Mono) :** Rapatriement en local des fichiers CSS/JS de Bootstrap et des fichiers de police `DM Mono` (précédemment servis via CDN externes).
    - _Bénéfices :_ Suppression des résolutions DNS tierces, élimination des négociations TLS supplémentaires, maîtrise totale de la politique de cache HTTP et conformité stricte au RGPD (aucune fuite d'adresse IP vers des serveurs tiers).

- **Activation de la compression HTTP (`mod_deflate` / Gzip) :** Activation de la compression serveur sur les ressources textuelles (HTML, CSS, JavaScript, SVG, JSON), réduisant drastiquement le volume transféré sur le réseau pour le code source et les feuilles de style.

## 4. Analyse Détaillée par Page

### 4.1 Page d'Accueil (`/`)

#### Tableau comparatif des mesures

| Métrique                      | Unité | Médiane Avant | Médiane Après | Gain        |
| ----------------------------- | ----- | ------------- | ------------- | ----------- |
| **TTFB**                      | ms    | 168,0         | 162,0         | **-3,6 %**  |
| **Temps d'exécution Symfony** | ms    | 481,0         | 370,0         | **-23,1 %** |
| **Requêtes SQL**              | nb    | 0             | 0             | —           |
| **Temps cumulé SQL**          | ms    | 0,0           | 0,0           | —           |
| **Pic de mémoire PHP**        | Mo    | 24,0          | 24,0          | 0,0 %       |
| **LCP**                       | s     | 0,59          | 0,31          | **-47,5 %** |
| **Poids total de la page**    | Ko    | 6 400,0       | 97,0          | **-98,5 %** |
| **Requêtes HTTP**             | nb    | 9             | 9             | 0,0 %       |

#### Constats, diagnostic et actions

- **Constat & Cause :** L'audit initial a révélé un poids total critique de **6,4 Mo** pour une page purement statique (0 requête SQL). L'analyse réseau a identifié une image décorative au format JPEG pesant à elle seule **6,2 Mo** (résolution native surdimensionnée par rapport à son conteneur d'affichage).

- **Action menée :** Redimensionnement de l'image aux dimensions réelles d'affichage et conversion au format moderne **WebP**, réduisant le poids du fichier de **6,2 Mo à 27,2 Ko** (soit une division par \~230).

- **Impact croisé :** Au-delà de la chute spectaculaire du poids total (**-98,5 %**), cette action combinée au rapatriement local des assets divise presque par deux le **LCP** (passant de 0,59 s à **0,31 s**).

### 4.2 Page Invités (`/guests`)

#### Tableau comparatif des mesures

| Métrique                      | Unité | Médiane Avant | Médiane Après | Gain        |
| ----------------------------- | ----- | ------------- | ------------- | ----------- |
| **TTFB**                      | ms    | 633,0         | 275,0         | **-56,6 %** |
| **Temps d'exécution Symfony** | ms    | 788,0         | 489,0         | **-37,9 %** |
| **Requêtes SQL**              | nb    | 101           | 1             | **-99,0 %** |
| **Temps cumulé SQL**          | ms    | 99,09         | 10,97         | **-88,9 %** |
| **Pic de mémoire PHP**        | Mo    | 36,0          | 28,0          | **-22,2 %** |
| **LCP**                       | s     | 0,69          | 0,46          | **-33,3 %** |
| **Poids total de la page**    | Ko    | 91,0          | 90,0          | \-1,1 %     |
| **Requêtes HTTP**             | nb    | 7             | 7             | 0,0 %       |

#### Constats, diagnostic et actions

- **Constat & Cause :** Un TTFB dégradé (**633 ms**) et un pic mémoire élevé (**36 Mo**) malgré une page très légère en transfert réseau (91 Ko). Le Profiler Doctrine a mis en évidence un problème classique de **requêtes `N+1` (101 requêtes)** provoqué par le chargement paresseux (_lazy loading_) : 1 requête récupérait les 100 invités, puis l'itération dans le template Twig déclenchait 1 requête supplémentaire par invité pour accéder à ses médias associés, tout en hydratant 100 grappes d'entités complètes en mémoire.

- **Action menée :** Refactorisation de la requête DQL dans le Repository via une jointure ciblée (`LEFT JOIN`) couplée à une projection directe vers un **DTO (`GuestSummary`)**.

- **Impact croisé :**
    - Suppression de **99 % des allers-retours base de données** (passage de 101 à **1 seule requête**) et chute de **88,9 %** du temps cumulé SQL.

    - L'utilisation d'un DTO léger plutôt que d'entités Doctrine complètes évite de garder en mémoire des objets complets suivis par Doctrine pour d'éventuelles modifications, et réduit l'empreinte mémoire de **22,2 %** (36 Mo à 28 Mo).

    - Le **TTFB chute de 56,6 %** (275 ms), entraînant mécaniquement une amélioration de **33,3 % du LCP** côté client.

### 4.3 Page Portfolio d'un Invité (`/guest/{id}`)

#### Tableau comparatif des mesures

| Métrique                      | Unité | Médiane Avant | Médiane Après | Gain        |
| ----------------------------- | ----- | ------------- | ------------- | ----------- |
| **TTFB**                      | ms    | 288,0         | 283,0         | \-1,7 %     |
| **Temps d'exécution Symfony** | ms    | 502,0         | 453,0         | **-9,8 %**  |
| **Requêtes SQL**              | nb    | 2             | 2             | 0,0 %       |
| **Temps cumulé SQL**          | ms    | 4,79          | 4,33          | \-9,6 %     |
| **Pic de mémoire PHP**        | Mo    | 28,0          | 28,0          | 0,0 %       |
| **LCP**                       | s     | 0,52          | 0,48          | **-7,7 %**  |
| **Poids total de la page**    | Ko    | 11 200,0      | 2 500,0       | **-77,7 %** |
| **Requêtes HTTP**             | nb    | 57            | 16            | **-71,9 %** |

#### Constats, diagnostic et actions

- **Constat & Cause :** La couche serveur est déjà saine (2 requêtes SQL en moins de 5 ms), mais la page imposait le téléchargement immédiat de **11,2 Mo** répartis sur **57 requêtes HTTP**. La majorité de ces photographies se situe sous la ligne de flottaison (_below the fold_) et saturait inutilement la bande passante dès l'ouverture de la page.

- **Action menée :** Implémentation du chargement différé natif (`loading="lazy"`) dans les boucles d'affichage Twig **à partir de la 4ᵉ image**. Les 3 premières images (visibles immédiatement dans le viewport) conservent un chargement prioritaire (`eager`), préservant ainsi le LCP.

- **Impact croisé :** Le nombre de requêtes HTTP initiales chute de **71,9 %** (57 à 16 requêtes) et le volume téléchargé au chargement diminue de **77,7 %** (passant de 11,2 Mo à 2,5 Mo), tout en améliorant légèrement le LCP (**0,48 s**).

### 4.4 Page Portfolio Global (`/portofolio`)

#### Tableau comparatif des mesures

| Métrique                      | Unité | Médiane Avant | Médiane Après | Gain        |
| ----------------------------- | ----- | ------------- | ------------- | ----------- |
| **TTFB**                      | ms    | 298,0         | 275,0         | **-7,7 %**  |
| **Temps d'exécution Symfony** | ms    | 506,0         | 493,0         | \-2,6 %     |
| **Requêtes SQL**              | nb    | 3             | 2             | **-33,3 %** |
| **Temps cumulé SQL**          | ms    | 5,87          | 3,34          | **-43,1 %** |
| **Pic de mémoire PHP**        | Mo    | 28,0          | 28,0          | 0,0 %       |
| **LCP**                       | s     | 0,50          | 0,47          | **-6,0 %**  |
| **Poids total de la page**    | Ko    | 14 100,0      | 2 400,0       | **-83,0 %** |
| **Requêtes HTTP**             | nb    | 54            | 16            | **-70,4 %** |

#### Constats, diagnostic et actions

- **Constat & Cause :** Page la plus lourde de l'application avant optimisation avec **14,1 Mo** transférés au chargement initial sur **54 requêtes HTTP**, causé par le chargement simultané de l'intégralité de la galerie photo hors écran.

- **Action menée :** Application de la même stratégie de _lazy loading_ sélectif à partir de la 4ᵉ photographie, couplée à l'optimisation de la requête SQL principale (suppression d'une requête redondante, passant de 3 à 2 requêtes).

- **Impact croisé :** Gain de **83,0 %** sur le poids initial de la page (économie de **11,7 Mo** dès l'affichage initial) et réduction de **70,4 %** des requêtes HTTP, maintenant un LCP sous la barre des 0,5 seconde (**0,47 s**).

## 5. Synthèse Globale des Gains

Cette première phase d'optimisation adresse avec succès les trois axes majeurs de la performance web :

1. **Performance Réseau & Poids des pages (Front-end) :** Réduction spectaculaire de la bande passante consommée au chargement initial (**-98,5 %** sur l'accueil, **-77,7 %** à **-83,0 %** sur les galeries) grâce au format WebP, à la compression HTTP et au _lazy loading_ raisonné.

2. **Efficacité Base de Données & Mémoire (Back-end) :** Éradication des requêtes `N+1` sur les listes volumineuses (**-99 %** de requêtes SQL sur `/guests`) via l'usage de jointures et de DTOs, réduisant le TTFB de plus de moitié.

3. **Expérience Utilisateur (Core Web Vitals) :** L'ensemble des pages testées affiche désormais un **LCP inférieur à 0,50 s** (bien en deçà du seuil recommandé de 2,5 s par Google) et un **TTFB inférieur à 285 ms**, garantissant une navigation quasi instantanée.
