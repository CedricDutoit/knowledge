# Standard développements spécifiques

**Identifiant :** DSI-03.2-1800  
**Version :** 2.4  
**Date :** 30.11.2022  
**Classification :** Public  
**Statut :** Validé  
**Pages :** 34  
**PDF source :** `03.2 Directive Standard de développements specifiques.pdf`  
**SHA-256 :** `2354d326a302c7ee969de9644f612566c01e6be478940efeb2610ffe2e13c982`

Note de conversion (hors texte officiel) : transcription automatique, sans synthèse ni actualisation. Les blocs à colonnes conservent la disposition du PDF ; les sauts de ligne et césures peuvent subsister. Les images de référence ne sont pas des transcriptions textuelles. Le PDF officiel prévaut.

## Page 1 / 34

```text
Direction des systèmes d’information
Avenue de Longemalle 1, CH-1020 Renens
www.vd.ch – T 41 21 316 26 00 – F 41 21 316 27 26




                                                                                   DIRECTIVE



                                STANDARD DEVELOPPEMENTS
                                             SPECIFIQUES




               Classification :   Public
               Public cible :     Collaborateurs DGNSI + Fournisseurs

               Propriétaire :     Responsable de l’entité Intégration (ACT-INT)
               Identifiant :      DSI-03.2-1800
               Statut :           Validé
               Version & Date : 2.4 du 30.11.2022
               Révision :         Annuelle
               Emplacement :      Référentiel documentaire DGNSI
               Fichier :          03.2 directive standard développements specifiques.docx
```

## Page 2 / 34

```text
                                                                                                HISTORIQUE
REVISION                      Version Date               Auteur(s)         Description
                                                                           (Adoption = avec référence au PV de décision)
                              0.1         18.03.15       José Romero       Version initiale
                                                         Gaya Rime
                              0.2         22.06.15       José Romero       Remarques après présentation
                                                         Gaya Rime
                              0.3         02.11.15       José Romero       Prise en compte des remarques U-GOUV
                                                         Gaya Rime
                              0.4         15.02.2015     DVN               Retouches de forme

                              1.0         02.03.2016     José Romero       Modification de référence dans les annexes
                                                         Gaya Rime
                              1.0         17.05.2016     CODIR             Adoption

                              1.01        30.01.2018     DPT               Classification = Public

                              1.1         08.05.2018     José Romero       Remise à jour partie Java

                              1.2         30.05.2018     Gaya Rime         Remise à jour partie PHP

                              1.3         13.07.2020     José Romero       Remise à jour partie java. Uniformisation de la
                                                                           politique de versioning
                              2.0         08.01.2021     Benoît Duhr       Ajout de recommandations : Version des composants
                                                                           en annexe, liquibase, accès filesystem, datasource,
                                                                           externalisation des properties, contextes applicatifs.
                                                                           Modification DSOL/DSI en DGNSI
                              2.1         26.10.2021     Benoît Duhr       Corrections des liens vers ressources

                              2.2         06.04.2022     Benoît Duhr       Ajout des recommandations sur les JDK cible
                                                                           Modifications diverses en rapport à la directive SX3028
                              2.3         07.06.2022     Benoît Duhr       Modification sur la couverture minimale de code
                                                                           exigée
                              2.4         30.11.22       Benoît Duhr       Recommandations relatives à la gestion des données
                                                         Alban Baftiu      (jeux de tests, traçabilité)
                                                         Thomas Walter
                                                         Manuel Siggen     Recommandations ESB (SSL, indisponibilité)
                                                         Thomas Caprez     Sérialisation des dates
                                                                           Logging d’audit
```

## Page 3 / 34

```text
                                                           TABLE DES MATIERES
                   1      INTRODUCTION                                                       5
                   2      EXIGENCES                                                       6
                          2.1   Préambule                                                 6
                          2.2   GUI                                                       6
                                2.2.1 Support multilangue                                 6
                                2.2.2 Indication sur l’application déployée               6
                                2.2.3 Application Web                                     6
                                2.2.4 Application Client Lourd                            7
                          2.3   Identification et Authentification                        7
                          2.4   Monitoring & Logging                                      7
                                2.4.1 Monitoring applicatif                               7
                                2.4.2 Logging                                             7
                          2.5   Audit                                                     8
                          2.6   Licence                                                   8
                          2.7   Tests unitaires et d’intégration                          8
                          2.8   Conventions                                               9
                                2.8.1 Codage                                              9
                                2.8.2 Sérialisation des dates                             9
                                2.8.3 Livrables                                           9
                          2.9   Outils                                                   10
                                2.9.1 Gestion de source                                  10
                                2.9.2 Génération de code                                 10
                                2.9.3 Build                                              11
                          2.10  Documentation                                            11
                          2.11  Procédure de livraison                                   11
                          2.12  Sécurité                                                 12
                   3      INDICATEURS DE PERFORMANCE ET MÉTRIQUES DE CONTRÔLE           13
                   4      ANNEXES                                                       14
                          4.1   Annexe 1: développements JAVA                           14
                                4.1.1 JVM et langages autorisés                         14
                                4.1.2 Mécanisme de gestion de dépendance et de
                                       compilation                                       15
                                4.1.3 Convention de codage                               15
                                4.1.4 Bonnes pratiques                                   16
                                4.1.5 Logging                                            20
                                4.1.6 Monitoring et Supervision                          22
                                4.1.7 Traçabilité des données persistées                 22
                                4.1.8 Jeux de données de tests                           22
                                4.1.9 Tests                                              23
                                4.1.10 Autres frameworks et librairies                   24
```

## Page 4 / 34

```text
                                   4.1.11 Squelette applicatif                                     28
                          4.2      Versions des composants constituant le livrable final           28
                          4.3      Annexe 2 : développements PHP                                   28
                                   4.3.1 Language                                                  28
                                   4.3.2 Structure de projet                                       28
                                   4.3.3 Mécanisme de gestion de dépendance et de
                                           compilation                                             29
                                   4.3.4 Convention de codage                                      30
                                   4.3.5 Bonnes pratiques                                          30
                                   4.3.6 Logging                                                   30
                                   4.3.7 Monitoring et Supervision                                 31
                                   4.3.8 Tests                                                     32
                                   4.3.9 Framework                                                 32
                                   4.3.10 Librairies                                               34
                                   4.3.11 Outils                                                   34
```

## Page 5 / 34

### 1 INTRODUCTION

```text
OBJECTIFS                           Ce document présente les règles, conventions, recommandations concernant les
                                    développements spécifiques dans le but d’améliorer la qualité des systèmes
                                    d’information, et ainsi réduire les coûts de développement et de maintenance
                                    (corrective et évolutive).
```

```text
DOMAINE D’APPLICATION               La présente directive s’applique à l’Administration cantonale, à l’exception de
                                    l’informatique des hautes écoles, de l’informatique pédagogique du
                                    Département de la formation, de la jeunesse et de la culture (DFJC) et de
                                    l’informatique des Hospices.
```

```text
PUBLIC CIBLE                        Collaborateurs DGNSI et fournisseurs des solutions informatiques
```

```text
VALIDITE                            Dès la validation par le CDIR DGNSI
```

```text
REFERENCES                          DSI-01.2-1355          Directive de gestion des documents de référence
                                    DSI-01.3-1356          Procédure Maîtriser les documents de référence
```

##### 172.62.1 Règlement relatif à l’informatique cantonale (RIC)

```text
                             [1]    DSI-02.1-1329          02.1 Politique pour une architecture d’entreprise
                             [2]    DSI-03.2-1613          03.2 Directive Standard d'interface utilisateur
                             [3]    DSI-03.2-1608          03.2 Directive Standards technologiques
                             [4]    DSI-03.2-1601          03.2 Directive Standard de déploiement
                             [5]                           Template de code source
                             [6]    DSI-03.2-1804          03.2 Directive Elaborer et maintenir les solutions
                             [7]    DSI-05.2-SX3027        05.2 Gestion surveillance et journalisation
                             [8]                           https://www.owasp.org
                             [9]    DSI-05.2-SX3028        Sécurité dans les développements et acquisitions
                            [10]    DSI-02.3-1931          02.3 procédure traiter les demandes d exception aux
                                                           standards et à la sécurité
```

