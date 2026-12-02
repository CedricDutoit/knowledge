# Standard d’interface utilisateur

**Identifiant :** DSI-03.2-1808  
**Version :** 3.4  
**Date :** 26.09.2025  
**Classification :** Public  
**Statut :** Validé  
**Pages :** 12  
**PDF source :** `03.2 Directive Standard d'interface utilisateur.pdf`  
**SHA-256 :** `ae08218223e7127a7f1516d47e6ca4a126cc7c18fb7ea4511b633d05949534a3`

Note de conversion (hors texte officiel) : transcription automatique, sans synthèse ni actualisation. Les blocs à colonnes conservent la disposition du PDF ; les sauts de ligne et césures peuvent subsister. Les images de référence ne sont pas des transcriptions textuelles. Le PDF officiel prévaut.

## Page 1 / 12

```text
Direction des systèmes d’information
Avenue de Longemalle 1, CH-1020 Renens
www.vd.ch – T 41 21 316 26 00




                                                                                        DIRECTIVE



                                           STANDARD D'INTERFACE
                                                    UTILISATEUR




               Classification :   Public
               Public cible :     Collaborateurs DGNSI + Fournisseurs

               Propriétaire :     Responsable de l’entité Intégration (ACT-INT)
               Identifiant :      DSI-03.2-1808
               Statut :           Validé
               Version & Date : 3.4 du 26.09.2025
               Révision :         Annuelle
               Emplacement :      Référentiel documentaire DGNSI
               Fichier :          03.2 directive standard d'interface utilisateur.doc
```

## Page 2 / 12

```text
                                                                                                 HISTORIQUE
REVISION                       Version Date                Auteur(s)          Description
                                                                              (Adoption = avec référence au PV de décision)
                               0.1         28.05.2015      R. Gil             Création du document

                               0.9         01.06.2015      R. Gil             Version préliminaire du document

                               1.0         15.07.2015      R. Gil             Inclusion commentaires groupe architectes

                               1.1         05.01.2016      W. Reinhardt       Petites corrections générales

                               1.2         15.02.2016      DVN                Retouche de forme

                               2.0         06.04.2016      R. Gil             Intégration des remarques U-SSI

                               2.0         12.04.2016      DPT                Adoption CODIR

                               2.01        30.01.2016      DPT                Classification = Public

                               2.1         06.04.2016      R. Gil             Ajouter chapitre CMS TYPO3

                               2.2         30.05.2017      R. Gil             Suppression du chapitre TYPO3 parce qu’il est plus
                                                                              applicable.     Ajout  chapitre   des    versions.
                                                                              Remplacement du chapitre testabilité par chapitre
                                                                              outils de développement.
                               2.21        18.05.2018      R. Gil             Actualisation du document source avec les
                                                                              changements internes. Remplacement de AngularJS
                                                                              par Angular.
                               3.0         18.02.2021      B. Duhr            Suppression des références à KendoUI, usabilis, ajout
                                                                              de recommandations sur les composants complexes
                                                                              et librairies tierces.
                               3.1         26.10.2021      B. Duhr            Ajout       de      recommandations      concernant
                                                                              l’indentification des éléments HTML
                               3.2         06.04.2022      B. Duhr            Modification des références aux directives SA1025 et
                                                                              SX3028
                               3.3         12.12.2022      B. Duhr            Abandon progressif de yarn au profit de npm
                                                           M. Siggen
                               3.4         26.09.2025      B. Duhr            Navigateurs
```

## Page 3 / 12

```text
                                                            TABLE DES MATIERES
                    1      INTRODUCTION                                                      4
                    2      EXIGENCES                                                      5
                           2.1   Préambule                                                5
                           2.2   Architecture Applicative                                 5
                                 2.2.1 Application non complexe                           6
                                 2.2.2 Application complexe                               6
                                 2.2.3 Support de PrimeNG                                 7
                           2.3   Ressources de style                                      7
                           2.4   Composants                                               9
                                 2.4.1 Application non complexe                           9
                                 2.4.2 Application complexe                               9
                           2.5   Navigateurs cibles                                       9
                           2.6   Accessibilité                                            9
                           2.7   Tests unitaires et d’intégration                        10
                           2.8   Identification pérenne des élements HTML                10
                           2.9   Outils de développement                                 10
                           2.10  Versions                                                10
                           2.11  Sécurité                                                11
                           2.12  Restriction WEB                                         11
                           2.13  Mode Offline                                            11
                    3      INDICATEURS DE PERFORMANCE ET MÉTRIQUES DE CONTRÔLE          12
```

