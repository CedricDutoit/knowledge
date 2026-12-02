# Standard d’implémentation des bases de données relationnelles

**Identifiant :** DSI-03.2-1600  
**Version :** 2.6  
**Date :** 14.05.2018  
**Classification :** Public  
**Statut :** Validé  
**Pages :** 15  
**PDF source :** `03.2 Directive Standard d'implémentation des bases de données relationnelles.pdf`  
**SHA-256 :** `9c6da70adec8390bfa7e41f768f01229b3e617aac4f75b89c618ac9aa5220b32`

Note de conversion (hors texte officiel) : transcription automatique, sans synthèse ni actualisation. Les blocs à colonnes conservent la disposition du PDF ; les sauts de ligne et césures peuvent subsister. Les images de référence ne sont pas des transcriptions textuelles. Le PDF officiel prévaut.

## Page 1 / 15

```text
Direction des systèmes d’information
Avenue de Longemalle 1, CH-1020 Renens
www.vd.ch – T 41 21 316 26 00




                                                                                  DIRECTIVE



                  STANDARD D'IMPLEMENTATION DE
                      BASE DES BASES DE DONNEES
                                RELATIONNELLES




               Classification :   Public
               Public cible :     Toute personne en charge de l’élaboration ou de la mise à
                                  jour de base de données

               Propriétaire :     CC Architecture et intégration
               Identifiant :      DSI-03.2-1600
               Statut :           Validé
               Version & Date : 2.6 du 14.05.2018
               Révision :         Annuelle
               Emplacement :      Référentiel documentaire DSI
               Fichier :          03.2 directive standard d'implémentation des bases de don-
                                  nées relationnelles.doc
```

## Page 2 / 15

```text
                                                                                                 HISTORIQUE
REVISION                       Version Date                Auteur(s)        Description
                                                                            (Adoption = avec référence au PV de décision)
                               2.2         20.4.2015       MCH              Rédaction dans le cadre de la démarche de m-à-j de
                                                                            standard de la DSI
                               2.3         18.5.2015       MCH              Prise en comptes des remarques de M. Roméro et Mme
                                                                            Vonlanthen : encodage UTF-8, forme normale, restric-
                                                                            tion sur l’utilisation du standard SQL, inclure le mo-
                                                                            dèle entité-association dans les livrables, liste des
                                                                            SGBDs standards et leurs versions.
                               2.4         7.7.2015        MCH              Prise en compte des remarques de la séance du
                                                                            8.6.2015 : scope SGBDR, terminologie dans différents
                                                                            SGBDs, règles nommage des indexes, référence à SMSI,
                                                                            numérotation des règles, contraintes d’intégrité,
                                                                            suppression de REGSITRES ASSOCIES, restructuration
                                                                            des annexes.
                               2.5         19.10.2015      MCH              Prise en compte des remarques de l’Unité Gouver-
                                                                            nance : utilisation DBLink, ajout de Postgresql, sup-
                                                                            pression des annexes et références au standard des
                                                                            plateformes techniques, convention de nommage et
                                                                            choix d’identifiant.
                               2.5.1       15.02.2016      DVN              Retouche de forme

                               2.5.2       04.03.2016      DPT              Renommage Directive Standards technologiques

                               2.5.3       08.03.2016      DPT, DVN         Intégration commentaires U-SSI

                               2.5.3       15.03.2016      CODIR            Adoption

                               2.5.4       30.01.2018      DPT              Classification = Public

                               2.6         14.05.2018      MCH              Utilisation d’outil de gestion de versions de base de
                                                                            données (Database Refactoring)
```

## Page 3 / 15

```text
                                                            TABLE DES MATIERES
                    1      INTRODUCTION                                                        4
                    2      EXIGENCES                                                        6
                           2.1   Préambule                                                  6
                           2.2   Objectifs                                                  6
                           2.3   Condition d’application des règles                         6
                           2.4   Contexte d’utilisation                                     6
                           2.5   Convention de nommage                                      7
                           2.6   Codage de caractères                                      10
                           2.7   Droits d’accès                                            10
                                 2.7.1 Rôles                                               11
                                 2.7.2 Environnements                                      11
                           2.8   Contraintes d’intégrité                                   12
                           2.9   Non redondance des données                                13
                           2.10  Performances                                              13
                           2.11  Conformité aux standards                                  14
                           2.12  Déploiement et livrables                                  14
                           2.13  Bases de données standards                                14
                           2.14  Outil de gestion de versions de base de données           14
                    3      INDICATEURS DE PERFORMANCE ET MÉTRIQUES DE CONTRÔLE            15
```