```text
DEFINITIONS
                        AdmCV       Administration Cantonal Vaudoise
                         DGNSI      Direction générale du numérique et des systèmes d’information
                          GDIA      Gestion des Identités et des Accès
                           BPM      Business Process Management
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/7471767c-6949-4e91-8fa9-c58a731bf5fd/01.2+Directive+de+gestion+des+documents+de+r%c3%a9f%c3%a9rence.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/8806d80d-3ebc-4d21-a09d-6c8ff1bf19af/01.3+Proc%c3%a9dure+Ma%c3%aetriser+les+documents+de+r%c3%a9f%c3%a9rence.pdf
- https://prestations.vd.ch/pub/blv-publication/actes/consolide/172.62.1?key=1666686306405&id=ae59adff-f4e5-4e55-8f9f-4251a850adbd
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/cf9279de-24bd-4017-8fb2-d8a62e190fa9/02.1+Politique+pour+une+architecture+d%27entreprise.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/a1dc9296-04e7-491c-8dd1-7d608540ffea/03.2+Directive+Standard+d'interface+utilisateur.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/5a42767f-baeb-496c-9fec-9ff2506e063a/03.2+Directive+Standards+technologiques.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4c88647d-a6b5-409a-af57-e1f8e86059b9/03.2+Directive+Standard+de+deploiement.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/bf10f1ac-ee43-406d-8c7e-45c18c96c070/03.2+Directive+Elaborer+et+maintenir+les+solutions.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/c30713f8-3ab1-488c-aae3-68276c595672/05.2+Directive+Gestion+surveillance+et+journalisation_SX3027.pdf
- https://www.owasp.org/
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/3c0c6ff3-f8f3-4e9f-9372-5bbd7a035ac7/05.2+Directive+S%c3%a9curit%c3%a9+dans+les+d%c3%a9veloppements+et+acquisitions_SX3028.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/78487380-175b-40d3-adfa-a9cf8b959e89/02.3+Proc%c3%a9dure+Traiter+les+demandes+d+exception+aux+standards+et+%c3%a0+la+s%c3%a9curit%c3%a9.pdf

## Page 6 / 34

### 2 EXIGENCES

#### 2.1 Préambule

Le but de ce document est de définir les pratiques recommandées pour l’utilisation des plateformes Java et PHP
pour les développements d’applications réalisés en interne par l’Administration Cantonale Vaudoise (AdmCV) ou
réalisés par des prestataires externes pour l’AdmCV.
La maintenance évolutive ou corrective d’une application représentant jusqu'à 80% du coût total, il est nécessaire
de s’assurer que le code produit réponde aux critères de qualité édictés par l’AdmCV.
La présente directive décrit les standards et bonnes pratiques qui devront être respectés lors du développement
d’une application pour l’AdmCV.
Voir pour Java l’Annexe 1 : développements JAVA
Voir pour PHP l’Annexe 2 : développements PHP
Le développement en PHP est autorisé uniquement pour les solutions du marché développées en PHP et
standardisées par la DGNSI (ex. Typo 3, Oempro).

#### 2.2 GUI

##### 2.2.1 Support multilangue

Le support i18n est obligatoire et sera assuré par le mécanisme standard de la plateforme technique sous-jacente
(ex : mécanisme de ‘resource bundle’ en java).

##### 2.2.2 Indication sur l’application déployée

Hors production, afficher dans une partie de l'écran (par ex. le bas de page) les informations de base suivantes :
- nom de l’application
- numéro de version
- environnement
- heure du build

##### 2.2.3 Application Web

La stratégie DGNSI est orientée sur la mise en place d’application Web.
Les interfaces Web doivent respecter le standard d’accessibilité WCAG 2.0 avec le niveau de conformité AA
(intermédiaire), cf 03.2 Directive Standard d'interface utilisateur [2]

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/a1dc9296-04e7-491c-8dd1-7d608540ffea/03.2+Directive+Standard+d'interface+utilisateur.pdf

## Page 7 / 34

##### 2.2.4 Application Client Lourd

A priori l’architecture applicative incluant un lien avec le poste de travail n’est pas recommandée, si toutefois
elle est nécessaire, elle devra obligatoirement faire l’objet d’un examen et d’une documentation selon la
Directive [10] - 02.3 procédure traiter les demandes d exception aux standards et à la sécurité
Condition d’acceptation : Si l’application a besoin d’utiliser une fonctionnalité liée à la configuration matérielle
du poste de travail et si celle-ci n’est pas accessible par un navigateur Web.
Tout client lourd doit être conditionné (packaging) pour pouvoir être distribué à l’aide des plateformes standards
de déploiement mobile ou desktop.
Java Webstart : les développements avec cette technologie ne sont plus acceptés à la DGNSI. La technologie est
abandonnée à partir de la version Java 11 qui sort en septembre 2018.

#### 2.3 Identification et Authentification

L’identification et l’authentification sont gérées par la plateforme IAM (basée sur OpenAM) pour les applications
Web comme pour les clients lourds cf [3].

#### 2.4 Monitoring & Logging

##### 2.4.1 Monitoring applicatif

```text
Supervision applicative et supervision métier doivent être distinguées.
L’application doit fournir au minimum les indicateurs suivants :
        o       Disponibilité applicative
        o       Métrique des ressources applicatives critiques (connection pool, thread pool, …)
Pour plus de détails, veuillez-vous référer aux annexes Java et PHP.
```

##### 2.4.2 Logging

```text
Il est important d’enregistrer toutes les informations nécessaires :
        o       À la compréhension de l’activité auditée
        o       À l’ordonnancement des activités entre elles
        o       À l’identification du thread qui exécute l’activité
Attention à ne jamais enregistrer d’information confidentielle directement lisible : si vous devez enregistrer ce
type d’information veuillez utiliser un mécanisme d’obfuscation et contacter l’architecte applicatif et PS-SEC
pour sa mise en œuvre. Le cas des logs d’audit est précisé plus bas.
Les logs techniques et les logs métiers doivent être séparés : ils ne s’adressent pas aux mêmes personnes.
Les logs techniques doivent utiliser exclusivement une implémentation de type FileAppender (écriture sur fichier
local) ou éventuellement SocketAppender (envoi des logs sur une socket TCP vers un serveur spécialisé) pour
minimiser les impacts sur les performances de l’application: on privilégiera les logs sur fichiers locaux.
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/78487380-175b-40d3-adfa-a9cf8b959e89/02.3+Proc%c3%a9dure+Traiter+les+demandes+d+exception+aux+standards+et+%c3%a0+la+s%c3%a9curit%c3%a9.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/5a42767f-baeb-496c-9fec-9ff2506e063a/03.2+Directive+Standards+technologiques.pdf

## Page 8 / 34

Il est conseillé de partitionner les logs quotidiennement. Les logs ont vocation à être conservés pour une durée
de temps limitée : ils peuvent si nécessaire être déplacés sur un stockage secondaire après un certain délai.
Les annexes Java et PHP précisent les exigences liées aux logs selon le langage.

#### 2.5 Audit

Les informations d’audit doivent être liées à un contexte légal explicite.
Les informations d’audit sont archivées sur une période légale souvent longue : le mécanisme d’audit doit
permettre de stocker et d’accéder à l’information sur la totalité de la période légale.
Un audit peut contenir des informations confidentielles : le mécanisme d’audit doit adresser les contraintes de
confidentialités requises : l’accès aux informations auditées doit être strictement restreint aux personnes ou
rôles désignés par le propriétaire de ces données.
Dans le cas du logging d’audit, il a été convenu qu’un pattern unique et identifiable doit être systématiquement
appliqué. Ce pattern sera utilisé à des fins de filtrage, afin d’être envoyé sur un opérateur d’indexation distinct,
aux accès restreints. Ainsi, tous les logs de ce type doivent être préfixés par :
[ACV-AUDIT]

#### 2.6 Licence

Le type de licence doit être clarifié avant l’établissement du contrat de réalisation avec l’Etat-de-Vaud et doit
clairement définir la notion de propriété intellectuelle et de droit d’usage du code produit.
Le droit d’usage ne doit pas être limité dans le temps et couvrira l’utilisation et le droit de modification de
l’application dans le cadre de l’utilisation par l’Etat-de-Vaud de l’application.
Sans spécification de la licence dans le document de contrat cadre une mention précisera que le code appartient
à l’Etat de Vaud et ne peut être réutilisé sans son autorisation.
Tout usage de librairie tierce faisant l’objet de licence restrictive quant à l’usage de la librairie ou de licence
commerciale doit être validé par l’architecte et le responsable du projet.

#### 2.7 Tests unitaires et d’intégration

Tout code produit pour l’Etat-de-Vaud doit être produit avec des tests unitaires qui doivent pouvoir être exécutés
de façon autonome dans les environnements informatiques de l’Etat de Vaud.
Selon la criticité, un taux de couverture minimale du code par les tests sera préalablement défini avec l’équipe
en charge de la qualité et des tests (QA : quality assurance). Un taux de couverture minimum de 60% du code
applicatif backend est exigé, et de 30% pour le frontend.
Les tests unitaires doivent être maintenus : tout nouveau problème (bug) identifié durant le cycle de vie de
l’application devra être associé à un test unitaire correspondant.
Veuillez-vous référer aux annexes Java et PHP en fin de document pour les détails.

## Page 9 / 34

#### 2.8 Conventions

##### 2.8.1 Codage

```text
Le langage utilisé pour nommer les procédures, méthodes, propriétés ou objets doit être en langue anglaise sauf
dans le cas d’une nomenclature métier très spécifique où le français est autorisé. Toutefois les caractères
accentués sont proscrits pour le nommage de ces objets.
Le code doit :
        o         correspondre aux standards de la technologie utilisée
        o         être commenté en langue française
        o         être lisible
L’indentation du code source doit être faite avec des caractères d’espacement afin de conserver la structure
d’indentation quel que soit l’éditeur utilisé.
```

##### 2.8.2 Sérialisation des dates

Lorsque des dates doivent être échangées entre systèmes (machine to machine), entre un backend et un
frontend (par exemple un client http en javascript qui récupère une donnée du backend en JSON), le format de
date doit être lisible immédiatement et privilégier le format ISO 8601.
Le traitement des dates, leur sérialisation, et leur persistance doivent être faits en UTC et indiquer la
timezone universelle. L’affichage dans une interface utilisateur pourra ainsi se faire selon la timezone de
l’utilisateur.

```text
                       Exemple                                       Explication
                       2019-09-07T-15:50+00                          À 15:50, le 07/09/2019 dans le
                                                                     fuseau horaire du temps
                                                                     universel. Format à privilégier
                       2019-09-07T15:50+00Z                          Toujours à 15:50, le 07/09/2019
                                                                     dans le fuseau horaire du temps
                                                                     universel avec le complément «
                                                                     Z » dans la notation
```