## Page 4 / 12

### 1 INTRODUCTION

```text
OBJECTIFS                           Ce document présente les règles, conventions, recommandations pour le
                                    nommage, la définition et l’utilisation de technologies pour le développement
                                    de la couche graphique des applications WEB. L’objectif étant d’améliorer
                                    l’uniformatisation de la présentation graphique et ergonomique des
                                    applications, la réutilisation des connaissances, et des ressources.
```

```text
DOMAINE D’APPLICATION               Développements spécifiques sur les applications WEB réalisés par l’Etat de
                                    Vaud ou un fournisseur externe.
```

```text
PUBLIC CIBLE                        Collaborateurs et fournisseur de solutions informatiques
```

```text
VALIDITE                            Après validation par le CDIR DGNSI
```

```text
REFERENCES
                           [1]      DSI-03.2-1800          Directive Standard Développements Spécifiques
                           [2]      DSI-03.2-1608          Directive Standards technologiques
                           [3]      DSI-05.2-SX3028        Sécurité dans les développements et acquisitions
```

```text
DEFINITIONS
                      AdmCV         Administration Cantonale Vaudoise
                       DGNSI        Direction générale du numérique et des systèmes d’information
                        DSOL        Direction des Solutions
                           CEI      Centre d’exploitation informatique
                       WACG         Web Application Content Guidelines
                   WAI-ARIA         Accessible Rich Internet Applications
                      OWASP         Open Web Application Security Project
                          IHM       Interface homme machine
                        HTML        Hypertext Markup Language
                          CSS       Cascading Style Sheets
                            JS      JavaScript
                          LTS       Long Time Support
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4e405212-9b59-420d-8d77-3af8ad2bd515/03.2+Directive+Standard+Developpements+Specifiques.doc
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/5a42767f-baeb-496c-9fec-9ff2506e063a/03.2+Directive+Standards+technologiques.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/3c0c6ff3-f8f3-4e9f-9372-5bbd7a035ac7/05.2+Directive+S%c3%a9curit%c3%a9+dans+les+d%c3%a9veloppements+et+acquisitions_SX3028.pdf

## Page 5 / 12

### 2 EXIGENCES

#### 2.1 Préambule

Nous utilisons le terme couche de présentation pour rassembler toutes les technologies qui sont
utilisées au sein de la DGNSI pour implémenter l’IHM des applications WEB (HTML, CSS, JS). Pour les
applications qui ne seront pas implémentées avec ces technologies une lettre d’exception devra être
produite. (Voir 2.8 Restriction WEB)

L’objectif de ce standard est d’éviter que chaque équipe de projet, ou fournisseur externe puisse
choisir des technologies diverses et incohérentes pour implémenter l’IHM se basant sur des critères
ponctuels, localisés et en désaccord avec la stratégie de la DGNSI.

La DGNSI a comme orientation stratégique de maitriser les risques et les couts associés au
développement ainsi qu’à la maintenance des applications informatiques qui sont mises au service
des usagers. Dans son orientation stratégique, il y a aussi la nécessité de faire face aux besoins de
mobilité et de nouveaux appareils.

La grande diversité entre les approches technologiques des IHM ne permettent pas la réutilisation
des connaissances, impactent la maintenabilité et la sécurité de notre patrimoine applicatif ce qui
participe à l’augmentation des couts et des risques.

Le résultat est que les utilisateurs qui doivent interagir avec plusieurs applications au sein de la ACV
sont confrontés à des IHM qui varient dans leurs modes de fonctionnement et dans leurs
présentations.

Cela oblige à un effort cognitif additionnel du point de vue des utilisateurs, mais aussi des coûts
supplémentaires de la part de la DGNSI avec des besoins de formation additionnels. Ces coûts ont
comme origine la faible maitrise technologique et le partage limité des compétences des
développeurs ainsi qu’une gestion des risques au niveau du support qui augmente exponentiellement
avec chaque application développée.

#### 2.2 Architecture Applicative

Du point de vue fonctionnel, il existe une grande diversité de besoins dans nos applications. Cette
diversité oblige à créer plusieurs catégories d’applications pour proposer une approche adéquate.
Selon leurs exigences les applications sont divisées en deux grandes catégories. Chaque
développement devra s’inscrire dans une de ces catégories et remplir ses exigences.
Les exigences sont exprimées en termes de contraintes et choix technologiques qui doivent être faits
par les équipes de projet pour élaborer les solutions.
Comme la diversité des besoins rend l’adoption d’un standard unique inefficient, une
recommandation de standardisation par catégorie d’application est choisie :

## Page 6 / 12

```text
                                                                                                         Client
      Client                                                                   View                  Desktop/Mobile
  Desktop/Mobile
                                      View
                                                                                                     HTML/Javascript
  HTML/Javascript