## Page 4 / 15

### 1 INTRODUCTION

```text
OBJECTIFS                           Ce document présente les règles, conventions, recommandations pour le
                                    nommage, la définition et l'utilisation des différents objets d'une base de don-
                                    nées relationnelle dans le but d’améliorer la qualité du système, et ainsi ré-
                                    duire les coûts de développement et de maintenance (corrective et évolutive).
```

```text
DOMAINE D’APPLICATION               Développements spécifiques à l’Etat de Vaud et, dans la mesure du possible,
                                    lors de l’acquisition d’un produit / progiciel.
```

```text
PUBLIC CIBLE                        Toute personne de la DSI, consultant SI interne ou externe en charge de
                                    l’élaboration ou de la mise à jour de base de données
```

```text
VALIDITE                            Dès validation
```

```text
REFERENCES
                           [1]      DSI-01.2-1355              Directive de gestion des documents de référence
                           [2]      DSI-01.3-1356              Procédure Maîtriser les documents de référence
                           [3]      DSI-03.2-1608              Directive Standards technologiques
                           [4]      DSI-03.2-1601              Directive Standard de déploiement
                           [5]      DSI-05.2-SX3029            Directive Gestion securisee comptes et acces
```

```text
DEFINITIONS
                   DB ou BD         Database (Base de Données)
                          DBA       Database Administrator : Personne en charge de la BD
```

```text
                         Etat       Désigne l’Etat de Vaud
```

```text
                      AdmCV         Administration cantonale vaudoise
```

```text
                           DSI      La Direction des Systèmes d'Information (DSI) gère les systèmes d'information
                                    et de télécommunication de l'AdmCV
                        SGBD        Système de Gestion de Bases de Données
                       SGBDR        Système de Gestion de Bases de Données Relationnelle
                     Schéma         Un schéma peut être assimilé à un utilisateur. Il est propriétaire de données et
                                    de programmes.
                 Tablespace         Un tablespace est une unité logique de stockage des données. Il peut repré-
                                    senter un ou plusieurs disques physiques ou une partie d'un disque physique.
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/7471767c-6949-4e91-8fa9-c58a731bf5fd/01.2+Directive+de+gestion+des+documents+de+r%c3%a9f%c3%a9rence.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/8806d80d-3ebc-4d21-a09d-6c8ff1bf19af/01.3+Proc%c3%a9dure+Ma%c3%aetriser+les+documents+de+r%c3%a9f%c3%a9rence.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/5a42767f-baeb-496c-9fec-9ff2506e063a/03.2+Directive+Standards+technologiques.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4c88647d-a6b5-409a-af57-e1f8e86059b9/03.2+Directive+Standard+de+deploiement.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/8dd8d5d7-a015-45b8-b9a9-80d5a61357e2/05.2+Directive+Gestion+securisee+comptes+et+acces_SX3029.pdf

## Page 5 / 15

```text
            Vue       Une vue permet de limiter l'accès à certaines colonnes ou lignes d'une table,
                      ou au contraire, présente comme une table le résultat d'une requête complexe
                      (jointure, agrégation, …).
    Synonyme          Un synonyme est le nom "raccourci" d'une table. Il permet d'accéder à cette
                      table d'une manière simplifiée sans avoir à connaître son propriétaire.
          Index       Les index permettent de filtrer et accéder rapidement à des données répon-
                      dant à certains critères. Les index peuvent porter sur une ou plusieurs co-
                      lonnes d'une table.
   Contrainte         Les contraintes sur les tables et les colonnes permettent de garantir la cohé-
                      rence des données.
        Record        Un record est une ligne (enregistrement) dans une table.
        Trigger       Un trigger est une action exécutée systématiquement et automatiquement par
                      le moteur de DB, lors d'insertions, suppressions ou mises à jour.
     Séquence         Les séquences sont utilisées pour fournir des valeurs numériques et uniques.
                      Elles sont en général utilisées pour générer des clés primaires sans significa-
                      tion métier (identifiants techniques).
 Clé primaire         La clé primaire d'une table est composée des colonnes de la table qui repré-
                      sentent son identifiant.
