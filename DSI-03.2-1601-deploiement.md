# Standard de déploiement

**Identifiant :** DSI-03.2-1601  
**Version :** 3.0.1  
**Date :** 30.11.2022  
**Classification :** Public  
**Statut :** Validé  
**Pages :** 21  
**PDF source :** `03.2 Directive Standard de deploiement(2).pdf`  
**SHA-256 :** `f87fc0c1923f080648ac6731e70a4c5adcd169b48478a3f6367001f7453646df`

Note de conversion (hors texte officiel) : transcription automatique, sans synthèse ni actualisation. Les blocs à colonnes conservent la disposition du PDF ; les sauts de ligne et césures peuvent subsister. Les images de référence ne sont pas des transcriptions textuelles. Le PDF officiel prévaut.

## Page 1 / 21

```text
Direction générale du numérique et des systèmes d’information
Avenue de Longemalle 1, CH-1020 Renens
www.vd.ch – T +41 21 316 26 00




                                                                                         DIRECTIVE



                                  STANDARD DE DEPLOIEMENT




               Classification :   Public
               Public cible :     Architectes, Intégrateurs, Exploitants, Fournisseurs

               Propriétaire :     Responsable de l’entité Intégration (ACT-INT)
               Identifiant :      DSI-03.2-1601
               Statut :           Validé
               Version & Date : 3.0.1 du 30.11.2022
               Révision :         Annuelle
               Emplacement :      Référentiel documentaire DGNSI
               Fichier :          03.2 directive standard de deploiement.docx
```

## Page 2 / 21

```text
                                                                                             HISTORIQUE
REVISION                      Version Date               Auteur                Description
                              1.0         12.12.2007 S. Sar                    Correction selon remarques de Bedag
                                                                               et ATI.
                                                                               Standard validé (par ATI et Bedag).
                              1.1-        16.06.2008 S. Sar                    Nouveau chap 5.3 concernant la
                              RC1                                              structure (URLs publiées) d’une
                                                                               application web.
                              1.1-        17.06.2008 S. Sar                    Adaptations 5.1 selon feedback Bedag
                              RC2                                              (Tien)
                              1.2-        05.07.2010 C. Couchoud               Ajouts pour les déploiements PHP
                              RC1
                              1.2-        03.08.2010 J. Maulaz                 Adaptation description du livrable PHP
                              RC3
                              1.3.1       28.09.2010 J. Romero                 Consolidation avec le document CEI
                                                                               «Projet d’exploitation - Standard des
                                                                               Livrables JEE»
                              1.3.2       15.10.2010 J. Romero                 Version révisée par S. Sar
                              1.3.3       03.11.2010 J. Romero                 Vérification et validation préliminaire de
                                                                               la section PHP avec Mr Maulaz. Accord
                                                                               de principe sur le document de Mr
                                                                               Maulaz, Lacour, Soden
                              1.4         22.11.2010 S. Sar                    Adaptations mineures et validation.
                              2.0         13.06.2012 --                        Adaptation pour les livrables SQL:
                                                                               SEPARATION entre le zip contenant
                                                                               l’application et le zip contenant les
                                                                               scripts SQL, selon séances avec CEI
                                                                               (Cf Standard base de données)
                              2.1         19.09.2012 --                        Nom du livrable harmonisé avec MEGA
                                                                               + CMDB
                              2.1.1       12.11.2012 DPT                       Application de la nouvelle forme des
                                                                               directives DSI.
                              2.1.2       16.07.2012 WRT                       Ajout référence au document 03.3
                                                                               Procédure Utilisation et configuration
                                                                               des batchs via BATCHCONFIG.pdf
                              3.0.0       23.02.2020 B. Duhr                   Nettoyage et ajouts multiples pour
                                                                               couvrir les procédures actuelles
                                                                               (containers embedded, batch, DevEx,
                                                                               repository de configuration, logging,
                                                                               PHP, etc).
                              3.0.1       30.11.2022 B. Duhr                   Ajout d’une section concernant la
                                                     Mehdi Bennani             hiérarchie des environnements.
                                                     Alban Baftiu              Indications sur la disponibilité
                                                                               d’Openshift.
```

## Page 3 / 21