```

```text
                      HTML/JSON                                             Controller
```

```text
                                   Controller                                            HTML/JSON
```

```text
            Serveur
                                                                                                     Serveur
                                      Model                                    Model
```

```text
                          Application non complexe                     Application complexe
```

Figure 1 Catégorie d'application WEB

Pour cette directive, les catégories simple et moyenne sont groupées dans une seule
recommandation de standard, que nous appelons catégorie non complexe. La catégorie complexe a
ses propres recommandations spécifiques.
Néanmoins, toutes les catégories doivent respecter certaines contraintes. Les contraintes générales
sont les suivantes :
- Le format d’échange HTML est le HTML5.

##### 2.2.1 Application non complexe

Dans cette catégorie, nous avons toutes les applications qui ont comme objectif principal la
présentation d’information, mais qui peuvent aussi avoir certains besoins au niveau de l’interactivité
avec l’utilisateur comme la sélection ou l’édition des informations.

Comme exemple, nous avons les formulaires avec des fonctionnalités interactives au niveau de
sélection ou validation d’information, mais avec une structure encore de page HTML utilisant du
JavaScript pour manipuler le DOM. L’interaction avec le serveur est limitée à la soumission de
formulaire HTML.

Pour cette catégorie d’applications le framework choisi pour le layout HTML de l’application et les
règles de style CSS doit être Bootstrap.

Pour le développement de la fonctionnalité côté client, validation, manipulation du DOM, le
framework choisi est Angular.

##### 2.2.2 Application complexe

Visuel de référence (page originale 6, y compris les couleurs et figures) :

![Page 6 — DSI-03.2-1808](assets/DSI-03.2-1808/page-006.png)

## Page 7 / 12

Dans cette catégorie nous avons toutes les applications qui ont des besoins complexes au niveau de
la présentation et de l’édition de l’information. On y trouvera aussi toutes les applications SPA,
(Single Page App) et les applications complexes de type AJAX qui ont des interactions importantes
entre le navigateur et le serveur.

En outre cette catégorie est caractérisée par des besoins de présentation complexe, comme des
composants graphiques de type tableau dynamique, diagramme, etc.

Pour cette catégorie d’applications le framework choisi pour le layout HTML les règles de style CSS
doit être Bootstrap.

Pour le développement des traitements côté client (validation, manipulation du DOM, …) le
framework choisi est Angular. https://angular.io/

Pour les composants graphiques complexes, comme tableau dynamique, diagramme, le framework
de composants recommandé est PrimeNG.

##### 2.2.3 Support de PrimeNG

PrimeNG est un framework open-source qui peut être utilisé gratuitement.

La société PrimeTek fournit du support pour le framework.

Après analyse, nous ne contractons pas de support :

Il y a déjà pléthore de documentation sur le Net

Les développeurs n’ont pas le réflexe d’appeler le support mais cherchent (et trouvent) eux-
mêmes

Il n’y a en général pas d’urgence sur la résolution de ce genre de problèmes étant dans une
phase de réalisation

#### 2.3 Ressources de style

Les ressources de style sont toutes les ressources graphiques numériques qui représentent l’image de l’Etat de
Vaud, comme les images associées au logo ou aux icônes, et une palette de couleurs officielles et les feuilles
de style associées (CSS) pour le développement des applications WEB. L’implémentation de la Charte
Ergonomique et Graphique est réalisée avec ces ressources.
Ces ressources sont disponibles dans un SVCS (Source Versioning Control System) hébergé à la DGNSI. Les
feuilles de style avec leurs règles surchargent les feuilles du framework Bootstrap. Les applications devront
faire l’inclusion des feuilles de style Bootstrap-Foehn.
Pour les applications en production, ces feuilles de style et ressources sont disponibles sur un serveur de
ressources statiques. Les applications WEB doivent les utiliser par références (URL), sans les embarquer dans
l’application.

## Page 8 / 12

Comme les frameworks proposés ont le support nécessaire pour faire du design responsive, par omission, la
recommandation est que les applications doivent être adaptatives, de sorte qu’elles puissent supporter
plusieurs layouts adaptés aux terminaux mobiles et tablettes.
Les exceptions aux layouts adaptatives sont permises dans les cas où les applications possèdent des formulaires
complexes et que l’utilisation sur mobile et tablette ne soit pas envisagée par le service bénéficiaire.

## Page 9 / 12

#### 2.4 Composants

Ce chapitre fournit des contraintes en termes de composants graphiques, qui peuvent être utilisés dans les
applications (comme bouton, champs de texte, sélection multiple, etc.)

##### 2.4.1 Application non complexe

Dans les applications non-complexes, les composants graphiques qui peuvent être utilisés sont les composants
Bootstrap. Pour plus d’information, consulter : http://getbootstrap.com/components/
L’introduction d’Angular, n’introduit pas de nouveaux composants par rapport aux applications simples, mais la
manipulation du DOM, et la validation de la soumission des informations sont réalisées par des contrôleurs, au
lieu des composants Bootstrap.

##### 2.4.2 Application complexe

Dans les applications complexes, où les besoins dépassent largement les composants fournis dans Bootstrap, le
framework PrimeNG fournit des composants qui répondent à la plupart des besoins non couverts par HTML5.
L’utilisation de PrimeNG est fortement recommandée pour couvrir ces besoins exceptionnels. Si toutefois un
composant complexe dont le besoin n’est pas couvert par PrimeNG est nécessaire, une validation de
l’utilisation de ce composant doit être demandée à l’équipe ACT-INT. Elle évaluera le composant, son coût, et
sa maintenabilité à moyen ou long terme (suivi des versions d’angular particulièrement).

#### 2.5 Navigateurs cibles

Pour les applications de la cyberadministration, les versions des navigateurs supportés sont
disponibles ici.
Pour les applications dédiées au personnel interne, le navigateur qui doit être supporté est Firefox
ESR. Voir la directive des standards technologiques.

#### 2.6 Accessibilité

L’accessibilité des applications doit respecter les normes W3C dans ce domaine.
Pour les applications dans les catégories non-complexes, la norme d’accessibilité est le WACG (Web Content
Accessibility Guidelines) 2.0 (http://www.w3.org/TR/2008/REC-WCAG20-20081211/)
Pour les applications complexes, les normes d’accessibilité sont le WACG (Web Content Accessibility
Guidelines) 2.0 et le WAI-ARIA (Accessible Riche Internet Applications) 1.0.
(http://www.w3.org/TR/2014/REC-wai-aria-20140320/).
Le niveau de conformité avec les normes est le « AA » http://www.w3.org/TR/WCAG20/#conformance.

Liens PDF (annotations de la page) :

- http://getbootstrap.com/components/
- https://www.vd.ch/toutes-les-autorites/departements/departement-des-infrastructures-et-des-ressources-humaines-dirh/direction-generale-du-numerique-et-des-systemes-dinformation-dgnsi/prestakit-sdk-pour-le-developpement-des-prestations-en-ligne/
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/5a42767f-baeb-496c-9fec-9ff2506e063a/03.2+Directive+Standards+technologiques.pdf

## Page 10 / 12

#### 2.7 Tests unitaires et d’intégration

Voir section 2.7 dans la [1] DSI-03.2-1800 « Directive Standard Développements Spécifiques».

#### 2.8 Identification pérenne des élements HTML

Afin de faciliter l’automatisation des tests, il convient de prendre en compte les points suivants vis-à-vis de
l’identification des éléments HTML
- Les objets doivent pouvoir être identifiés de façon unique (par ex. attribut id associé aux éléments HTML
constituants la page)
- L’identifiant de l’objet doit être pérenne (pas de changement de valeur au cours du temps ni d’un
environnement à l’autre)
- Assurer que les pages puissent indiquer à quels moments la page est complètement chargée ou en train
de charger (ex. avec la présence d’un « spinner » ou un « loader ») et qu’il soit indiqué dans la
documentation

#### 2.9 Outils de développement

L’évolution de la construction des applications Javascript, a été accompagnée d’une croissance des outils de
développement. Avec cette croissance, l’utilisation de ces outils avec un degré de maturité variable pose des
risques de maintenance. Pour mitiger ces risques de maintenance, nous recommandons une collection d’outils
pour réaliser des applications Javascript à la DGNSI.
Cette collection n’est pas exclusive, dans le sens qu’elle représente un ensemble minimal. Si le projet a
besoins d’outils additionnels, ils ne sont pas exclus.

```text
La collection d’outils de développement pour le développement Javascript est la suivante :
    • Environnement d’exécution NodeJS version LTS au moment de la livraison
    • Gestion des dépendances : NPM associé à la version LTS de NodeJS est privilégié. Yarn version 1.x
       reste disponible à la DGNSI, mais sera abandonné prochainement.
    • Développement Angular
            o      CLI, Serve, Bundle and Build : Angular CLI
            o      Test unitaires / BDD : Karma/Jasmine
            o      Tests End-To-End : Protractor