(primary key)
   Clé unique         Une clé unique est une contrainte d’unicité (ensemble d’un ou plusieurs
                      champs) identifiant chaque enregistrement de manière unique : Deux lignes
 (Unique key)
                      distinctes d’une table ne peuvent pas avoir les mêmes valeurs pour les champs
                      définis au niveau d’une clé unique. Les valeurs des champs peuvent être nulles
                      tant que la contrainte d’unicité n’est pas violée.
Clé étrangère         Une clé étrangère identifie un ensemble de colonnes d'une table comme réfé-
                      rençant un ensemble de colonnes d'une autre table (la table référencée).
(Foreign key)
                      Une clé étrangère renforce la cohérence et la consistance d’une base de don-
                      nées en garantissant l’intégrité référentielle entre tables.
            DDL       Data Definition Language
                      Langage de définition de données
           DML        Data Manipulation Language
                      Langage de manipulation de données
            ETL       Extract Transform Load.
                      Outil permettant d’effectuer des synchronisations entre une source de don-
                      nées vers une autre. Habituellement, un ETL offre des connecteurs pour ex-
                      traire et charger des données de différentes sources ainsi que des fonctions de
                      transformation de données.
           ORM        Object-relational mapping
                      Mapping objet-relationnel.
```

## Page 6 / 15

### 2 EXIGENCES

#### 2.1 Préambule

Les données sont le cœur des applications informatiques, et sont principalement stockées dans des Bases de
données.
Les changements opérés sur les structures des Bases de Données sont beaucoup moins nombreux que ceux opé-
rés sur les programmes, mais un certain nombre de recommandations et règles sont nécessaires pour une
bonne évolutivité du SI.

#### 2.2 Objectifs

Ce document présente des règles, des conventions, des recommandations pour le nommage, la définition et
l'utilisation des différents objets d'une base de données dans le but d’améliorer la qualité du système, et ainsi
réduire les coûts de développement et de maintenance (corrective et évolutive).
Les bases de données utilisées à l'Etat de Vaud sont en majorité Oracle. Le présent document énonce des
règles orientées Oracle, mais les concepts abordés se retrouvent dans tous les SGBDR, potentiellement sous
une forme ou un nom différent : Ces règles doivent donc être appliquées quel que soit le SGBDR utilisé.

#### 2.3 Condition d’application des règles

Ces règles et conventions sont à appliquer strictement. Exceptionnellement, il se peut que l’on doive déroger à
ces règles. Dans ces cas, il convient de le documenter clairement et précisément. C’est la première des règles
:

Règle 1. Respecter toutes les règles énoncées dans ce document. Dans le cas exceptionnel où l’on doit dé-
roger à ces règles, il faut le documenter d’une manière claire et précise.

#### 2.4 Contexte d’utilisation

Dans les applications développées, il convient d'adopter une architecture n-tier qui permet de séparer les don-
nées des traitements.
Le développement d'applications en SQL, PL/SQL ou sous forme de procédures stockées n'est pas dans la vision
de l'informatique de l'Etat, et donc, n'est pas abordé dans ce document.

Règle 2. Les Systèmes de Gestion de Bases de Données (SGBD) sont là pour Gérer les Données, et NON les
programmes.

## Page 7 / 15

#### 2.5 Convention de nommage

Il convient d’adopter des noms explicites et compréhensibles issus du domaine métier pour les objets de la
base.

Règle 3. Les noms de tous les objets de la base de données suivent les caractéristiques suivantes :
- Etre explicites et compréhensibles.
- Correspondre au domaine métier, conformément aux termes choisis lors des étapes précédentes
d’analyse et de conception
- Comporter au maximum 30 caractères.
- Le premier caractère est une lettre ( "A".."Z").
- Les caractères autorisés sont ["A".."Z"] , ["0".."9"] , et "_".
- Les lettres sont en MAJUSCULE.
- Les mots dans un nom d'objet sont séparés par "_".

En outre, l’utilisation des mots-clefs du (des) DDL ou du (des) DML de la base de données est interdite.
Pour nommer les différents types d’objet (TABLESPACE, TABLE, etc.), la terminologie d’Oracle a été utilisée.
Chaque fois que la terminologie différait, un tableau contenant les termes équivalents employés pour chaque
SGBD a été ajouté.

```text
SCHEMA                             Règle 4. Le nom du schéma de la base de données d'une application doit cor-
                                   respondre au nom de l'application, ou le représenter de manière non équi-
                                   voque.
                                   Si une application possède plusieurs schémas, les noms des schémas doivent
                                   commencer par le nom de l'application, ou par un nom le représentant de
                                   manière non équivoque.
                                   Exemple : TAO, VOTELEC, RDU_BPM