```text
                                                          TABLE DES MATIERES
                   1      INTRODUCTION                                                          4
                   2      EXIGENCES                                                             6
                          2.1   Openshift                                                       6
                          2.2   DevEx                                                           6
                          2.3   Hiérarchie des environnements de déploiement                    6
                          2.4   Versioning - Gestion du numéro de version                       6
                          2.5   Structure d’un livrable de déploiement                          8
                                2.5.1 Nom et format du livrable                                 8
                                2.5.2 Modèle pour une application JEE                           9
                                2.5.3 Modèle pour une application standalone, dite
                                        ‘embedded’                                             12
                                2.5.4 Modèle pour une application de type BATCH                13
                                2.5.5 Modèle pour une application PHP                          14
                          2.6   Recommandations générales                                      17
                                2.6.1 Unicité du livrable de déploiement                       17
                                2.6.2 Portabilité                                              17
                                2.6.3 Configuration                                            17
                                2.6.4 Scripts SQL                                              18
                                2.6.5 Sécurité                                                 19
                          2.7   Recommandations spécifiques aux applications
                                JEE/Embedded                                                   21
                                2.7.1 Déploiement                                              21
                                2.7.2 Configuration                                            21
                                2.7.3 URL / URI du contexte racine de l’application            21
```

## Page 4 / 21

### 1 INTRODUCTION

```text
OBJECTIF                           Ce document décrit le standard pour le déploiement des applications devant
                                   être hébergées par la DGNSI et déployées par DevEx ou sur la plateforme
                                   Openshift, en particulier :
                                             •   les applications JEE (qui nécessitent un serveur d’applications)
                                             •   les applications Java embedded (qui ne nécessitent pas de serveur
                                                 d’applications).
                                             •   Les batches
                                           • les applications PHP
                                   La structure du livrable de déploiement et les recommandations énoncées ci-
                                   après sont à respecter dans chaque projet déployé via DevEx.
                                   Ce document s’adresse :
                                             •   aux équipes de projet / réalisation (« Build »)
                                             •   ainsi qu’aux équipes d’exploitation, en charge du déploiement des
                                                 applications (« Run »).
```

```text
DOMAINE D’APPLICATION              Système d’information de l’AdmCV
```

```text
REFERENCES                         DSI-01.2-      Directive de gestion des documents de référence
                                   1355
                                   DSI-01.3-      Procédure Maîtriser les documents de référence
                                   1356
                                                  Règlement relatif à l’informatique cantonale (RIC)
                                   172.62.1
```

```text
                                   DSI-02.1-      02.1 Politique pour une architecture d’entreprise
                                   1329
                                   DSI-03.2-      03.2 Directive Standard d'interface utilisateur
                                   1613
                                   DSI-03.2-      03.2 Directive Standards technologiques
                                   1608
                                   DSI-03.2-      03.2 Directive Elaborer et maintenir les solutions
                                   1804
                                   DSI-05.2-      05.2 Gestion surveillance et journalisation
                                   SX3027
                                                  https://www.owasp.org
                                   DSI-05.2-      Sécurité dans les développements et acquisitions
                                   SX3028
```

#### 02.3 procédure traiter les demandes d exception aux standards et

```text
                                   DSI-02.3-      à la sécurité
                                   1931
```

DEFINITIONS

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/7471767c-6949-4e91-8fa9-c58a731bf5fd/01.2+Directive+de+gestion+des+documents+de+r%c3%a9f%c3%a9rence.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/8806d80d-3ebc-4d21-a09d-6c8ff1bf19af/01.3+Proc%c3%a9dure+Ma%c3%aetriser+les+documents+de+r%c3%a9f%c3%a9rence.pdf
- https://prestations.vd.ch/pub/blv-publication/actes/consolide/172.62.1?key=1666686306405&id=ae59adff-f4e5-4e55-8f9f-4251a850adbd
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/cf9279de-24bd-4017-8fb2-d8a62e190fa9/02.1+Politique+pour+une+architecture+d%27entreprise.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/a1dc9296-04e7-491c-8dd1-7d608540ffea/03.2+Directive+Standard+d'interface+utilisateur.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/5a42767f-baeb-496c-9fec-9ff2506e063a/03.2+Directive+Standards+technologiques.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/bf10f1ac-ee43-406d-8c7e-45c18c96c070/03.2+Directive+Elaborer+et+maintenir+les+solutions.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/c30713f8-3ab1-488c-aae3-68276c595672/05.2+Directive+Gestion+surveillance+et+journalisation_SX3027.pdf
- https://www.owasp.org/
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/3c0c6ff3-f8f3-4e9f-9372-5bbd7a035ac7/05.2+Directive+S%c3%a9curit%c3%a9+dans+les+d%c3%a9veloppements+et+acquisitions_SX3028.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/78487380-175b-40d3-adfa-a9cf8b959e89/02.3+Proc%c3%a9dure+Traiter+les+demandes+d+exception+aux+standards+et+%c3%a0+la+s%c3%a9curit%c3%a9.pdf

## Page 5 / 21