##### 2.8.3 Livrables

L’intégralité du code applicatif est considérée comme un livrable.
Tous les fichiers textuels (code source, code sql, configuration, …) doivent utiliser l’encodage en caractère UTF-
8 (restreint aux caractères occidentaux).
Le code source ainsi que les ressources associées (xml, configuration, images, …) devront être intégrés et
correctement versionnés dans l’outil de gestion de version de source de l’Etat-de-Vaud.

## Page 10 / 34

Le code exécutable destiné aux déploiements doit toujours pouvoir être reconstruit à partir du mécanisme de
construction intégré dans le livrable. Ce mécanisme doit produire un hash (SHA1 préférentiellement ou MD5)
identifiant de façon unique chaque module exécutable produit.
Une release note de livrable doit toujours être livrée avec le code source.
Voir les prescriptions de la 03.2 Directive Standard de déploiement

#### 2.9 Outils

##### 2.9.1 Gestion de source

###### 2.9.1.1 Accès

Les accès au code source d’un projet doivent être validés par le chef de projet ou par le GA. Il est également
responsable de la suppression de ces accès quand cela est nécessaire.

###### 2.9.1.2 Sécurité

Aucune information sensible ne doit être présente dans le code source ou les commentaires (mot de passe chiffré
en dur, chaine de connexion aux bases de données, données métier confidentielles).

###### 2.9.1.3 Gestion de version de code source

La solution de version de code source GIT (via la plateforme BitBucket de la DGNSI) est la solution imposée pour
les développements externalisés de l’Etat-de-Vaud.
La solution de version de code source Subversion n’est plus autorisée : les anciens projets Subversion ont été
migrés sous GIT.
Le code source doit être synchronisé avec le référentiel de version de code le plus fréquemment possible pour
les développements externes avec une fréquence minimale d’une fois par mois.

##### 2.9.2 Génération de code

Les outils, librairies et plugins de génération de code sont soumis à des restrictions, ils doivent être formellement
validés.

###### 2.9.2.1 Définition

Le code source est par principe, tout ce qui a été écrit par un être humain.
Le code généré est tout ce qui a été écrit par une machine, même si ce code généré est lisible et
compréhensible par un être humain.

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4c88647d-a6b5-409a-af57-e1f8e86059b9/03.2+Directive+Standard+de+deploiement.pdf

## Page 11 / 34

###### 2.9.2.2 Outils

```text
Les outils de génération de code suivants sont acceptés au sein des projets de la DGNSI :
 Nom                                        URL                                          Type
 Lombok                                     https://projectlombok.org/                   Addon du compilateur
 MapStruct                                  https://mapstruct.org/                       Addon du compilateur
```

Tout autre outils ou librairie de génération de code est proscrit, les exceptions devront faire l’objet d’un
traitement selon la directive 02.3 procédure traiter les demandes d exception aux standards et à la sécurité
[10].

##### 2.9.3 Build

Le mécanisme de construction de l’application doit être automatisé et produire les artefacts de déploiement
applicatif.
La livraison de l’application doit contenir tous les outils nécessaires à sa construction, y compris les outils de
génération de code si ceux-ci ont été explicitement acceptés selon la directive 02.3 procédure traiter les
demandes d exception aux standards et à la sécurité [10]
Liquibase doit être utilisé pour l’exploitation des artefacts SQL. Lorsque son utilisation n’est pas possible, les
scripts SQL doivent être produits au moment du build applicatif.
Le contenu de ces artefacts est décrit dans la directive de standard de déploiement [4].
Chaque construction de l’application doit également exécuter automatiquement les tests unitaires et produire
un rapport de tests.

#### 2.10 Documentation

Une documentation approfondie et non ambiguë du code source sur les contrats d’usage publics exposés par le
code (interfaces, structures de données, classes de façade, …) est requise et en particulier sur les services et
tous les objets consommés ou produits par ces services.
Une attention particulière doit être portée sur les exceptions qui peuvent être lancées, les conditions initiales
attendues et le support du multithreading.
Cette documentation doit être intégrée au code source à l’aide des outils de documentation spécifiques au
langage concerné.
Chaque fichier source doit appliquer le « template » de documentation de code source fournie par la DGNSI.
REF TEMPLATE DE DOCUMENTATION DE CODE SOURCE [5]
REF DIRECTIVE STANDARD DE DÉPLOIEMENT [4]

REF DIRECTIVE ELABORER MAINTENIR LES SOLUTIONS [6]

#### 2.11 Procédure de livraison

La procédure de livraison est décrite dans le document « Directive Standard de Déploiement » [4]

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/78487380-175b-40d3-adfa-a9cf8b959e89/02.3+Proc%c3%a9dure+Traiter+les+demandes+d+exception+aux+standards+et+%c3%a0+la+s%c3%a9curit%c3%a9.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4c88647d-a6b5-409a-af57-e1f8e86059b9/03.2+Directive+Standard+de+deploiement.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/bf10f1ac-ee43-406d-8c7e-45c18c96c070/03.2+Directive+Elaborer+et+maintenir+les+solutions.pdf

## Page 12 / 34

#### 2.12 Sécurité

L’application doit respecter les ‘best practices’ courantes des outils et frameworks utilisés.
L’application doit prendre en compte le traitement des 10 risques de sécurité OWASP [8].

Au minimum, les exigences ci-dessous doivent faire partie de tout développement :
- Le fait que le logiciel développé ne doit inclure aucun « backdoor », « trapdoor » ou autre mécanisme
permettant de contourner la sécurité en place
- Le fait que le logiciel développé ne doit inclure aucun accès non documenté
- La vérification et la confirmation des saisies des utilisateurs ou flux entrants
- L’application des principes de sécurité et de protection de la vie privée dès la conception et par
défaut (Security and Privacy by Design and by Default) est prise en compte
- 
Pour plus de détails sur les exigences de sécurité, consultez la directive « Sécurité dans les développements et
acquisitions » [9]

Liens PDF (annotations de la page) :

- https://www.owasp.org/
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/3c0c6ff3-f8f3-4e9f-9372-5bbd7a035ac7/05.2+Directive+S%c3%a9curit%c3%a9+dans+les+d%c3%a9veloppements+et+acquisitions_SX3028.pdf

## Page 13 / 34

### 3 INDICATEURS DE PERFORMANCE

ET MÉTRIQUES DE CONTRÔLE

```text
Indicateurs de résultats                           Définitions
```

```text
Acceptation et suivi des livrables                 Un historique de suivi et d’acceptation du livrable fourni par
                                                   l’équipe de développement, en lien avec le cycle de
                                                   déploiement/test (décrit dans la directive de standard de
                                                   déploiement).
                                                   Ceci afin de conserver une trace historique pour chaque
                                                   livrables de bout en bout.
                                                   Les informations faisant partie de cet indicateur sont :
                                                            •    N° de version, date et signature des acteurs suivant :
                                                            •    réception du livrable reçu du développeur
                                                            •    testeur/acceptation en validation
                                                            •    déploiement en production
Couverture de code testé                           % de code couvert par les tests unitaires. Pour rappel, un
                                                   minimum de 60% est exigé pour le backend, et 30% pour le
                                                   frontend.
OWASP top 10                                       Nombre de vulnérabilités OWASP découvertes et non traitées
Conformité du livrable                             Selon 03.2 Directive Standard de déploiement
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4c88647d-a6b5-409a-af57-e1f8e86059b9/03.2+Directive+Standard+de+deploiement.pdf

## Page 14 / 34

### 4 ANNEXES

#### 4.1 Annexe 1: développements JAVA

Les règles définies dans cette annexe sont spécifiques à la plateforme Java et ne s’appliquent pas aux autres
plateformes de développement autorisées à l’AdmCV

##### 4.1.1 JVM et langages autorisés

La JVM est un interpréteur/compilateur optimisé qui exécute des instructions portables appelé bytecode. Ce
bytecode peut être produit par la compilation ou l’interprétation à la volée de différents langages : Java, Scala,
Groovy, Kotlin, etc….
Les applications développées pour l’AdmCV doivent utiliser le langage JAVA en mode compilé mais l’usage de
code de script interprété dynamiquement (groovy par ex.) est autorisé quand il ne peut pas être implémenté en
JAVA ou qu’une contrainte technique (framework ou conteneur d’exécution par exemple) en impose l’usage
(Activiti ou Bonita BPM par ex.).
Les langages de script en mode interprété qui sont autorisés pour la JVM sont Groovy, Javascript pour la JVM
(rhino mais plus JDK Nashorn qui sera abandonné à partir de Java 12) ou Java lui-même (depuis Java 8).
Les applications existantes basées sur Java 7 ou Java 8 peuvent encore utiliser la version Java 8 Oracle qui fait
l’objet d’un contrat de support entre Oracle et la DGNSI jusqu’en 2022. Néanmoins il faut être conscient que la
dette technique ne fera que croitre avec le temps.
Pour les nouveaux développements, les sources doivent cibler la dernière version du JDK homologuée par la
DGNSI, si cette homologation a eu lieu il y'a au moins 2 ans.
Exemple :
La dernière version du JDK homologué à la DGNSI l’a été le 10 janvier 2022. Jusqu'au 10 Janvier 2024, il est
possible de livrer un projet avec une version de JDK antérieure à la dernière homologation comme cible de
compilation pour les tests de recette finaux. A compter du 11 janvier 2024, ce n'est plus possible : l'application
DOIT utiliser la dernière version de JDK homologuée en date.
Les technologies Applets et Webstart sont interdites pour les nouveaux développements : elles ne sont de toute
façon plus disponibles en standard dans les JRE 11 ou plus (environnement Java d’exécution).
L’écosystème de librairies et frameworks devra être compatible avec la version de Java utilisée (particulièrement
pour Spring et Hibernate).
Les extensions ou outils propriétaires ou faisant l’objet de licence restrictive ne doivent pas être utilisées.

###### 4.1.1.1 Cohérence et standardisation

La structure du projet doit être cohérente et industrialisable : tout ce qui est nécessaire à la construction du
projet applicatif doit être contenu dans la structure du projet : le projet doit pouvoir être reconstruit à tout
moment dans l’environnement de l’AdmCV.
Pour des raisons de sécurité évidente, la mise en production, validation ou intégration des livrables applicatifs
développés pour l’AdmCV devra s’appuyer sur des livrables exclusivement construits dans l’environnement de
l’AdmCV : aucun livrable ‘prêt à l’emploi’ provenant de l’extérieur ne sera accepté.
Note : les dépendances du projet sur des librairies tierces sont acceptées si elles utilisent des repositories
connus : maven central, sonatype, jboss, spring. Des librairies ne provenant pas de ces repositories ne peuvent
être utilisées que si l’architecte et le responsable du projet ont donné leur accord.

## Page 15 / 34

La structure des répertoires du projet applicatif et le mécanisme de construction de l’application devront
respecter les règles décrites ci-après.

##### 4.1.2 Mécanisme de gestion de dépendance et de compilation

###### 4.1.2.1 Maven

Maven est, sauf exception justifiée, le mécanisme de référence pour la construction des applications JAVA qui
sont développées pour l’AdmCV.
On rappelle que les livrables exécutables (JAR, WAR, …) qui seront déployés doivent être produit dans
l’infrastructure de l’AdmCV.
Note : La gestion des releases doit être de préférence faite avec le plugin Maven Release Plugin
http://maven.apache.org/maven-release/maven-release-plugin/

##### 4.1.3 Convention de codage

La recommandation SUN/Oracle est obsolète (elle date de 1999) :
http://www.oracle.com/technetwork/java/codeconvtoc-136057.html

```text
Nous recommandons de suivre les conventions modernes suivantes :
            -      pour les recommandations générales de codage
      https://www.securecoding.cert.org/confluence/display/java/Java+Coding+Guidelines
            -      pour le style de codage
      https://google.github.io/styleguide/javaguide.html