```

#### 2.10 Versions

Pour les nouvelles applications Javascript, les versions des frameworks à utiliser sont les suivantes :
- Bootstrap v4.0.0+
- Angular LTS au moment de la livraison : La version majeure ne doit pas être plus ancienne que 6 mois à
la date de livraison par le fournisseur pour les tests de recette finaux

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4e405212-9b59-420d-8d77-3af8ad2bd515/03.2+Directive+Standard+Developpements+Specifiques.doc

## Page 11 / 12

#### 2.11 Sécurité

Les applications WEB doivent dans leur ensemble, respecter les mesures de sécurité décrites dans le TOP 10 de
risques OWASP (Open Web Application Security Project) https://www.owasp.org/index.php/Top_10_2013-
Top_10.
Dans les applications où il y a édition et soumission d’information, toutes les validations au niveau client
doivent être revalidées au niveau du serveur.
Aucun échange entre l’application cliente et le serveur ne doit contenir des informations techniques comme
requêtes SQL, LDAP ou Xpath.
Aucune information échangée entre l’application cliente et le serveur ne peut contenir du Javascript à être
évalué dans le serveur avec Eval. Tous les échanges de Javascript doivent être limités à la grammaire JSON
(JavaScript Object Notation).
Ne jamais stocker de l’information sensible ou personnelle dans un cookie accessible par l’IHM (nom
d’utilisateur, information sensible, personnelle, etc).
En cas de doute, la règle de base est : tout contrôle d’accès, toute validation de données, et toute décision de
sécurité doivent être faits au minimum par le serveur.
Pour plus d’information, consultez les directives :
[1] DSI-03.2-1800 « Directive Standard Développements Spécifiques».
[3] DSI-05.2-SX3028 « Sécurité dans les développements et acquisitions ».

#### 2.12 Restriction WEB

Pour les applications développées, tout choix qui ne soit pas basé entièrement sur des technologies WEB
standard, (HTML, CSS, JS) comme :
- Client Multiplateforme Mobile (PhoneGap, RhoMobile, etc),
Doit être soumis à une lettre d’exception pour être accepté, avec les arguments justificatifs. Ces applications
doivent tout de même respecter la Charte Ergonomique et Graphique de l’Etat de Vaud.
Les développements basés sur les technologies suivantes sont interdits :
- Client Web Propriétaire (ActiveX, SilverLight, Flash, Adore Air, etc),

#### 2.13 Mode Offline

Le mode offline représente la fonctionnalité qui permet d’enregistrer des données locales dans le browser.
La recommandation pour l’utilisation de cette fonctionnalité est : si les données stockées sont sensibles, elles
doivent être chiffrées localement et transmises au serveur à travers le protocole HTTPS.

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4e405212-9b59-420d-8d77-3af8ad2bd515/03.2+Directive+Standard+Developpements+Specifiques.doc

## Page 12 / 12

### 3 INDICATEURS DE PERFORMANCE

```text
                                        ET MÉTRIQUES DE CONTRÔLE
Indicateurs                                     Définitions
```

```text
Accessibilité                                   Les exigences à respecter sont décrites sur
                                                http://accesslint.com.
                                                La validation est effectuée par le personnel spécialisé.
W3c                                             https://validator.w3.org DOCTYPE HTML5
Navigateurs                                     I.E, Firefox, Chrome dernière version LTS
```

Liens PDF (annotations de la page) :

- http://accesslint.com/
- https://validator.w3.org/