```text
     Politique       Documents de niveau stratégique qui fixent les objectifs, les principes et
                     l’organisation.
     Directive       Documents de niveau stratégique qui déclinent les politiques pour un domaine
                     spécifique, afin de définir les exigences (comment général) organisationnelles
                     ou techniques à respecter.
    Procédure        Documents de niveau opérationnel qui décrivent les activités à réaliser (par qui,
                     comment et avec quoi) dans le respect des politiques et des directives.
    Référence        Documents de niveau opérationnel qui correspondent au "avec quoi" réaliser les
      interne        activités opérationnelles définies dans les procédures. Ces documents sont la
                     source des enregistrements.
  Deploy Unit        Une Deploy Unit correspond à un élément à déployer (DevEx). Son nom est
                     unique à la DGNSI et utilisé transversalement pour toutes les opérations
                     d'exploitation : nommage des containers, alias DNS, contextes de déploiement,
                     users technique (Mizo), etc.
      Livrable       Artefact final, au format compressé, à destination du container cible.
       Release       Dans DevEx, une release est le couple d’un livrable versionné et d’un tag de
                     repository de configuration.
  Application        Une application est la super-catégorie englobant 1 à n Deploy Units. Son Nom
                     Technique est unique à la DGNSI et utilisé transversalement pour certaines
                     opérations d'exploitation nécessitant de lier une application à un élément
                     d'infrastructure : Nommage de la Deploy Unit, nommage des Pluggable DataBase
                     Oracle, etc...
```

## Page 6 / 21

### 2 EXIGENCES

#### 2.1 Openshift

Bien que ce document précise les grandes lignes de composition des livrables tels qu’attendus par DevEx,
une bonne partie des autres principes évoqués reste valable quel que soit le mode d’hébergement choisi.
La DGNSI possède une infrastructure Openshift afin d’héberger les applications métier. Les conditions
d’utilisation, les prérequis et la documentation sont accessibles :
- Pour le public ayant accès au référentiel documentaire interne, sur le wiki DGNSI à cette
adresse :https://dgnsiwiki.etat-de-
vaud.ch/outils/dgnsiwiki/pages/viewpage.action?pageId=1117552818
- Pour le public n’ayant pas accès au référentiel documentaire ACV, sur demande après signature des
accords de confidentialité et juste motif, auprès de votre point de contact DGNSI

#### 2.2 DevEx

DevEx est l’outil de déploiement de la DGNSI à destination des VM. Son utilisation est non-dérogeable, sauf
contrainte exceptionnelle motivée pour ce type d’hébergement. Des outils (devex-maven-plugin, devex-cli)
sont à disposition pour faciliter les déploiements. De la documentation est disponible sur demande.
Son utilisation s’inscrit dans une démarche d’intégration continue qu’il faut privilégier au maximum, via les
outils mis à disposition (Jenkins, Sonar, Bitbucket, etc).

#### 2.3 Hiérarchie des environnements de déploiement

Quel que soit le mode de déploiement, une application ne peut pas aller en production (ou qualification)
immédiatement. Les environnements sont séparés en 3 catégories distinctes, hiérarchisées.
1. Conception (ex: intégration, développement, …)
2. Qualification (ex: validation, pré-production, …)
3. Production
Ainsi, une application qui doit être déployée en production, doit déjà avoir été déployée dans un environnement
de conception, ensuite dans un environnement de qualification.

#### 2.4 Versioning - Gestion du numéro de version

Cette section définit la gestion des numéros de version des livrables de déploiement.

- Utiliser la notation x.y.z de la section Release Types de [VERSION]:
o   x étant la majeur release

o   y étant la minor release

o   z étant la micro release

- Incrémenter x , pour les upgrades majeurs du produit, pour les adaptations majeures, pour toutes
évolutions non compatible avec les versions précédentes

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/pages/viewpage.action?pageId=1117552818

## Page 7 / 21

- Incrémenter y , pour les upgrades mineurs du produit, pour les adaptations mineures. La
compatibilité ascendante doit être respectée

- Incrémenter z, pour les corrections de bugs ou adaptations qui sont totalement compatibles avec la
version mineure précédente.
Exemple d'utilisation
1. Version courante en production de la solution IAM: 1.3.0

2. Un nouveau besoin arrive pour un projet P. Ce besoin ne remet pas en question l'existant de IAM.
La nouvelle version attendue de IAM est 1.4.0

3. Un bug est découvert dans la version courante 1.3.0 actuellement en production.
La correction est effectuée sur cette version et porte alors le numéro: 1.3.1
Si d'autres bugs sont découverts dans cette version, incrémenter la point release: 1.3.2, 1.3.3, etc.