```

Les classes et méthodes publiques ainsi que les classes privées doivent obligatoirement être documentées avec
JavaDoc.
Les méthodes privées doivent être documentées si cela s’avère nécessaire à leur compréhension.
Les noms (classe, méthodes, variables, paramètres) doivent être significatifs et toujours compréhensibles dans
leur contexte d’utilisation. Utilisez les commentaires à bon escient et quand ils apportent une réelle valeur
ajoutée à la lecture directe du code.
Le niveau d’indentation recommandé est de 4 espaces.
La langue utilisée pour le nommage des entités de code (classe, variables, …) est l’anglais sauf si le domaine
métier est trop spécialisé et pas ou mal maitrisé en anglais. Dans ce cas l’usage du français est autorisé.
L’usage de caractères exotiques (symboles grec par ex.) est proscrit.
L’usage du caractère ‘_’ comme identifiant de variable est interdit (par exemple dans les blocs ‘catch’).

Liens PDF (annotations de la page) :

- http://maven.apache.org/maven-release/maven-release-plugin/
- http://www.oracle.com/technetwork/java/codeconvtoc-136057.html
- https://www.securecoding.cert.org/confluence/display/java/Java+Coding+Guidelines
- https://google.github.io/styleguide/javaguide.html

## Page 16 / 34

##### 4.1.4 Bonnes pratiques

Nos recommandations s’entendent pour Java 8 ou plus.

###### 4.1.4.1 Structure des modules (package java)

Afin de normaliser et d’uniformiser le nom des packages Java, nous recommandons l’usage des conventions
Oracle :
http://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html
Le choix d’une règle pour la structure des packages est un sujet complexe sans vérité absolue mais l’approche
décrite dans le lien suivant est l’approche recommandée par l’AdmCV :
http://stepaheadsoftware.blogspot.com.au/2012/06/java-package-name-structure-and.html
L’organisation respecte une structure primaire basée sur le modèle en couches (vue, services métier, entités
métier, persistance/intégration) ainsi qu’une sous organisation par fonctionnalité qui permet d’affiner la
structure des couches de façon logique.

Deux règles essentielles :

- La séparation entre code publique destiné à un usage hors du module et code purement interne au
module.
- Aucune dépendance cyclique directe ou transitive entre modules.
La décomposition modulaire doit respecter les règles de cohésion fonctionnelle maximum : sont regroupées
dans un même module les entités qui doivent travailler de concert pour réaliser une fonctionnalité métier
clairement identifiée.
Remarques sur les modules d’utilitaires
Des fonctions ou types utilitaires sont souvent nécessaires. Une bonne pratique consistent à les regrouper dans
des classes sous formes de méthodes statiques et à utiliser le mécanisme de ‘import static’. De fait l’usage de
ce type de classe offre un nouveau mécanisme de modularisation plus fin que celui de ‘package’ mais qui sera
normalement restreint au code utilitaire mais pas au code métier.

###### 4.1.4.2 Gestion des ressources

L’utilisation de ressources qui nécessitent une fermeture explicite (et qui implémente l’interface Closeable)
doit s’appuyer sur le mécanisme de gestion automatique des ressources disponible depuis Java 7 afin de
simplifier le code et de le rendre plus robuste.
Voir http://www.oracle.com/technetwork/articles/java/trywithresources-401775.html

###### 4.1.4.3 Gestion des exceptions

La gestion correcte des exceptions est vitale pour garantir un fonctionnement robuste
Voir http://literatejava.com/exceptions/ten-practices-for-perfect-java-exception-handling/

Liens PDF (annotations de la page) :

- http://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html
- http://stepaheadsoftware.blogspot.com.au/2012/06/java-package-name-structure-and.html
- http://www.oracle.com/technetwork/articles/java/trywithresources-401775.html
- http://literatejava.com/exceptions/ten-practices-for-perfect-java-exception-handling/

## Page 17 / 34

Attention : il faut absolument distinguer les erreurs (non récupérables) des exceptions (qui elles sont
récupérables). Une exception ne doit jamais être utilisée comme mécanisme de transmission de valeurs ou de
contrôle de flux en condition normale car elle dégrade significativement les performances de la JVM ainsi que
la lisibilité du code.

###### 4.1.4.4 Equals et Hashcode

Toute classe pouvant être utilisée dans des collections ou qui est persistante doit obligatoirement implémenter
correctement les méthodes ‘equals’ et ‘hashcode’
Voir http://javarevisited.blogspot.ch/2011/02/how-to-write-equals-method-in-java.html
Attention : la génération de code automatique que certains outils (éditeur de code ou librairies utilitaires)
proposent n’est pas toujours efficiente ou valide dans le contexte de l’application. Cette pratique n’est pas
interdite mais il faut systématiquement vérifier le code produit.
Note : est recommandé le code généré par l’IDE IntelliJ ou par la librairie Apache Commons Lang. Lombok est
utilisable aussi pour générer le code redondant.

###### 4.1.4.5 Généricité

L’utilisation du type Java de base ‘Object’ est fortement déconseillée : il faut, dans la mesure du possible,
typer le plus précisément possible les classes ou variables utilisées dans le code applicatif. Les avantages sont
une détection plus précoces des erreurs et une meilleure documentation (implicite) du code ainsi que des
capacités de factorisation bien plus importante.

Voir :
https://docs.oracle.com/javase/tutorial/java/generics/
http://javarevisited.blogspot.ch/2011/09/generics-java-example-tutorial.html
http://www.journaldev.com/1663/java-generics-tutorial-example-class-interface-methods-wildcards-
and-much-more

###### 4.1.4.6 Allocation des objets

L’allocation des objets a un impact direct sur la consommation mémoire et les performances de la JVM au
travers du mécanisme de garbage collector configuré.
Il ne faut jamais garder une référence sur un objet plus longtemps que nécessaire : l’usage de pool n’est
justifié que pour des objets à durée de vie longue ou à la création coûteuse et réutilisable.
Utilisez les patterns singleton et flyweight à bon escient.
Voir :
http://www.journaldev.com/1377/java-singleton-design-pattern-best-practices-with-examples
L’usage de valeurs énumérées doit se faire systématiquement au travers des Enum java.

Liens PDF (annotations de la page) :

- http://javarevisited.blogspot.ch/2011/02/how-to-write-equals-method-in-java.html
- https://docs.oracle.com/javase/tutorial/java/generics/
- http://javarevisited.blogspot.ch/2011/09/generics-java-example-tutorial.html
- http://www.journaldev.com/1663/java-generics-tutorial-example-class-interface-methods-wildcards-and-much-more
- http://www.journaldev.com/1377/java-singleton-design-pattern-best-practices-with-examples

## Page 18 / 34

###### 4.1.4.7 Multithreading

Il est important de paralléliser efficacement le code à la condition que cela ne nuise pas à sa compréhension et
à sa maintenance.
Le code doit dans la mesure du possible être ThreadSafe et quand cela n’est pas le cas, il faut que cela soit
explicite dans la documentation JavaDoc et les commentaires du code. Il ne faut pas utiliser les collections
globalement ‘synchronisées’ quand ce n’est pas strictement nécessaire.
Il faut minimiser l’utilisation de variables mutables et privilégier l’utilisation de variable ‘final’ : cela permet
de réduire les effets de bords indésirables et rend le code plus compréhensible (moins de parties changeantes).
On privilégiera une approche ‘fonctionnelle’ où un traitement (méthode ou fonction) reçoit explicitement les
données nécessaires (paramètres) et produit en retour un résultat sans effet de bord.
L’usage des bonnes abstractions est essentielle : utilisez correctement le package java.util.concurrent !
L’usage assez répandu du ForkJoinPool standard du JDK doit être fait de façon réfléchie : aucun traitement
bloquant ne doit être utilisé avec ce pool. D’autre part l’utilisation de ThreadLocal avec ce pool est fortement
déconseillée à cause de mécanisme de work stealing qui lui est propre.
Voir :
https://docs.oracle.com/javase/tutorial/essential/concurrency/index.html
http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/package-summary.html
https://docs.oracle.com/javase/tutorial/essential/concurrency/atomicvars.html

###### 4.1.4.8 Injection de dépendances

Le code produit doit être facilement isolable et testable.
Il faut appliquer les principes de l’injection de dépendance tels que préconisé par les frameworks Spring ou
Guice !
Voir :
http://www.vogella.com/tutorials/DependencyInjection/article.html
https://spring.io/docs
https://github.com/google/guice/wiki/Motivation
Il existe plusieurs styles d’injection, il faut dans la mesure du possible éviter la création d’instances qui soient
dans un état intermédiaire (pas suffisamment initialisées pour être utilisées et attendant l’injection de
dépendances ultérieures pour être utilisable) : on favorisera l’injection de dépendance à la construction de
l’instance (par constructeur ou via le design pattern factory).
L’usage du framework Spring est privilégié mais exceptionnellement dans le cas d’environnement très
contraignant (performance ou taille de code limité) le framework Google Guice peut être autorisé sur
justification.

Liens PDF (annotations de la page) :

- https://docs.oracle.com/javase/tutorial/essential/concurrency/index.html
- http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/package-summary.html
- https://docs.oracle.com/javase/tutorial/essential/concurrency/atomicvars.html
- http://www.vogella.com/tutorials/DependencyInjection/article.html
- https://spring.io/docs
- https://github.com/google/guice/wiki/Motivation

## Page 19 / 34

###### 4.1.4.9 Usage des Reactive Streams

Le modèle réactif peut être utilisé avec les versions adéquates de Spring ou RxJava via l’API des Reactive
Streams.
Avertissement : l’usage d’un modèle de programmation réactif basé sur les Reactive Streams n’est utile que si
aucun traitement dans la séquence exécutée n’est bloquant. Il suffit d’une seule étape bloquante pour que les
bénéfices de la programmation réactive ne se matérialisent pas et dans ce cas, il est préférable d’utiliser les
modules d’entrée sortie (Spring Rest, et Spring Data) en mode bloquant classique.
Les modules Spring WebFlux et Spring Data réactif peuvent être utilisés si le modèle réactif est choisi.
WebFlux nécessite une API de servlet 3.1 ou plus qui doit être supportée par le conteneur applicatif (par ex.
Tomcat) si l’application est destinée à être déployée dans ce type de conteneur.
Les applications destinées à être déployées sous Tomcat peuvent utiliser WebFlux avec le moteur d’entrée sortie
de Tomcat. Les applications autonomes qui le nécessitent peuvent utiliser le module Netty du module Spring
WebFlux.

###### 4.1.4.10 Design Patterns

L’usage de design patterns est recommandé s’il réduit la complexité et améliore la compréhension du code.
L’usage abusif de design patterns doit par contre être évité !
Voir :
Design Patterns: Elements of Reusable Object-Oriented Software ISBN 0201633612 (version anglaise)
Design Patterns : Catalogue de modèles de conceptions réutilisables - Éditions Vuibert - 1999 - 490 pages - ISBN
2711786447

###### 4.1.4.11 Gestion des propriétés de configuration

Les propriétés de configuration spécifiques aux environnements doivent être intégrées dans un repository dédié
au sein de fichiers respectant un nommage strict (deployunit-ENV.properties). L'application, lorsqu’elle
s’exécute sur le serveur cible, ou localement sur le poste du développeur, doit être en mesure de consommer
ces fichiers de propriétés qui seront renommés ‘credentials.properties’ et environment.properties’ par DevEx
lors du déploiement.
Voir 03.2 Directive Standard de déploiement à propos du repository de configuration.

Liens PDF (annotations de la page) :

- http://fr.wikibooks.org/wiki/Sp%C3%A9cial:Ouvrages_de_r%C3%A9f%C3%A9rence/2711786447
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4c88647d-a6b5-409a-af57-e1f8e86059b9/03.2+Directive+Standard+de+deploiement.pdf

## Page 20 / 34

###### 4.1.4.12 Accès au filesystem

Lorsque des accès au filesystem sont nécessaires, il faut obligatoirement privilégier l'utilisation de variables
d'environnement, telles qu'elles sont fournies sur les VM (LOG_DIR, DATA_DIR CONF_DIR, etc). Les variables
disponibles sont référencées dans le tableau ci-dessous

```text
 Environnement                Java                                              Description
 PROJECT_DIR           ch.vd.projectDir Racine du container applicatif
 DEPLOY_DIR            ch.vd.deployDir         Racine du répertoire du livrable applicatif
 CONF_DIR              ch.vd.configDir         Racine du répertoire de configuration
 DATA_DIR              ch.vd.dataDir           Racine du répertoire dans lequel l’application peut persister
 LOG_DIR               ch.vd.logDir            Racine du répertoire des logs
 APP_NAME              ch.vd.appName           Nom de l’application