```

```text
TABLESPACE                         Règle 5. Les tablespaces doivent être nommés du nom de l'application qu'ils
                                   concernent.
                                   • Les tablespaces de données sont suffixés par "_DATA".
                                   • Les tablespaces d'index sont suffixés par "_NDX"
                                   • Les tablespaces pour les LOB sont suffixés par "_LOB"
                                   • Si plusieurs tablespaces du même type sont définis pour une application,
                                   on ajoutera un suffixe numérique "_1", "_2", …
```

Exemple : TAO_DATA_1, VOTELEC_NDX_2, SDI_LOB

Terminologie :

```text
                                     SQBD             Oracle                     MS SQL Server   Postgresql
                                     Objet            TABLESPACE                 FILE GROUP      TABLESPACE
                                     Remarque
```

## Page 8 / 15

```text
TABLE, VUE, SYNONYME               Les vues (matérialisée ou pas) et synonymes sont présentés à l'utilisateur
                                   comme des tables. Cette notion doit être masquée à l'utilisateur.
                                   Règle 6. Les noms de tables, vues et synonymes ne doivent pas contenir
                                   d'indication sur le type d'objet.
```

Ex : INDIVIDU, DECLARATION_IMPOT, CANTON, COMMUNE
TABLE_CANTON , VUE_ADRESSE, PRENOM_STRING

```text
INDEX                              Règle 7. Les noms d'index doivent :
                                   • Commencer par le nom de la table
                                   • Suivi par la(les) colonne(s) concernée(s).
                                   Si la règle précédente conduit à un nom dépassant la taille maximale imposée
                                   par le SGBD ou dépassant les 30 caractères (cf. règle 3), choisir des identi-
                                   fiants courts pour représenter de manière non équivoque les colonnes.
```

Ex : CANTON_NOM, DECLARATION_CONTRIBUABLE_ANNEE

```text
CONTRAINTE                         Les contraintes sur les tables et les colonnes permettent de renforcer la cohé-
                                   rence des données.
```

```text
              Clé primaire         Règle 8. Toute table doit avoir une et une seule primary key, qui a priori n’a
             (Primary key)         pas de signification métier. Les noms de primary key doivent :
                                   • Commencer par le nom de la table
                                   • Se terminer par le suffixe "_ PK ".
                                   Exemple : INDIVIDU_PK, CANTON_PK
```

```text
                Clé unique         Une table peut avoir une ou plusieurs clés uniques.
              (Unique key)         Chaque clé sera nommée de manière non équivoque.