4. Ces corrections sont répercutées sur les développements pour le projet P.
Lorsque les développements pour le projet P sont achevés, validés et acceptés (e.g. version IAM 1.4.0-
SNAPSHOT), cette dernière version est passée en production avec le numéro 1.4.0.

A noter qu’un livrable portant un même numéro de version stable ne peut pas être relivré pour une même Deploy
Unit. On peut en revanche produire et livrer autant de fois que nécessaire une livrable ‘SNAPSHOT’.

## Page 8 / 21

#### 2.5 Structure d’un livrable de déploiement

##### 2.5.1 Nom et format du livrable

Le fichier de livraison est au format :
- TAR/GZIP (pour un environnement cible Unix), l’extension du livrable est .tar.gz

- ZIP (pour un environnement cible Windows ou Linux), l’extension du livrable est .zip
Le nom du livrable est constitué du nom technique de la Deploy Unit et du numéro de version qui doit respecter
les règles énoncées dans le chapitre précédent. Le nom technique de la Deploy Unit doit être unique au sein de
l'ACV pour éviter les collisions dans les outils de gestion, de déploiement, la CMDB... Le livrable contient un
répertoire racine reproduisant le nom du livrable sans l'extension. Exemple : Un fichier compressé abcde-
1.2.3.tar.gz (ou abcde-1.2.3.zip) contenant un répertoire abcde-1.2.3, puis les sous-répertoires spécifiques au
type de livrable.

Visuel de référence (page originale 8, y compris les couleurs et figures) :

![Page 8 — DSI-03.2-1601](assets/DSI-03.2-1601/page-008.png)

## Page 9 / 21

##### 2.5.2 Modèle pour une application JEE

Un livrable JEE contient des packages sous forme de fichiers au format WAR destinés à être exécutés dans un
conteneur JEE Tomcat.

```text
Le fichier de livraison respecte la convention donnée dans le chapitre précédent :
             •     son nom doit respecter la convention <Deploy Unit>-<numéro-de-version>.tar.gz ou (.zip)
             •     son contenu doit respecter la structure générale suivante
```

Figure 1: structure d'un livrable JEE

Le répertoire racine du livrable type est constitué des sous-répertoires suivants (certains de ces répertoires sont
facultatifs) :

```text
    Elément              Statut                     Type             Description
    config               Obligatoire                Répertoire       Contient les fichiers de configuration de
                                                                     l’application. Peut être vide si tous les fichiers de
                                                                     configuration sont générés par DevEx via le
                                                                     repository de configuration (à préférer).
    deployment           Obligatoire (pour les      Répertoire       Le(s) fichier(s) binaire(s) représentant l’application
                         containers       dits                       (WAR)
                         Tomcat)
    data                 Facultatif                 Répertoire       Contient les fichiers/répertoires qui ne rentrent
                                                                     pas dans le cadre des fichiers de configuration.
                                                                     Exemple : fichier XSD, fichier XML ou CSV, …
    static               Facultatif                 Répertoire       Contient les fichiers ‘statiques’
```

Attention : le répertoire de stockage des « logs » ne doit pas faire partie du livrable. Il est géré par les équipes
en charge de l’exploitation (via la configuration adéquate du fichier de configuration des logs).

###### 2.5.2.1 Le répertoire ‘config’

Visuel de référence (page originale 9, y compris les couleurs et figures) :

![Page 9 — DSI-03.2-1601](assets/DSI-03.2-1601/page-009.png)

## Page 10 / 21

Ce répertoire contient la liste des fichiers de configuration applicative communs à tous les environnements cibles
ou peut-être vide. Dans tous les cas il est obligatoire et doit être constitutif du livrable final.
Le détail des règles portant sur les fichiers de configuration est défini dans le chapitre «Fichiers de configuration
». Même si de la configuration peut-être embarquée dans ce répertoire, il est préférable pour des raisons de
suivi et de maintenabilité d’exposer ces propriétés dans le repository de configuration.

###### 2.5.2.2 Le répertoire ‘static’

```text
                                               Figure 2 : structure du répertoire 'static'
Le répertoire ‘static’ contient tous les fichiers ne nécessitant pas d’être déployés au sein même du serveur
d’application ET qui ne nécessitent pas d’authentification. Cette approche est conseillée pour les applications
qui contiennent beaucoup d’assets mais n’est pas obligatoire.
Généralement ce répertoire contient :
          •       Les fichiers CSS dans le répertoire css (CSS pour Cascading Style Sheet)
          •       Les images dans le répertoire img
          •       Les fichiers JavaScript dans le répertoire js
          •       Tout autre type de média ne nécessitant pas d’authentification IAM pour leur consultation
                  (éventuellement dans des sous-répertoires spécifiques)
```