```

###### 4.1.4.13 Configuration des datasources

La configuration des datasources doit se faire au sein même de l'application (properties) afin d'éviter toute
modification d'infrastructure (pas de JNDI, etc) et pour faciliter la mise en route sur un poste local.

###### 4.1.4.14 Contextes applicatifs

Garder à l'esprit que l'application sera servie sur plusieurs contextes applicatifs si elle est protégée derrière le
portail SSO (ie. context-path). A ce titre, le livrable produit doit être agnostique de l'environnement car déployé
sur tous les environnements disponibles.
Le context-path doit donc être une propriété paramétrable, présente ou définie dans les fichiers de
configurations applicatifs. (ex : pour spring-boot, il s’agit de la propriété server.servlet.context-path).
Il en va de même pour le ‘base href’ des applications angular, qui doit de toute façon être synchronisé avec le
context-path.

##### 4.1.5 Logging

Ce chapitre complète le chapitre 2.4.2 de la directive en précisant les exigences spécifiques au développement
Java.

###### 4.1.5.1 Niveau de détail et confidentialité

Pour rappel, il est important d’enregistrer toutes les informations nécessaires :
- à la compréhension de l’activité sur laquelle porte le log
- à l’ordonnancement des activités entre elles
- à l’identification du thread qui exécute l’activité.
De même il ne faut jamais enregistrer d’information confidentielle en clair.

## Page 21 / 34

Il faut utiliser à bon escient le mécanisme MDC (mapped diagnostic context) afin de correctement
contextualiser l’information enregistrée dans le cas d’une application multithread par exemple.
Voir :
http://www.javacodegeeks.com/2011/01/10-tips-proper-application-logging.html
http://www.javacodegeeks.com/2013/01/effective-logging-in-javajee-mapped-diagnostic-context.html

###### 4.1.5.2 Performance et volumétrie

Comme indiqué au chapitre 2.4.2, les fichiers doivent enregistrer les informations sur un fichier ou les envoyer
sur un socket réseau : l’enregistrement en base de données est interdit car il dégrade fortement les
performance.
De même, il faut être attentif au volume de données enregistrées : il faut limiter au strict nécessaire les
informations enregistrées.

###### 4.1.5.3 Librairies

L’usage de librairies de log doit se faire obligatoirement via une API de log neutre : SLF4J est la librairie
choisie.
Deux librairies d’implémentation sont autorisées : Logback et Log4j 2 (la version 1 ne doit plus être utilisée).
Remarque : ces 2 librairies permettent de changer le niveau de log dynamiquement via JMX, cette
fonctionnalité est utile en production et doit être disponible dans l’application

###### 4.1.5.4 Utilisation des niveaux de log

SLF4j propose 4 niveaux de log (dans l’ordre croissant d’importance): TRACE, DEBUG, INFO, WARN, ERROR,
FATAL.
A noter que les sévérités TRACE et FATAL ne sont pas utilisées dans ce document et leur utilisation est en
général fortement déconseillée car toutes les implémentations ne les supportent pas.
En production, les messages de sévérité DEBUG ne doivent pas être activés, alors que tous les autres messages
de sévérité supérieure ou égale à INFO doivent être enregistrés.
Le tableau suivant donne les cas d’utilisation des niveaux des logs du plus détaillé au plus spécifique:

```text
  Niveau         Description / Utilisation
  DEBUG          Pour des données destinées au développeur afin de permettre le debugging de l’application.
                 Ces données ne sont pas à destination du métier ou des utilisateurs finaux de l’application et ne
                 doivent pas apparaître en production. Ce sont typiquement la valeur des paramètres, la taille
                 d’un tableau, nombre de connexions, etc.
  INFO           Pour des informations ayant une signification applicative (voire métier) indiquant le (bon)
                 déroulement de l’application à l’exploitant.
                 e.g. Utilisateur connecté, fonction(nalité) en cours de traitement, étape, processus…