```

Règle 9. Les noms des clés uniques doivent :
- Commencer par le nom de la table
- Suivi par la(les) colonne(s) concernée(s).
- Se terminer par le suffixe "_UK".
Exemple : INDIVIDU_NOM_PRENOM_UK, CANTON_LIBELLE_UK

```text
          Clé étrangère            Règle 10. Les noms foreign keys doivent :
             (Foreign key)         • Comporter le nom des tables concernées (origine en tête, puis destination).
                                   • Se terminer par le suffixe "_FK".
                                   Exemple : COMMUNE_CANTON_FK (référence au canton d'une commune)
```

## Page 9 / 15

```text
TRIGGER                          L'utilisation de triggers n'est en général pas recommandée.
                                 Elle est admise pour des raisons techniques, par exemple pour écrire une in-
                                 formation dans un log ou répondre à une contrainte d'intégrité du système.
```

Règle 11. Un trigger ne doit pas être utilisé pour exécuter un traitement
métier.
On distingue 2 types de triggers, les triggers déclenchés par des actions sur
des records, et ceux déclenchés par des actions sur des colonnes.

```text
      Trigger sur les re-        Un "trigger-record" effectue des actions lors d'insertion, suppression ou update
                   cords         (quelle que soit la colonne) de records.
```

Règle 12. Les noms de "triggers-record" doivent :
- Commencer par le nom de la table concernée
- Suivi de l'action qui le déclenche ("_INS" pour insert, "_DEL" pour delete,
"_UPD" pour update)
- Se terminer par le suffixe "_TRG".
Exemple : INDIVIDU_INS_TRG, CANTON_DEL_TRG

```text
      Trigger sur les co-        Il s'agit d'actions (requêtes) exécutées lors d'action de mise à jour sur une
                  lonnes         colonne particulière d'une table.
```

Règle 13. Les noms de "triggers- colonne " doivent :
- Commencer par le nom de la table concernée
- Suivi par la(les) colonne(s) concernée(s).
- Se terminer par le suffixe "_TRG".
- Le type d'action est implicite par la présence d'un nom de colonne.
Exemple : INDIVIDU_NOM_TRG, CANTON_LIBELLE_TRG

```text
SEQUENCE                         Règle 14. Les noms de séquences doivent être suffixés par "_SEQ".
                                 Ex : NO_COMMANDE_SEQ, ID_DOSSIER_SEQ
```

## Page 10 / 15

```text
DBLINK                             Règle 15. En règle générale, l’utilisation de DBLink est fortement décon-
                                   seillée. Si l’utilisation temporaire d’un DBLink s’avère nécessaire, son nom
                                   doit être préfixé par le nom de la base de données cible.
```

Remarques
Dans la mesure du possible, pour le transfert des données d’une base de don-
nées à une autre, l’utilisation d’un ETL doit être préférée au DBLink.
L’utilisation d’un DBLink, comme tout cas d’exception, doit être consignée. Sa
suppression doit être effectuée le plus rapidement possible.
Ex : TAO@RDU_USER

```text
                                     SQBD             Oracle                     MS SQL Server   Postgresql
                                     Objet            DBLink                     LINKED SERVER   DBLink
                                     Remarque
```

#### 2.6 Codage de caractères

Règle 16. La base de données doit utiliser le codage de caractères UTF-8.

Cette règle doit être appliquée notamment pour les développements spécifiques. Pour les progiciels, elle sera
appliquée que s’il ne contrevient pas aux exigences du produit.

#### 2.7 Droits d’accès

La pérennité d'un système repose sur la fiabilité, l'intégrité et la pertinence de ses données.
La sécurité est un point à ne pas négliger, à prendre en compte dès le début de la conception d'une base. La
sécurité doit être abordée sur 2 axes : Les types d'utilisateur (ou rôles) et les types d'environnement :

```text
PRINCIPE DU DROIT                  Règle 17. Les droits d'accès doivent être les plus restreints possibles pour
D’ACCÈS MINIMAL                    chaque rôle et dans chaque environnement.
```

## Page 11 / 15

##### 2.7.1 Rôles

```text
DBA (ADMINISTRATEUR                La gestion des bases de données est confiée au DBA de l’équipe d’exploitation,
DE BASE DE DONNEES)                qui dispose des droits d’administration de la base de données (incluant la
                                   création et l’effacement des objets de la base).
                                   Dans les environnements de validation et de production, les métiers ou pôles
                                   DSI n'ont pas les droits d'administration des bases.
```

```text
PROPRIETAIRE DES                   Le propriétaire des données est le propriétaire du schéma qui contient toutes
DONNES                             les tables de l'application. C’est un compte technique dont le nom est connu
                                   de l'équipe de Projet, mais son mot de passe n'est connu que par le CEI (Cf.
```

##### 2.7.2 Environnements).

Règle 18. Ce compte NE DOIT PAS être utilisé par l'application pour se con-
necter à la Base de Données.

```text
COMPTE (UTILISATEUR)               On entend par utilisateur technique, l'identification utilisée par une applica-
TECHNIQUE                          tion pour accéder à une base de données.
                                   Ce type d'utilisateur NE DOIT PAS être le propriétaire des données, mais un
                                   utilisateur défini de la base de données avec des droits ad hoc spécifiques et
                                   restreints.
```

```text
UTILISATEUR FINAL                  Il ne s’agit pas d’un rôle (compte) pour accéder à la base de données. Les
(HUMAIN)                           utilisateurs finaux ne doivent pas avoir directement accès aux données. Ils
                                   utilisent des applicatifs qui se connectent à la base (Cf. paragraphe précé-
                                   dent). L’applicatif doit contrôler l’accès de l’utilisateur aux données de la BD.
                                   Par exemple, les utilisateurs finaux ont accès à une application mais aucun
                                   droit sur la base de données utilisée par l'application.
```

##### 2.7.2 Environnements

Les droits d'accès associés à chacun des rôles doivent être répercutés sur tous les environnements mis à dispo-
sition dans le cadre du Projet : Développement, Intégration, Validation et Production. Le nombre d'environ-
nements utilisé dépend de la taille et des exigences du Projet.
Exceptés les environnements de Développement ou d’Intégration, les autres environnements (en particulier
Validation et Production) sont sous contrôle exclusif du CEI.
Cela signifie, que seul le CEI connaît les login et mot de passe de ces environnements.
L'équipe de Projet peut avoir, sur demande et justification explicites, accès aux données, mais uniquement en
lecture.
L'environnement d'Intégration est administré par le CEI, mais l'équipe de Projet a la maîtrise du contenu du
schéma propriétaire des données.
L'environnement de Développement est administré par l'équipe de Projet.

## Page 12 / 15

On entend par "droits d'administration", la possibilité de changer la configuration d’une (instance de) base de
données, le démarrer ou l'arrêter.

Récapitulatif des droits par environnement :

```text
                                      DEV                    INTEG                     VALID   PROD
Administration BD                    Projet                    CEI                      CEI    CEI
Structure schémas                    Projet                  Projet                     CEI    CEI
Modification données                 Projet                  Projet                     CEI    CEI
```

```text
Types d'acteurs :
      CEI :     Equipe d’exploitation du CEI
      Projet : Membre de l'équipe de Projet (chef de projet, concepteur, développeur, …)
```

Types d'environnements :
DEV :    Développement (Serveur CEI ou instance locale)
INTEG : Intégration (tests techniques, équipe projet)
VALID : Validation (Tests fonctionnels par les utilisateurs finaux)
PROD : Production

De manière générale, les règles de gestion des comptes et des accès sont détaillées dans [5]. Dans le cas des
BDs, pour les utilisateurs (comptes) cités au chapitre 2.7.1, des mots de passe différents par environnement
doivent être choisis.

#### 2.8 Contraintes d’intégrité

Le respect des contraintes exprimées dans le modèle de données (modèle objet, entité-association, etc) doit
être garanti. Il est notamment important que la base de données empêche toute violation de contrainte tant
locale (de domaine) que référentielle (structurelle) afin de garantir la cohérence logique et l’intégrité des
données.

Règle 19. Les contraintes exprimées dans le modèle de données doivent être prise en compte dans la con-
ception de la base de données.

On peut effectuer le contrôle de ces contraintes dans les applicatifs (ou directement ou s’appuyant sur des
outils de types ORM). Cette manière de faire est à éviter, il faut déléguer dans la mesure du possible ces opé-
rations au SGBD.

## Page 13 / 15

#### 2.9 Non redondance des données

Afin de faciliter l’évolution (de structure) d’une base de données et assurer sa cohérence dans la durée, il est
nécessaire de réduire, voire éliminer la redondance des données.

Règle 20. La base de données est au moins sous 3e forme normale. Chaque exception (décision de dénorma-
lisation) doit être justifiée et documentée.

#### 2.10 Performances

La réalisation des exigences précitées ne doit pas être obtenue au détriment des performances du système. La
base de données doit être conçue pour gérer des volumes importants de données avec des temps d’accès con-
forme aux exigences techniques du cahier des charges.
Il est essentiel que la problématique d’optimisation soit traitée de manière préventive à la conception de la
base de données et pas de manière curative en production. Les performances de l’application utilisant la BD
doivent être mesurées avec un volume de données et des conditions de charges proche de la production.
Il est notamment important de considérer l’utilisation d’indexes pour améliorer les performances et réduire le
gaspillage des ressources des serveurs. Les clefs primaires et les clefs étrangères doivent avoir des indexes. La
nécessité de mettre des indexes sur les colonnes de filtrage (dans les écrans de recherche par exemple) doit
être évaluée.
Les SGBDs standards de la DSI proposent des outils d’audit, de monitoring et de tuning. Leur utilisation de-
vrait permettre de repérer, d’analyser et d’optimiser les requêtes consommatrices de ressources.
Afin d’obtenir les performances souhaités, dans certains cas, le recourt à des techniques de réplication peut
s’avérer nécessaire. Voici un exemple non exhaustif de ces techniques :
- Utilisation de cache client et serveur
- Utilisation de vues matérialisées (locales ou distantes)
- Réplication de base en lecture seule (data guard)
- Cluster de base de données (Oracle RAC par exemple 1)
- Pour les usages de type reporting ou business Intelligence, une réplication partielle ou totale de la
base opérationnelle (constitution de base décisionnelle ou data warehouse) est fortement recomman-
dée. A cet effet, selon les besoins, des outils de type ETL standardisé à la DSI ou des mécanismes de
réplication native du SGBD sont utilisés (voir réf. [3] ).

Règle 21. La conception et l’optimisation de la base de données doit garantir la satisfaction des
exigences exprimées dans le cahier des charges des applications.

Dans certains cas, atteindre les performances acceptables peut conduire à renoncer aux exigences précédentes
(normalisation, contraintes). Ces cas, doivent être clairement identifiés et documentés.

1
Oracle RAC ne fait pas actuellement partie du catalogue standard des prestations du CEI.

## Page 14 / 15

#### 2.11 Conformité aux standards

La conformité aux standards fait partie des principes fondamentaux de notre architecture : la conception de
nos systèmes doit reposer sur les standards (normes) et non sur les produits. Dans le cas présent, il s’agit de
favoriser l’utilisation de standard SQL (ISO/IEC 9075:2011 ou une version antérieure) au lieu des langages
propre à un SGBD ou un dialecte SQL propriétaire.
La conformité aux normes SQL est une condition nécessaire, mais pas suffisante : la conception de la base de
données doit garantir le bon fonctionnement des outils et frameworks (ETL, ORM, etc.) standards de l’Etat. Par
exemple, l’utilisation de certaines structures de données complexes peut être incompatible avec les outils ETL
adoptés.

#### 2.12 Déploiement et livrables

Voir [4] Directive Standard de déploiement.

#### 2.13 Bases de données standards

La liste des bases de données et les versions homologuées se trouvent dans [3] Directive Standards technolo-
giques.

#### 2.14 Outil de gestion de versions de base de données

Il est recommandé de recourir à un tel outil pour effectuer les changements. Les buts recherchés sont :
- assurer la traçabilité des changements des bases de données,
- renforcer la cohérence entre la base et le code applicatif,
- renforcer l'indépendance vis-à-vis des dialectes SQL (éditeur de base de données),
- permettre une documentation automatique des mutations,
- permettre une évolution (upgrade) et retour en arrière programmatique de la base,
- détecter et visualiser les différences entre environnements.
Il est possible de procéder de deux manières, aux choix du projet et en fonction du contexte
(maintenance, complexité, etc.)
a) En créant et maintenant les fichiers Data Definition Language (DDL) et Data manipulation Language
(DML). Ces scripts seront déployés et exécutés avec nos solutions internes (DevX, Chronobase)
b) En utilisant un source contrôle, à la DSI nous utilisons Liquibase, les bonnes pratiques édictées par
l’éditeur du produit doivent être suivies.

Liens PDF (annotations de la page) :

- https://www.liquibase.org/

## Page 15 / 15

### 3 INDICATEURS DE PERFORMANCE

ET MÉTRIQUES DE CONTRÔLE

```text
Indicateurs                                    Définitions
```

```text
Convention nommage                             Les noms des objets de la base de données respectent les règles
                                               énumérées au chapitre 2.5
Non redondance                                 La base de données est sous 3e forme normale. Les exceptions
                                               sont documentées
Sécurité des données                           Les règles du chapitre 2.7 sont respectées
Contraintes d’intégrité                        La règle du chapitre 2.8 est respectée
Performance                                    Les temps de réponses mentionnées dans le cahier des charges
                                               sont mesurés et respectés
Conformité architecturale                      Les règles des chapitres 2.4 et 2.11 sont respectées
```

Liens PDF (annotations de la page) :