###### 2.5.2.3 Le répertoire ‘deployment’

```text
                                          Figure 3 : structure du répertoire ‘deployment’
Le répertoire ‘deployment’ contient les fichiers de code exécutable de l’application pour les containers dits
Tomcat.
Dans ce répertoire, il ne peut y avoir qu’un seul type de fichier :
              •     Les fichiers WAR (avec extension ‘.war’): Archive contenant une Web application. La
                    convention de nommage à respecter est <Deploy Unit>.war
```

Visuel de référence (page originale 10, y compris les couleurs et figures) :

![Page 10 — DSI-03.2-1601](assets/DSI-03.2-1601/page-010.png)

## Page 11 / 21

Remarque :
Le nom du fichier WAR ne donne pas d’indication sur sa version, on conseille fortement d’ajouter dans le
manifeste (fichier MANIFEST.MF contenu dans META-INF) du WAR une entrée
Application-Version : 1.0.0
qui contient le numéro de version de l’application. Ce numéro doit respecter les conventions décrites au chapitre
2.
Les fichiers WAR doivent respecter les contraintes suivantes :
- Ne pas contenir de fichier de configuration dépendants de l’environnement
Toute configuration doit être externalisée dans un ou plusieurs fichiers de propriétés se trouvant
dans le répertoire « config », mais il faut privilégier le repository de configuration pour les raisons
énoncées plus haut.
- Les ressources Web compilable (JSP, JSF) sont déjà compilées
Toute page web compilable doit être préalablement précompilée. L’exploitant ne prend pas en
charge la compilation des éléments applicatifs lors du déploiement.

###### 2.5.2.4 Le répertoire ‘data’

Ce répertoire contient une liste de sous répertoires et de fichiers de données (hors donnée de configuration)
nécessaires au démarrage de l’application. Attention, ce répertoire ne devra pas contenir de données qui doivent
être persistées entre chaque déploiement. Pour cela, préférer l’utilisation de $DATA_DIR/${ch.vd.dataDir}.

Pour les données SQL, veuillez vous rapporter au standard base de données.

## Page 12 / 21

##### 2.5.3 Modèle pour une application standalone, dite ‘embedded’

```text
Un livrable d’application ‘embedded’ doit être auto-suffisant, il n’est pas destiné à être exécuté dans un
conteneur JEE. Ce type de packaging est fortement encouragé, en particulier pour les applications Spring-Boot.
Le format .jar (fat jar) ou .war est accepté. Dans ce cas, il faut le rendre auto-éxecutable via spring-boot-
maven plugin.
Le livrable contient un seul répertoire racine qui respecte la convention :
                <Deploy Unit>-<numéro-de-version>
Le fichier de livraison <Deploy Unit>-<numéro-de-version>.tar.gz (ou .zip) doit respecter la structure générale
suivante :
```

Il est aussi possible d’embarquer d’autres dossiers pour organiser la structure finale selon les besoins :

Figure 4 : structure d'un livrable embedded
Sous cette racine, le livrable type est constitué des répertoires et fichiers suivants (certains sont facultatifs) :

```text
    Elément                   Statut                       Type            Description
    bin                       Facultatif                   Répertoire      Peut contenir les scripts de lancement et
                                                                           d’arrêt de l’application en BASH
    config                    Obligatoire                  Répertoire      Contient les fichiers de configuration de
                                                                           l’application (préférer le repository de
                                                                           configuration pour stocker la
                                                                           configuration)
```

Visuel de référence (page originale 12, y compris les couleurs et figures) :

![Page 12 — DSI-03.2-1601](assets/DSI-03.2-1601/page-012.png)

## Page 13 / 21

```text
    data                         Facultatif                   Répertoire      Contient les données qui peuvent être
                                                                              nécessaires pour l’application (hors
                                                                              configuration) et éventuellement les
                                                                              scripts d’exécution associés à ces données.
                                                                              Exemple : fichier de création de structure
                                                                              de tables (DDL), XSD, fichier XML ou CSV,
                                                                              …
    static                       Facultatif                   Répertoire      Contient les fichiers ‘statiques’
```

```text
    embeddedactions.sh           obligatoire                  Fichier         Script bash traduisant les actions start,
                                                                              stop, check
```

Attention : le répertoire de stockage des « logs » ne doit pas faire partie du livrable. Il est géré par les équipes
en charge de l’exploitation (via la configuration adéquate du fichier de configuration des logs).