```

Liens PDF (annotations de la page) :

- http://www.javacodegeeks.com/2011/01/10-tips-proper-application-logging.html
- http://www.javacodegeeks.com/2013/01/effective-logging-in-javajee-mapped-diagnostic-context.html

## Page 22 / 34

```text
  WARN            Pour des situations prévues mais sortant du déroulement habituel/ordinaire du système.
                  e.g. Lorsqu’un fichier de configuration n’est pas trouvé, le programme peut utiliser des valeurs
                  par défaut hard-coded. Dans ce cas, il convient d’en avertir l’exploitant avec un message de
                  sévérité WARN, qui contiendrait par exemple le chemin absolu du fichier attendu mais non
                  trouvé.
  ERROR           Pour des erreurs applicatives (exceptionnelles) qui sortent du déroulement normal du système.
                  Toutefois le système reste dans un état consistant.
                  e.g. Lorsqu’on recherche une entrée dans une base de données avec un id / clé primaire et que
                  cette entrée n’existe pas, c’est une erreur. En revanche si l’on recherche une entrée par une
                  expression régulière et que l’entrée n’existe pas, ce n’est pas une ERROR…
```

##### 4.1.6 Monitoring et Supervision

Veuillez consulter la directive « Gestion surveillance et journalisation » [7]
Il faut distinguer la supervision applicative de la supervision métier.
La supervision métier transverse est assurée par le mécanisme de BAM (Business Activity Monitoring) de
l’AdmCV. Ce mécanisme n’est pas décrit dans ce document. L’utilisation de log spécifique complémentaire est
possible si l’on souhaite ajouter des détails qui ne sont pas utilisable par le BAM.
La supervision applicative doit uniquement être assurée par des points de contrôle ou mesure JMX. Ils doivent
impérativement être détaillés et expliqués dans le document de spécification de l’application.
Nous recommandons l’usage de la librairie ‘ Metrics’ qui simplifie et normalise l’exposition des mesures JMX
https://dropwizard.github.io/metrics/3.1.0/
La librairie shared-jmx de la DGNSI est recommandée pour toutes les extensions JMX qui ne seraient pas
couverte par la librairie metrics.
L’usage de la librairie de log pour le TAM (Technical Activity Monitoring) développée par la DGNSIest fortement
recommandée si le code produit doit être monitoré par les outils de la DGNSI.

##### 4.1.7 Traçabilité des données persistées

```text
Afin de pouvoir mieux identifier la source d’une entrée dans la base de données d’une application (si elle en
possède une), il est demandé d’ajouter pour chaque table les 4 colonnes suivantes :
             -      USER_CREAT / USER_MODIF : Identifiant unique de l’utilisateur (humain ou technique) à
                    l’origine de la création de l’enregistrement ou de sa modification
             -      DT_CREAT / DT_MODIF : Date à laquelle l’enregistrement a été créé / modifié
```

##### 4.1.8 Jeux de données de tests

Afin d’anticiper le comportement de l’application en production, il est demandé de fournir une procédure
d’alimentation de la base de données dans une volumétrie conséquente et équivalente à celle imaginée en
production.

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/c30713f8-3ab1-488c-aae3-68276c595672/05.2+Directive+Gestion+surveillance+et+journalisation_SX3027.pdf
- https://dropwizard.github.io/metrics/3.1.0/

## Page 23 / 34

Cette procédure doit être sous la forme d’un batch intégré à l’application, afin qu’elle puisse être exécutée en
tout temps, sans redémarrage ou insertion SQL manuelle.
Elles doivent être intégralement générées, et donc ne doivent pas comporter de données personnelles pour des
raisons de confidentialité. Aussi, cette procédure ne doit pas être exécutable sur les environnements de
production.

##### 4.1.9 Tests

Tout code produit pour l’AdmCV, qu’il s’agisse d’une nouvelle application, lors d’une maintenance évolutive ou
lors d’une maintenance corrective, doit être livré avec des Tests Unitaires et d’Intégration.
Un Test Unitaire fonctionne en isolation en bouchonnant les dépendances ce qui permet de simuler tous les
comportements externes possibles.
Un Test d’Intégration fonctionne en utilisant les sources réelles de services ou de données.
Note : l’AdmCV utilise une plateforme de développement continue : Jenkins. Il est fortement souhaitable que
les tests unitaires soient compatibles avec cette plateforme.
Le framework de test de base est JUNIT5. Toutes ses extensions compatibles sont autorisées (xmlunit, dbunit,
…)

###### 4.1.9.1 Test Unitaire

Un test unitaire étant toujours réalisé en isolation, il est indispensable de bouchonner les dépendances. Pour
cela les librairies Mockito et PowerMock seront utilisées.
http://mockito.org/
http://code.google.com/p/powermock/
http://www.eventuallycoding.com/index.php/utiliser-mockito-et-powermock/
http://blog.netapsys.fr/etendez-les-fonctionnalites-de-mockito-grace-a-powermock/

L’ESB de l’AdmCV dispose de bouchons déjà prêt à l’emploi sous forme de librairie. Contacter la DGNSI pour les
obtenir.
Pour les applications exposant des services transversaux des bouchons doivent obligatoirement être développés
et disponibles sous forme de librairies documentées utilisables par d’autres projets Java.
Pour les autres types d’applications, la mise à disposition de bouchons sous forme de librairie est fortement
souhaitée.
Les tests unitaires doivent couvrir les cas d’usage nominaux ainsi que les cas d’erreurs ou d’exceptions
identifiés. Ils devront être complétés au fil du temps avec les nouvelles erreurs détectées : toute erreur
identifiée devrait être couverte par au moins un cas de test.
Si l’on veut faire des tests comportementaux (Behavior Test) alors le framework JBehave ou ses variantes doit
être utilisé.
http://jbehave.org/

Liens PDF (annotations de la page) :

- http://mockito.org/
- http://code.google.com/p/powermock/
- http://www.eventuallycoding.com/index.php/utiliser-mockito-et-powermock/
- http://blog.netapsys.fr/etendez-les-fonctionnalites-de-mockito-grace-a-powermock/
- http://jbehave.org/

## Page 24 / 34

###### 4.1.9.2 Test d’Intégration

Un test d’intégration est réalisé avec les vraies dépendances (services, sous-systèmes, bases de données, …).
Attention, veuillez-vous reporter à la section sur la structure d’un projet : ces tests ont un répertoire dédié
distinct de celui des tests unitaires.
Ces tests s’appuieront sur des scénarios JUNIT qui devront documenter les conditions initiales et terminales
attendues pour chacun des tests : les données utilisées par les tests d’intégration doivent obligatoirement être
fournies avec les tests, leur usage doit être idéalement transparent et si cela n’est pas possible, la procédure
d’usage doit être documentée.
Les tests doivent pouvoir être exécutés avec l’outil d’intégration continu Jenkins.
Voir :
https://dzone.com/articles/separating-maven-unit
http://www.javaworld.com/article/2074569/core-java/unit-and-integration-tests-with-maven-and-
junit-categories.html
Pour les tests d’intégration à une base de données, il faut préférer l’utllisation de H2 avec le dialect de la base
de données cible.

##### 4.1.10 Autres frameworks et librairies

###### 4.1.10.1 Version

Un projet applicatif qui démarre doit toujours utiliser les dernières versions majeures stables de ses
dépendances (librairies ou frameworks); un framework ou une librairie qui ne serait plus supporté ne doit
jamais être utilisé comme dépendance directe d’une application lors de sa réalisation.

###### 4.1.10.2 Framework généraux

Les frameworks suivant sont recommandés si leur usage est nécessaire.

```text
   Injection de                   Spring Framework et Spring Boot (http://projects.spring.io/spring-
   dépendances                    framework/)
                                  Spring est le framework recommandé pour l’injection de dépendance.
                                  L’écosystème Spring (Data, Boot, Batch, …) est autorisé.
                                  L’usage du framework Guice est autorisé sur justification seulement.
```

Contrainte de version :
    La version majeure ne doit pas être plus ancienne que 6 mois à la
date de livraison par le fournisseur pour les tests de recette finaux

Liens PDF (annotations de la page) :

- https://dzone.com/articles/separating-maven-unit
- http://www.javaworld.com/article/2074569/core-java/unit-and-integration-tests-with-maven-and-junit-categories.html
- http://projects.spring.io/spring-framework/

## Page 25 / 34

```text
Persistance                  JPA 2
Objet/Relationnel
                             Pour des raisons de portabilité et de pérennité, JPA 2 est le standard de
(ORM)
                             persistance ORM privilégié par l’Etat de Vaud.
                             Hibernate
                             http://hibernate.org/orm/
```

Contrainte de version :
    La version Hibernate doit être la version officielle associé à la version
du framework Spring ou Spring Boot utilisée

```text
                             Spring Data
                             Spring Data est une surcouche d’abstraction de persistance qui peut
                             fonctionner au-dessus de JPA ou Hibernate. Cette API est autorisée sans
                             restriction.
                             Contrainte de version :
                                      La version Spring Data doit être la version officielle associé à la
                                       version du framework Spring ou Spring Boot utilisée