Le fichier ‘embeddedactions.sh’ doit faire partie du livrable. Sa fonction est de traduire les actions de
maintenance appelées par les scripts de gestion du container (Par exemple ./tomcatctl.sh stop) en
implémentation propre au contenu du livrable.

- Il doit implémenter au minimum embeddedstart(), embeddedstop(), embeddedcheck().
embeddedstop et embeddedcheck doivent toujours renvoyer un code de retour 0.

- Il ne doit pas comporter d'opération d'installation ou de maintenance. Les commandes
d'administration comme chown, cp, mv, mkdir, etc sont impérativement à proscrire car
échoueront du fait de la séparation des droits des comptes techniques de own/run webdep/webop.

- Si des opérations d'installation supplémentaires doivent être effectuées, il faut passer par des
étapes pre_et post_.

- Il ne doit pas positionner de variables BASH ou JAVA.

- Si des variables supplémentaires autres que celles fournies par défaut par le container sont
nécessaires, elles doivent être déclarées dans le fichier de configuration supplémentaire du
container conf/application.properties.

Pour les répertoires data et static, les mêmes contraintes et remarques que pour les containers J2EE énoncées
ci-dessus s’appliquent.

##### 2.5.4 Modèle pour une application de type BATCH

Un livrable d’application ‘BATCH’ n’est pas destiné à être exécuté dans un conteneur JEE. A part l'utilisation
d'une JVM préinstallée en prérequis sur le host, le produit est auto-suffisant et peut être lancé avec la commande
"java -jar". Le contenu dépend de la nature du bundle applicatif, mais un fichier nommé batchactions.sh doit
être présent.

```text
Le fichier de livraison <Deploy Unit>-<numéro-de-version>. tar.gz (ou .zip) doit respecter la structure générale
suivante :
```

## Page 14 / 21

```text
    Elément             Statut                         Type            Description
    config              Obligatoire                    Répertoire      Contient les fichiers de configuration de
                                                                       l’application (préférer le repository de
                                                                       configuration pour stocker la configuration)
    deployment          Obligatoire                    Répertoire      Contient le ou les .jar exécutable(s) à lancer
```

```text
    batchactions.sh     Obligatoire                    Fichier         Script bash traduisant les actions start, stop,
                                                                       check
```

Le fichier « batchactions.sh » effectue la traduction des actions batchstart, batchstop et batchcheck qui seront
appelées par le script batchctl.sh situé à la racine du container de type batch.
Les paramètres influençant le déroulement du batch et susceptibles d'être modifiés à chaque lancement
(libellés, versions de données, dates) ne doivent pas se trouver dans le livrable mais communiqués au groupe
UNIX-Scheduling afin qu'ils soient gérés préalablement à chaque lancement.

##### 2.5.5 Modèle pour une application PHP

```text
La structure du livrable sera similaire à celle utilisée pour les livrables JEE.
Le livrable est un fichier compressé (en tar.gz ou zip) respectant le nommage :
<Deploy Unit>-<numéro-de-version>.tar.gz ou (.zip)
```

L’exemple ci-dessous n’est qu’une proposition parmi d’autres, l’essentiel étant la présence du répertoire htdocs.

## Page 15 / 21

[Note de conversion : transcription manuelle de l’arborescence illustrée ; les dossiers repliés ne sont pas développés dans le PDF.]

```text
config/
  .gitkeep
htdocs/
  ajax/
  css/
  img/
  include/
  js/
  Page/
  AnalyseActivite.php
  Deconnexion.php
  GestionAlarmes.php
  GestionMaintenances.php
  GestionPointsOuverts.php
  GestionTableauDeBord.php
  GestionTachesRecurrentes.php
  GestionTachesTerminees.php
  index.php
  pageErreur.php
  testIAM.php
```

Visuel de référence (page originale 15, y compris les couleurs et figures) :

![Page 15 — DSI-03.2-1601](assets/DSI-03.2-1601/page-015.png)

## Page 16 / 21

```text
Elément              Statut             Type              Description
config               Obligatoire        Répertoire        Contient les fichiers de configuration de l’application
```

```text
htdocs               Obligatoire        Répertoire        Contient le fichier index.php qui sert de point d’entrée
                                                          unique sur le code PHP, ainsi que des sous répertoires
                                                          pour les possibles assets (css, js, etc)
static               Facultatif         Répertoire        Contient les fichiers purement ‘statiques’ qui ne
                                                          nécessitent pas d’authentification (IAM): fichiers
                                                          javascript, images, css. Ce répertoire ne doit pas
                                                          contenir de code PHP.
data                 Facultatif         Répertoire        Contient les données qui peuvent être nécessaire pour
                                                          l’application (hors configuration).
                                                          Exemple : fichier XSD, fichier XML ou CSV, …
```

## Page 17 / 21

#### 2.6 Recommandations générales

##### 2.6.1 Unicité du livrable de déploiement

Le livrable de déploiement (en particulier les fichiers WAR/JAR contenus dans le livrable) est le même sur tous
les environnements qu’il s’agisse d’une livraison en production, pré-production, validation, formation ou
intégration.

##### 2.6.2 Portabilité

La livraison doit être indépendante de l’environnement, en particulier de l’OS (operating system), serveur web,
serveur d’applications et serveur de base de données.
Tout chemin d’accès utilisé dans une application JEE, PHP ou embedded doit être relatif.
Pour une application JEE, le répertoire racine est le répertoire du domaine du serveur d’applications. Les
variables d’environnement fournies pour référencer les divers chemins (LOG_DIR, CONF_DIR, etc.) et leurs
équivalents java (ch.vd.logDir, ch.vd.configDir, etc.) doivent être utilisés dès que nécessaire.
Pour une application embedded, le répertoire racine est la position de l’exécutable.
Pour une application PHP, le répertoire racine est le répertoire ‘htdocs/‘
Dans le cas d’applications Web :
- Toute URL intra-application (pour JAVA ou PHP) doit être relative. La réécriture d’URL n’est pas
autorisée.
- L’accès à l’application ne doit jamais se faire via le nom physique du serveur ou son adresse IP
mais uniquement via le proxy IAM (qui une fois l’authentification faite redirigera la requête sur
le serveur physique adéquate).

##### 2.6.3 Configuration

###### 2.6.3.1 Logs applicatifs

Les logs applicatifs ne doivent pas être mis dans le même fichier que le log système du serveur d’applications.
Chaque site/application doit avoir son propre répertoire pour les logs.
L’exploitant se réserve le droit de modifier le niveau de verbosité des logs applicatifs afin d’éviter de remplir «
inutilement » l’espace disque alloué à l’application ainsi que le répertoire de stockage des logs.

###### 2.6.3.2 Fichiers de configuration

Les fichiers de configuration de l’application sont générés par DevEx au moment du déploiement dans le
répertoire ‘config’ du container. DevEx créé alors 2 fichiers : environment.properties et credentials.properties.
credentials.properties contiendra les mots-de-passe déchiffrés une fois le déploiement effectué.
Les fichiers à configurer en fonction de l’environnement doivent être placés dans un repository GIT dédié ou
partagé avec d’autres Deploy Units de la même application.

## Page 18 / 21

Les fichiers dans le repository de configuration doivent être nommés en suivant la nomenclature suivante :
deployunit-ENV.properties. Exemple de nommage pour la configuration de l’environnement d’intégration de la
Deploy Unit chronodb : chronodb-IN.properties.
Les propriétés communes à tous les environnements peuvent être déposées dans un fichier application.properties
à la racine du repository.
Les mots de passe ne doivent pas être présents en clair dans ces fichiers de configuration. L’intégrateur de la
solution devra les chiffrer via DevEx avant de les persister. C’est DevEx qui les déchiffrera au moment du
déploiement. La clé de chiffrement est unique pour une Deploy Unit et un environnement donné pour des raisons
de sécurité.
De la documentation supplémentaire sur le repository de configuration est accessible:
- Pour le public ayant accès au référentiel documentaire ACV : https://portail.etat-de-
vaud.ch/outils/dsiwiki/display/OTIA/Repository+GIT+de+configuration
- Pour le Public n’ayant pas accès au référentiel documentaire ACV, sont disponibles sur demande après
signature des accords de confidentialité et juste motif, auprès de votre point de contact DGNSI

###### 2.6.3.3 Contenu et encodage

L’encodage des fichiers de propriétés pour toute nouvelle application doit obligatoirement être UTF-8 (ISO-8859
était l’encodage précédemment utilisé) et respecter les conventions du système cible pour le retour chariot
(CR/LF) :
- Solaris / Linux : Unix (LF uniquement)
- Windows : Windows (CR+LF)

###### 2.6.3.4 Convention de nommage des fichiers et répertoires

Les noms de répertoires et fichiers ne doivent contenir que les caractères alphanumériques, le point (.), le
caractère underscore (_) ou le caractère moins (-).

##### 2.6.4 Scripts SQL