Persistance                  L’accès direct aux données relationnelles est possible dans les cas simple (le
relationnelle                surcoût d’un framework ORM n’est pas justifié) ou si les besoins de
                             performance ou de traitement (traitement ensembliste plutôt qu’objet) le
                             justifie.
                             Dans ce cas nous autorisons les 2 frameworks suivants :
                             Spring JDBC
                             Qui est le framework recommandé pour les cas simples.
                             Contrainte de version :
                                      Spring JDBC fait partie de Spring et respecte donc les contraintes
                                       édictées pour Spring
```

```text
Transaction                  Si un besoin transactionnel XA est avéré, l’usage du gestionnaire de
                             transactions suivant est obligatoire :
                             Atomikos
                             http://www.atomikos.com/
                             Attention : la DGNSI dispose d’une licence commerciale qui est la version
                             imposée. Son usage par des tiers doit faire l’objet d’un agrément préalable.
```

```text
Securité                     Spring Security
                             Contrainte de version :
                                      Spring Security fait partie de Spring et respecte donc les contraintes
                                       édictées pour Spring
```

Liens PDF (annotations de la page) :

- http://hibernate.org/orm/
- http://www.atomikos.com/

## Page 26 / 34

```text
  Services Web                    Sauf besoin particulier (utilisation de SAML par ex.), les web services doivent
                                  suivre l’approche REST plutôt que SOAP.
                                  Veuillez-vous référer au chapitre 1.10.3
  Services Web SOAP               CXF
                                  http://cxf.apache.org/
                                  L’exposition de services en SOAP n’est plus autorisé par la DGNSI.
                                  Dans le cas on l’on doit consommer des services SOAP, le framework CXF sera
                                  utilisé
```

```text
                                  Contrainte de version :
                                           La dernière version sera utilisée à la date de livraison par le
                                            fournisseur pour les tests de recette finaux
  Utilitaires                     Apache (Commons, Pool, Lang, …)
                                  Lombok
                                  Contrainte de version :
                                           La dernière version sera utilisée à la date de livraison par le
                                            fournisseur pour les tests de recette finaux
  Gestion de la base de           L’utilisation de Liquibase est à privilégier pour la gestion des bases de
  données                         données (structure et données) à la simple generation de scripts SQL. Les
                                  autres libraries du même type (Flyway par exemple) ne sont pas autorisées.
```

###### 4.1.10.3 Frameworks pour les services REST

Les services REST prennent une importance grandissante dans les applications de l’AdmCV : l’usage d’IHM riche
(angular, ajax) qui s’appuie de plus en plus sur des services REST, la communication synchrone inter-
applicative, l’utilisation de format de données multiples, …
La maîtrise des technologies et des coûts de maintenance sur le long terme nécessite de limiter le nombre de
frameworks autorisés.

```text
Nous distinguons 2 cas d’utilisation principaux :
  Les applications basées sur Spring                               Le standard est Spring MVC ou Spring WebFlux
  Les applications non basées sur Spring                           Le standard est JAX-RS 2.
                                                                   L’implémentation sera basée sur la librairie Jersey
```

Les liens suivants permettent d’obtenir plus de détail sur ces standards et implémentation:
https://jax-rs-spec.java.net/
https://eclipse-ee4j.github.io/jersey/
http://cxf.apache.org/

Liens PDF (annotations de la page) :

- http://cxf.apache.org/
- https://jax-rs-spec.java.net/
- https://eclipse-ee4j.github.io/jersey/

## Page 27 / 34

###### 4.1.10.4 Frameworks provenant de la DGNSI

Les librairies utilitaires qui sont propres à la DGNSI et qui couvrent les besoins d’authentification IAM d’une
application et de communication avec l’ESB doivent être utilisées.
La librairie utilitaire qui couvre le monitoring n’a pas de statut obligatoire, une librairie externe équivalente
peut être utilisée.
Leur maintenance est assurée par les équipes internes de la DGNSI: leur pérennité est assurée.

```text
  Authentification               shared-iam                                        Usage obligatoire
  Client Java pour ESB           esb-client et sa librairie de bouchons            Usage obligatoire, avec connexion en
  de l’AdmCV                                                                       SSL. L’indisponibilté potentielle du
                                                                                   broker doit impérativement être
                                                                                   gérée correctement au niveau
                                                                                   applicatif.
  Monitoring                     shared-jmx pour les fonctionnalités               Usage optionnelle si une librairie
                                 non couverte par metrics                          équivalente est utilisée
  TAM                            tam.jar pour les log de monitoring                Usage optionnel
                                 TAM
  Spring Boot                    vd-spring-boot-starter                            Usage optionnel mais recommandé
```

## Page 28 / 34

##### 4.1.11 Squelette applicatif

Un squelette d’application, intégrant les principales librairies DGNSI est disponible. Il contient toutes les
librairies principales nécessaires à l’intégration sur nos infrastructures. Il est maintenu avec les dernières versions
de Spring Boot et d’angular, et est préconfiguré pour un déploiement via DevEx sur les containers dits
‘embedded’. Il contient d’autres fonctionnalités propres à IAM.
Son utilisation est fortement recommandée, et répond en général aux besoins courants en termes de
développement spécifique.

#### 4.2 Versions des composants constituant le livrable final

Lors de la réalisation d’une application, les standards technologiques doivent être respectés et les composants
importants suivants qui constituent le livrable doivent respecter les règles ci-dessous à la date de livraison pour
les tests de recette finaux:

Liste des composants :
- Angular : Une version majeure plus récente ne doit pas être plus ancienne que 6 mois.
- Spring Framework et Spring Boot : Une version majeure plus récente ne doit pas être plus ancienne que
6 mois.
- Hibernate : la version doit être compatible avec la version Spring Boot.

L’application doit être compatible avec le navigateur « Firefox version ESR ». »

#### 4.3 Annexe 2 : développements PHP

##### 4.3.1 Language

La version de l’implémentation du langage PHP supporté est : 5.6
L’application développée dans ce langage doit pouvoir être déployée dans un conteneur tel que décrit dans la
« Directive Standards technologiques » [3] et en respectant la « Directive Standard de déploiement » [4].

##### 4.3.2 Structure de projet

###### 4.3.2.1 Cohérence et standardisation

La structure du projet doit être cohérente et industrialisable : tout ce qui est nécessaire à la construction du
projet doit être contenu dans la structure du projet.
Ceci est indispensable car le projet doit pouvoir être reconstruit à tout moment dans l’environnement de
l’AdmCV.

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/4c88647d-a6b5-409a-af57-e1f8e86059b9/03.2+Directive+Standard+de+deploiement.pdf

## Page 29 / 34

Pour des raisons de sécurité évidente, la mise en production, validation ou intégration de livrables applicatifs
qui n’auront pas été construits dans l’environnement de l’AdmCV ne sera pas autorisée !
Pour ces environnements, les livrables devront avoir été construit dans l’environnement de l’AdmCV: aucun
livrable ‘prêt à l’emploi’ provenant de l’extérieur ne sera accepté.
La structure des répertoires du projet applicatif et le mécanisme de construction de l’application devront
respecter les règles décrites ci-après.

###### 4.3.2.2 Structure de répertoires

La structure de répertoire de base est basée sur les recommandations de l’outil de construction d’application
PHING:

https://www.phing.info
Il devra y avoir un répertoire racine reprenant la structure de projet, cette structure doit suivre les usages
définit du framework utilisé.
Toutefois, les éléments suivants doivent figurer dans la racine du projet :

```text
  build.xml             Fichier de construction PHING permettant de construire le livrable final et d’exécuter
                        les tests unitaires.
```

```text
  depend.json           Fichier de dépendances requises par l’application (format COMPOSER)
```

```text
  .htaccess             Surcharge de paramètres PHP et Apache 2.2
```

```text
  LICENSE.txt           Veuillez-vous référer à la directive de programmation pour la description du type de
                        licence autorisée
```

```text
  README.txt            Description rapide de l’application et de toute autre information utile au mainteneur du
                        projet (références, point d’attention, …)