Dans le cas où l’application a besoin d’altérer la structure ou les données d’une base de données, elle peut
utiliser un outil de migration. Seule la librarie liquibase est autorisée à cet effet (voir la directive sur les
standards de développement spécifique).
A noter qu’un tel outil ne propose pas de backup, de point de restauration, etc. Dans le cas où l’utilisation de
liquibase est n’est pas possible, les scripts SQL peuvent être livrés dans une archive séparée de celle contenant
l’application (WAR, JAR, ou assembly). Ils seront exécutés via la plateforme ChronoDB qui propose ce type de
sécurité supplémentaire.

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/outils/dsiwiki/display/OTIA/Repository+GIT+de+configuration

## Page 19 / 21

##### 2.6.5 Sécurité

###### 2.6.5.1 Gestion des utilisateurs et mots de passe

Les utilisateurs et mots de passe en clair, nécessaires pour l’accès à des infrastructures tierces ne doivent pas
figurer dans les fichiers de configuration du repository de configuration ou du livrable. Ils doivent l’être sous
forme chiffrée, et déchiffrable par DevEx.
Le couple (utilisateur et son mot de passe) ne doit figurer ni dans un fichier de log, ni dans une console
d’administration ou tout autre composant permettant une réutilisation de ces données en dehors de
l’application.

###### 2.6.5.2 Accès au file system

```text
L’application ne doit accéder en écriture qu’aux seuls répertoires du système de fichiers (file system) par les
variables suivantes :
          •        Données :
              o     ${ch.vd.dataDir} / $DATA_DIR
          •        Fichiers temporaires pour containers Tomcat :
              o     ${catalina.base}/webapps
              o     ${catalina.base}/work
              o     ${java.io.tmpdir}=${catalina.base}/temp
              o     ${ch.vd.tmpDir}=${ch.vd.dataDir}/tmp
          •       Fichiers temporaires pour containers Embedded :
              o     ${ch.vd.tmpDir} / ${java.io.tmpdir} / ${ch.vd.dataDir}/tmp / ${DATA_DIR}/tmp
          •       Logs applicatifs :
              o     ${ch.vd.logDir} / $LOG_DIR
          •       Logs d'accès et GC :
              o     ${ch.vd.domainLogDir}
```

```text
Toute tentative d'écriture en dehors de ces chemins d'accès échouera.
En cas de besoin, le paramètre umask (sous unix) doit être externalisé (par défaut, les fichiers créés ont le
masque 644 sous unix)
Sur les serveurs PHP, le répertoire htdocs est accessible en Read-Only, sauf le sous-répertoire temp/work utilisé
pour la génération dynamique de pages.
Afin de limiter l’usage de l’espace disque sur le « système de fichier » octroyé à l’application ainsi que l’accès
aux données, il est recommandé :
          •       de classer les fichiers par date de création de la façon suivante <ANNEE>/<MOIS>/<JOUR> cela
                  permettra à un accès plus simple aux données.
          •       compresser les fichiers d’archivage au format zip/gzip afin de gagner de l’espace sur le disque.
```

###### 2.6.5.3 IAM et Sécurité applicative

## Page 20 / 21

Respecter les exigences du document de sécurité applicative [IAM-Spring Security], en particulier le filtre
d’adresse IP.

## Page 21 / 21

#### 2.7 Recommandations spécifiques aux applications

JEE/Embedded

##### 2.7.1 Déploiement

L'application (WAR/JAR) doit être déployable telle quelle sans devoir dézipper le WAR ou JAR, donc ne doit pas
(et ne pourra pas) écrire dans les répertoires du WAR ou JAR.
En particulier dans Tomcat, l’application doit être déployée avec le mode « unpackWar=false ».

##### 2.7.2 Configuration

###### 2.7.2.1 Propriétés système de Java

```text
L’exploitant garantit que ${ch.vd.deployDir} pointe sur le répertoire de la version déployée de l’application
<application>.
Ainsi ${ch.vd.configDir} pointe sur le répertoire config qui contient les fichiers de configuration de l’application.
L’exploitant garantit que ${ch.vd.appName} est le nom du serveur d’applications sur lequel l’application est
déployée.
```

###### 2.7.2.2 Logs applicatifs

La configuration des logs utilise le format de configuration xml de log4j ou logback.
Le fichier de configuration des logs applicatifs sera unique
Les ‘loggers’ applicatifs ne doivent pas utiliser le ‘logger’ root.
L’utilisation de l’appender MAIL est (sauf exception) interdite : il peut être la cause d’un spam involontaire sur
les infrastructures.
Le log en base de données est autorisé uniquement via l’appender ‘JDBCAppender’.

##### 2.7.3 URL / URI du contexte racine de l’application

```text
Une application doit être indépendante de son contexte racine.
Le contexte racine de l’application suit le format suivant : /<domaine_métier>/[env]-<application>/
```

Liens PDF (annotations de la page) :