```

Note : on rappelle qu’un Test Unitaire est censé fonctionner en pure isolation en bouchonnant les éventuelles
dépendances.

##### 4.3.3 Mécanisme de gestion de dépendance et de compilation

###### 4.3.3.1 PHING

PHING est, sauf exception justifiée, le mécanisme de référence pour la construction des applications PHP qui
sont développées pour l’AdmCV.

###### 4.3.3.2 COMPOSER

L’outil de gestion de dépendance de modules PHP utilisé est « COMPOSER »

Liens PDF (annotations de la page) :

- https://www.phing.info/

## Page 30 / 34

https://getcomposer.org/

##### 4.3.4 Convention de codage

Le standard PSR (PHP Specification Request) émis pas le "PHP Framework Interop Group" est la référence qui
décrit le cadre de base de codage PHP,
Notamment:
1. la convention de codage : PSR-2
http://www.php-fig.org/psr/psr-2/

2. l'interface de "logger" : PSR-3
http://www.php-fig.org/psr/psr-3/

3. l'intégration de messages HTTP : PSR-7
http://www.php-fig.org/psr/psr-7/

De plus, les conventions de codage / « best practices » additionnelles sont décrites dans le cadre de
l’utilisation de Framework tel que ceux référencé dans le chapitre §4.2.6.

##### 4.3.5 Bonnes pratiques

Consultez les bonnes pratiques pour la plateforme concernée par le développement.
Lors de développement de plugin, respectez les spécifications de la plateforme cible afin de permettre une
gestion indépendante du cycle de vie de la plateforme et les différents composants.

##### 4.3.6 Logging

Ce chapitre complète le chapitre 2.4.2 de la directive en précisant les exigences spécifiques au développement
PHP.

###### 4.3.6.1 Performance et volumétrie

L’utilisation de log a un impact non négligeable sur les performances de l’application.
Les logs doivent, sauf exception, être produits sur un fichier local.
Les logs doivent systématiquement être configurés dans un mode de rotation temporelle (file rolling) ce qui
permet de segmenter les informations en plusieurs fichiers par tranche de temps afin de faciliter leur
archivage et de ne pas saturer le système de fichier sur lequel ils sont écrits. La segmentation journalière est
recommandée. Si cela est possible, veuillez activer la compression automatique des fichiers qui ne sont plus
actifs.
L’encodage des logs doit être UTF-8.

Liens PDF (annotations de la page) :

- https://getcomposer.org/
- http://www.php-fig.org/psr/psr-2/
- http://www.php-fig.org/psr/psr-3/
- http://www.php-fig.org/psr/psr-4/

## Page 31 / 34

###### 4.3.6.2 Utilisation des niveaux de log

Les niveaux de log (dans l’ordre croissant d’importance): DEBUG, INFO, NOTICE, WARNING, ERROR, CRITICAL,
ALERT, EMERGENCY.
En production, les messages de sévérité DEBUG ne doivent pas être activés, alors que tous les autres messages
de sévérité supérieure ou égale à INFO doivent être enregistrés.
Le tableau suivant donne quelques contextes d’utilisation des sévérités des logs :

```text
  Sévérité        Description / Utilisation
  DEBUG           Pour des données destinées au développeur afin de permettre le debugging de l’application.
                  Ces données ne sont pas à destination du métier ou des utilisateurs finaux de l’application et
                  ne doivent pas apparaître en production. Ce sont typiquement la valeur des paramètres, la
                  taille d’un tableau, nombre de connexions, etc.
  INFO            Pour des informations ayant une signification applicative (voire métier) indiquant le (bon)
                  déroulement de l’application à l’exploitant.
                  e.g. Utilisateur connecté, fonction(nalité) en cours de traitement, étape, processus…
  NOTICE          Pour des événements ayant une signification applicativve (voir métier) importante voir
                  majeure.
                  e.g. Confirmation de commande, Signature/Validation d’une tâche
  WARNING         Pour des situations prévues mais sortant du déroulement habituel/ordinaire du système.
                  e.g. Lorsqu’un fichier de configuration n’est pas trouvé, le programme peut utiliser des
                  valeurs par défaut hard-coded. Dans ce cas, il convient d’en avertir l’exploitant avec un
                  message de sévérité WARNING, qui contiendrait par exemple le chemin absolu du fichier
                  attendu mais non trouvé.
  ERROR           Pour des erreurs applicatives (exceptionnelles) qui sortent du déroulement normal du
                  système. Toutefois le système reste dans un état consistant.
                  e.g. Lorsqu’on recherche une entrée dans une base de données avec un id / clé primaire et
                  que cette entrée n’existe pas, c’est une erreur. En revanche si l’on recherche une entrée par
                  une expression régulière et que l’entrée n’existe pas, ce n’est pas une ERROR…
  CRITICAL        Pour des erreurs applicatives (exceptionnelles) qui sortent du déroulement normal du
                  système. Ce niveau d’erreur indique que l’application a rencontré une erreur majeure, mais
                  qui ne nécessite pas de remontée d’alerte au gestionnaire d’application.
  ALERT           Pour des erreurs applicatives (exceptionnelles) qui sortent du déroulement normal du
                  système. Ce niveau d’erreur indique que l’application a rencontré une erreur majeure, et qui
                  nécessite une remontée d’alerte au gestionnaire d’application.
  EMERGENCY       Pour des erreurs indiquant que l’application n’est plus fonctionnelle et qu’une intervention
                  d’urgence du groupe d’exploitation est requise.
```

##### 4.3.7 Monitoring et Supervision

Veuillez consulter la directive « Gestion surveillance et journalisation » [7]

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/c30713f8-3ab1-488c-aae3-68276c595672/05.2+Directive+Gestion+surveillance+et+journalisation_SX3027.pdf

## Page 32 / 34

##### 4.3.8 Tests

Tout code produit pour l’AdmCV doit être livré avec des Tests Unitaires et d’Intégration.
Un Test Unitaire fonctionne en isolation en bouchonnant les dépendances ce qui permet de simuler tous les
comportements externes possibles.
Un Test d’Intégration fonctionne en utilisant les sources réelles de services ou de données.
Note : la DGNSI utilise une plateforme de développement continue : Jenckins. Il est fortement souhaitable que
les tests unitaires soient compatibles avec cette plateforme.
Le framework de test de base est « phpUnit ».

##### 4.3.9 Framework

La version du framework utilisé doit être une version récente, en cours de support officiel (Long Term
Support).
Les frameworks suivant sont recommandés.

```text
  SYMFONY 2        Version : 3.4
                   Fin de support principal : novembre 2017
                   Fin de support sécurité : novembre 2021
                   URL : https://symfony.com/
                   Documentation : https://symfony.com/doc/current/index.html
                   Best practices : http://symfony.com/doc/current/best_practices/index.html
                   Le périmètre d’utilisation du framework couvre les fonctions suivantes:
                        -    structure de projet Symfony
                        -    configuration (note : XML est préféré à Yaml)
                        -    logging (Monolog)
                        -    injection de dépendances
                        -    orm (Doctrine)
                        -    mvc (routing,controlleur,…)
                        -    templates (Twig)
                        -    formulaires
                        -    services (rest)
                        -    internationalisation (i18n)
                        -    sécurité
                        -    resources web (webassets)
                        -    test unitaire
```

Liens PDF (annotations de la page) :

- https://symfony.com/
- https://symfony.com/doc/current/index.html
- http://symfony.com/doc/current/best_practices/index.html

## Page 33 / 34

```text
                  Le framework doit être utilisé conformément aux bonnes pratiques du framework.
  ZEND            Version : 2.4
  Framework 2
                  Fin de support principal : n/a
                  Fin de support sécurité :         n/a
                  URL : http://framework.zend.com
                  Documentation : http://framework.zend.com/manual/current/en/index.html#user-guide
                  Coding standard : https://github.com/zendframework/zf2/wiki/Coding-Standards
                  Le périmètre d’utilisation du framework couvre les fonctions suivantes:
                       -    structure de projet Zend
                       -    mvc(routing, controllers,..)
                       -    orm
                       -    styling
                       -    internationalisation (i18n)
                       -    formulaires
                       -    injection de dépendance
                       -    configuration
                       -    logging
                  Le framework doit être utilisé conformément aux bonnes pratiques du framework et les règles
                  de codage du framework doivent être appliquées.
```

Les frameworks suivants sont réservés à un usage interne AdmCV et pour une réalisation par la DGNSI.

```text
  TYPO3 CMS       Version : 7 LTS (Long Term Support)
                  Fin de support principal : 1er trimestre 2017
                  Fin de support sécurité : 2er trimestre 2019
                  URL : https://typo3.org/documentation
                  Documentation : http://docs.typo3.org/typo3cms/References.html
                  Coding standard : http://docs.typo3.org/typo3cms/CodingGuidelinesReference/
                  Le périmètre d’utilisation du framework couvre les fonctions suivantes:
                       -    javascript coding
                       -    templates
                       -    formulaires
                       -    validation de formulaires
                       -    workflows / page flows
                       -    connection à la base de données
                       -    typoscripts
                       -    test unitaire
```

Liens PDF (annotations de la page) :

- http://framework.zend.com/
- http://framework.zend.com/manual/current/en/index.html#user-guide
- https://github.com/zendframework/zf2/wiki/Coding-Standards
- https://typo3.org/documentation
- http://docs.typo3.org/typo3cms/References.html
- http://docs.typo3.org/typo3cms/CodingGuidelinesReference/

## Page 34 / 34

Le framework doit être utilisé conformément aux bonnes pratiques du framework et les règles
de codage du framework doivent être appliquées.

##### 4.3.10 Librairies

Les librairies suivantes sont à utiliser de préférence à toute autre, notamment hors utilisation d’un framework
Symfony ou Zend.

```text
  TWIG              gestionnaire de template
                    http://twig.sensiolabs.org/
  MUSTARD           gestionnaire de template
                    http://mustache.github.io/
```

##### 4.3.11 Outils

Les outils suivants sont à utiliser de préférence à tout autre.

```text
  PHP_CodeSniffer          validation de convention de codage
                           https://github.com/squizlabs/PHP_CodeSniffer
  PHP Coding               outils de validation de conformité au standard PSR 2
  Standards Fixer          http://cs.sensiolabs.org/
  phpDocumentor            générateur de documentation
                           http://www.phpdoc.org
  Composer                 gestion de dépendances
                           https://getcomposer.org/
  phpUnit                  gestion des tests unitaires
                           https://phpunit.de/
  phpDepend                gestion des dépendances
                           http://pdepend.org/
  Phing                    outil de build
                           https://www.phing.info/
```

Liens PDF (annotations de la page) :

- http://twig.sensiolabs.org/
- http://mustache.github.io/
- https://github.com/squizlabs/PHP_CodeSniffer
- http://cs.sensiolabs.org/
- http://www.phpdoc.org/
- https://getcomposer.org/
- https://phpunit.de/
- http://pdepend.org/
- https://www.phing.info/
