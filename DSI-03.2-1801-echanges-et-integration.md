# Standard échanges et intégration

**Identifiant :** DSI-03.2-1801  
**Version :** 1.0  
**Date :** 15.10.2024  
**Classification :** Interne DSI  
**Statut :** En rédaction (couverture) / Validé (en-tête)  
**Pages :** 18  
**PDF source :** `03.2 Directive Standard Echanges et Intégration(2).pdf`  
**SHA-256 :** `11457440ae4e79feb18c6ae2094e863472f2f9eaae6a616ba23f075ff163adad`

Note de conversion (hors texte officiel) : transcription automatique, sans synthèse ni actualisation. Les blocs à colonnes conservent la disposition du PDF ; les sauts de ligne et césures peuvent subsister. Les images de référence ne sont pas des transcriptions textuelles. Le PDF officiel prévaut.

> **Point à vérifier :** statut « En rédaction » en couverture et « Validé » dans les en-têtes. Ne pas déduire la validation à partir de cette conversion.

## Page 1 / 18

```text
Direction générale du numérique et des systèmes d’information
Avenue de Longemalle 1, CH-1020 Renens
www.vd.ch – T +41 21 316 26 00




                                                                                    DIRECTIVE



                                      STANDARD ÉCHANGES ET
                                               INTÉGRATION




               Classification :   Interne DSI
               Public cible :     ACV + Fournisseurs
               Propriétaire :     ACT-AE
               Identifiant :      DSI-03.2-1801
               Statut :           En rédaction
               Version & Date : 1.0 du 15.10.2024
               Révision :         Annuelle
               Emplacement :      Référentiel documentaire DGNSI
               Fichier :          03.2 directive standard echanges et intégration.docx
```

## Page 2 / 18

```text
                                                                                             HISTORIQUE
REVISION                      Version Date                   Auteur(s)                Description
                                                                                      (Adoption = avec référence au PV de
                                                                                      décision)
                              0.1         17.05.2024         David Pasquier           Création
                              0.2         27.05.2024         GT                       1ère version
                              0.3         31.05.2024         Didier Delacrétaz        Cas d'usage documentation
                              0.4         18.06.2024         GT                       Prêt pour relecture en interne
                              0.5         09.08.2024         Didier Delacrétaz        Relecture modifications David P. et
                                                                                      Paride Z. et adaptations retour Marc
                                                                                      B.
                              0.6         10.09.2024         Paride Zizzari
                              1.0         13.09.2024         David Pasquier           Revue du formatage et de la mise en
                                                                                      page
```

## Page 3 / 18

```text
                                                             TABLE DES MATIERES
                   STANDARD ÉCHANGES ET INTÉGRATION                                              1
                   1      INTRODUCTION                                                           4
                   1      PRINCIPES GÉNÉRAUX                                                  7
                                 Favoriser l’interopérabilité                                 7
                                 Le propriétaire des données maîtrise les échanges            8
                                 Découplage                                                   8
                                 Adéquation au niveau de qualité du SI producteur             9
                                 Résilience                                                  10
                                 Performance                                                 11
                                 Évolutivité                                                 12
                                 Documentation autoporteuse et publiée                       13
                                 Surveillance et journalisation                              13
                                 Classification des données échangées                        15
                                 Minimisation des données                                    15
                                 Conservation des données                                    16
                                 Confiance Zéro                                              16
                   2      ANNEXES                                                           17
                                Cas d'usage                                                 17
                                        Contexte                                            17
                                        Scénario                                            17
                                        Implémentation des Principes Généraux               17
```

## Page 4 / 18

### 1 INTRODUCTION

```text
OBJECTIFS                           La directive présente les lignes directrices et leurs conséquences pour le
                                    domaine des échanges de données entre les applications qu’elles soient
                                    internes ou externes au SI de l'Administration Cantonale Vaudoise (ACV) afin de
                                    :
                                         1. Proposer un set de principes et exigences clés régissant les échanges
                                            entres applications qu’elles soient internalisées ou externalisées. Ces
                                            principes servent également de référence pour fixer les exigences des
                                            projets.
                                         2. Communiquer et les exigences diffuser la vision sur les échanges de
                                            données entre applications de l'ACV.
```

```text
DOMAINE D’APPLICATION               Toutes les applications se doivent d'appliquer cette directive dès leur
                                    conception. La roadmap de notre parc applicatif existant doit prendre en
                                    compte la mise en conformité à cette directive.
                                    Les échanges de données entre composants d’une même application ainsi que
                                    les traitements en masse de données (batch et ETL) sont hors périmètre.
                                    Les échanges entre des applications hébergées dans le cloud demande une
                                    réflexion en profondeur sur tout le spectre des directives de la DGNSI. Ils sont
                                    donc hors périmètre.
```

```text
PUBLIC CIBLE                        La DGNSI et l'ensemble des parties prenantes à l'élaboration, l’exploitation et
                                    la maintenance des applications.
```

```text
VALIDITE                            La directive est valide dès sa publication.
```

```text
REFERENCES                          DSI-01.2-1355         Directive de gestion des documents de référence
                                    DSI-01.3-1356         Procédure Maîtriser les documents de référence
                                    DSI-03.2-1800         Directive standard développements spécifiques
                                    LPrD                  Loi sur la protection des données personnelles
                                    ADPI                  Autorité de protection des données et de droit à l'information
                                    eCH-0051              Norme pour l’échange de données dans le champ d’application
                                                          de la police
```

```text
DEFINITIONS
                Application         Une application est un ensemble de composants informatiques qui fournit des
                                    fonctionnalités à des utilisateurs finaux.
           API (Interface de        Une API est un ensemble défini de règles et de spécifications qu'une application
            Programmation           logicielle peut suivre pour accéder et utiliser les services ou les ressources
             d'Applications)        fournis par une autre application.
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/7471767c-6949-4e91-8fa9-c58a731bf5fd/01.2+Directive+de+gestion+des+documents+de+r%c3%a9f%c3%a9rence.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/8806d80d-3ebc-4d21-a09d-6c8ff1bf19af/01.3+Proc%c3%a9dure+Ma%c3%aetriser+les+documents+de+r%c3%a9f%c3%a9rence.pdf
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/6100cd92-577e-40cd-975e-6cd5a81336a0
- https://www.ech.ch/fr/ech/ech-0051

## Page 5 / 18

```text
                             Elle agit comme un intermédiaire permettant à différentes applications de
                             communiquer entre elles. Les APIs sont utilisées pour permettre l'intégration et
                             l'échange de données entre des systèmes disparates, facilitant ainsi le
                             développement d'applications.
              Message        Un message est le mécanisme par lequel des informations sont échangées via
                             un canal entre des serveurs, des applications…
              Échange        Interaction entre deux applications informatiques qui s'envoient et reçoivent
                             mutuellement des données.
                             Il existe deux types d'échanges :
                                  •    Échanges synchrones : Les deux applications communiquent en temps
                                       réel et attendent mutuellement la réponse de l'autre avant de
                                       poursuivre.
                                  •    Échanges asynchrones : Les deux applications communiquent de
                                       manière différée, sans attendre la réponse de l'autre avant de
                                       poursuivre.
           API Façade        Une API Façade est un type d'interface de programmation d'applications conçue
                             pour simplifier les interactions avec un ou plusieurs systèmes sous-jacents
                             complexes. Elle agit comme une vitrine (ou "façade"), offrant aux développeurs
                             un point d'accès unique et cohérent à des fonctionnalités ou des données qui
                             peuvent être réparties sur plusieurs services, APIs ou systèmes.
                             L'objectif principal est de masquer les détails d'implémentation internes en
                             fournissant une interface plus simple et plus intuitive.
            Système          Par SI (système d'information) de l'ACV (administration cantonal vaudoise), il
   d’information (SI)        faut comprendre l'ensemble des moyens (organisation, acteurs, processus,
                             procédures, données, systèmes informatiques) nécessaires à l'acquisition, au
                             traitement, à la retransmission et à la conservation des informations pour
                             assurer les missions et prestations métier de l'ACV.
           Inspection        Dans le contexte de flux réseau, analyse des flux afin de détecter un élément
                             malicieux.
        Contrat d'API        Un contrat définit la manière dont les deux parties communiquent entre elles.
                             La documentation de l'API doit contenir des informations sur la manière dont
                             les développeurs doivent structurer ces demandes et ces réponses en utilisant
                             les formats standards de la DGNSI.
     Interopérabilité        L'interopérabilité décrit la mesure dans laquelle les systèmes informatiques et
                             les applications peuvent échanger des données et les interpréter.
          Producteur         Le producteur est une application qui fournit des données (ou messages).
      Consommateur           Le consommateur est une application qui traite des données (ou messages).
Evolution horizontale        Capacité d'un système à répondre à un pic ou une baisse d'activité saisonnier en
        (scale-in/out)       augmentant ou diminuant le nombre de nœuds pour traiter l'activité.
  Evolution verticale        Capacité d'un système à répondre à un pic ou une baisse d'activité saisonnier en
    (scale-up/down)          augmentant ou diminuant les ressources des nœuds existants.
       Composant de          Un composant de découplage est un mécanisme conçu pour réduire ou éliminer
         découplage          les dépendances directes entre différents systèmes, modules ou composants
                             d'une architecture logicielle. Ce découplage permet aux composants de
                             fonctionner de manière indépendante tout en facilitant la communication et
                             l'interaction entre eux. Les composants de découplage améliorent la
                             modularité, la maintenabilité, et la flexibilité du système.
```

## Page 6 / 18

```text
            PSA       Le plan de secours applicatif (PSA) est un document qui décrit les solutions et
                      procédures de continuité (reprise, restauration, reconstruction) prévues pour
                      un système applicatif, une application ou un système d’infrastructure.
Journalisation        La journalisation consiste à capturer des logs détaillés de chaque échange de
                      données, incluant les informations sur les utilisateurs, les applications, les
                      horodatages et les types de données échangées, et à conserver ces journaux
                      pendant une période définie.
  Surveillance        La surveillance des échanges de données permet de détecter toute activité liée
                      aux échanges. L'objectif est d'identifier les comportements anormaux par
                      rapport aux modèles établis.
            ETL       Extract, Transform, Load (Extraction, Transformation, Chargement) est un
                      processus utilisé pour intégrer et traiter en masse des données provenant de
                      diverses sources dans un système cible, généralement une base de données ou
                      un entrepôt de données.
 Idempotence          Le principe d'idempotence repose sur l'idée qu'une même requête peut être
                      envoyée plusieurs fois de suite sans provoquer d'effets secondaires
                      supplémentaires. Autrement dit, une opération idempotente est une opération
                      qui, lorsqu'elle est exécutée plusieurs fois avec les mêmes paramètres, produit
                      le même résultat et n'altère pas l'état du serveur de manière cumulative.
```

## Page 7 / 18

### 1 PRINCIPES GÉNÉRAUX

L’ensemble des principes ci-dessous s’appliquent aux échanges de données entre applications.

```text
      Favoriser l’interopérabilité
 FAVORISER                          L'interopérabilité entre différentes applications se fait au travers de
 L'INTEROPÉRABILITÉ                 l'utilisation d'APIs.
```

```text
            Raisonnement            (a) Les APIs offrent un moyen standardisé d'accéder aux fonctionnalités et aux
                                    données des applications, facilitant ainsi le développement, la maintenance
                                    et l'évolutivité des systèmes informatiques.
                                    (b) Les contrats d’API définissent les règles, les spécifications et les attentes
                                    en matière d'échange de données, de fonctionnalité et de communication.
                                    (c) L’API façade permet de créer une couche d'abstraction qui découple les
                                    systèmes, facilitant ainsi la gestion et l'évolution des applications de manière
                                    plus indépendante et flexible.
```

```text
          Conséquences et          •    (a) S’appuyer sur les normes nationales si existantes (exemple eCH)
                exigences          •    (a) Se baser sur les standards en vigueur – internes ou externes - qui
                                        définissent notamment les formats pivot des données échangées ainsi que
                                        les protocoles de communication (exigences non-fonctionnelles : ENF-CPT-
                                        13, ENF-CPT-16). Dans le cas, ou un format pivot n’est pas défini, le métier,
                                        avec le concours de la DGNSI, s’accorde pour en définir un.
                                   •    (b) Effectuer un suivi des versions et des tests à chaque évolution pour
                                        garantir la qualité attendue.
                                   •    (b) Mettre en œuvre des mécanismes d'authentification afin de garantir que
                                        la donnée est accessible uniquement par les personnes ou systèmes
                                        autorisés.
                                   •    (b) Un échange doit être idempotent.
                                   •    (c) L'utilisation d'une API façade est exigée dans les cas où il est nécessaire
                                        de simplifier l'intégration, gérer les changements, assurer la sécurité,
                                        optimiser les performances, ou améliorer la résilience des échanges de
                                        données entre deux applications.
                                   •    L'architecte a la charge de trouver l'équilibre entre les différents principes
                                        et besoins. Il engage l'ensemble des parties prenantes et escalade dans les
                                        comités d'architecture adéquats si nécessaire.
```

```text
       Quelques exemples           •    L'utilisation des formats XML et JSON ainsi que les protocoles de
                                        communication REST et JMS.
                                   •    L'API façade d'Exchange permet de masquer la complexité technique des
                                        échanges de données entre les applications métiers et le service de
                                        messagerie.
```

## Page 8 / 18

```text
    Le propriétaire des données maîtrise les échanges
LE PROPRIÉTAIRE DES               Le propriétaire des données connaît le contenu des échanges et gère les
DONNÉES MAÎTRISE LES              autorisations d'utilisation.
ÉCHANGES
```

```text
          Raisonnement            Le propriétaire des données, est sensibilisé aux exigences légales relatives. Il
                                  doit donc s'assurer de la conformité de l'utilisation de ses données et donc de
                                  leurs échanges.
```

```text
        Conséquences et                •   Il s'assure que le traitement des données est conforme aux lois et
              exigences                    directives sectorielles pour lesquelles il est soumis et soutient la DGNSI
                                           dans l’implémentation de la conformité.
                                       •   Il statue sur les mesures en place.
                                       •   Il est responsable de définir et de contrôler que l'implémentation des
                                           autorisations d'utilisation des données (rôle de la DGNSI) soit conforme
                                           à ses attentes.
                                       •   Il est responsable de la qualité des données émises : données
                                           cohérentes, uniques et complètes.
                                       •   Le producteur et le consommateur ont la responsabilité de garantir la
                                           qualité et la validité des données transmises
```

```text
     Quelques exemples            Exemples :
                                       •   Plan directeur cantonal : les entités de l’Etat sont les propriétaires des
                                           données. Elles sont sensibilisées, responsabilisées et accompagnées
                                           par la DGNSI pour réduire les risques de sécurité de l’information et
                                           assurer la conformité aux exigences légale en matière de données.
```

```text
    Découplage
DÉCOUPLAGE                        Tous les échanges synchrones ou asynchrones passent par un composant de
                                  découplage.
```

```text
          Raisonnement            (a) Le découplage permet à une application de fonctionner indépendamment
                                  des autres. Cela signifie que les changements dans une application n’affectent
                                  pas directement les autres, ce qui facilite la maintenance et l’évolution du
                                  système.
                                  (b) En permettant à tous les échanges de passer par un composant de
                                  découplage, le système peut gérer à la fois des communications synchrones et
                                  asynchrones. Cela offre une grande flexibilité, car le système peut s’adapter
                                  à différents types de communication en fonction des besoins.
```

```text
        Conséquences et          •    (a) Les règles et autres configurations implémentées dans le composant de
              exigences               découplage font partie intégrante du patrimoine applicatif gérées par le
                                      gestionnaire d’application (DGNSI).
```

## Page 9 / 18

- (a) Les échanges via des connexions point à point entre applications sont
proscrits.
- (b) A minima, le composant de découplage est hébergé dans le datacenter
de l'Etat de Vaud.
- (b) Le composant de découplage traduit les formats de données, orchestre
des flux de travail complexes, et gère la sécurité et la fiabilité des
échanges.
- (b) Le composant de découplage offre des mécanismes de gestion de trafic
(throtling, spipe, load balancing, …). Le composant de découplage répond
aux principes décrits dans la présente directive, à savoir : 5, 6, 9, 12 et 13.

```text
   Adéquation au niveau de qualité du SI producteur
ADÉQUATION AU NIVEAU             L’entité bénéficiaire consommateur doit s'adapter au niveau de service fournit
DE QUALITÉ DU SI                 par le producteur de la donnée.
PRODUCTEUR
```

```text
         Raisonnement            Le niveau adéquat de qualité d'un SI n'est pas nécessairement le même que
                                 celui d'un autre SI. En conséquence, le SI consommateur doit être capable, si
                                 nécessaire, de travailler dans un mode dégradé afin de s'adapter au niveau de
                                 qualité du SI producteur.
                                 En ce sens, l’entité bénéficiaire du SI consommateur doit :
                                      •   Soit s'entendre avec l’entité bénéficiaire du SI producteur afin qu'il
                                          augmente le niveau de qualité de son API (et plus généralement de son
                                          SI).
                                      •   (a) Soit accepter la situation du SI producteur et implémenter une
                                          architecture tolérante à la dégradation de qualité de service du SI
                                          producteur.
```

```text
       Conséquences et           (a) L’entité bénéficiaire doit définir ses exigences en mode dégradé pour les
             exigences           différents domaines de la qualité des applications :
                                      •   Indisponibilité : fenêtre de maintenance, panne, ...
                                      •   Performance : voir principe Performance.
                                      •   Évolutivité : voir principe Évolutivité.
                                      •   Facilité d'utilisation.
                                      •   Qualité des données.
                                 (a) Le SI consommateur doit être tolérants aux modes dégradés, il est aussi
                                 souvent nécessaire d'adapter les procédures métiers et de former les
                                 utilisateurs.
```

```text
     Quelques exemples           Le niveau de disponibilité de RCPers est inférieur au niveau attendu par le SI
                                 consommateur. En conséquence, il y a 2 options pour définir une architecture
                                 qui correspond aux exigences :
                                      •   L'entité bénéficiaire du SI en construction se met d'accord avec la
                                          Direction Générale des Finance (DGF), propriétaire de RCPers, pour
                                          une amélioration de la disponibilité.
```

## Page 10 / 18

- Le RSI/BA discute avec l'entité du bénéficiaire pour définir les
exigences en mode dégradé. Ce dernier définit la procédure métier et
l'architecte définit les mécanismes nécessaires pour atteindre le
niveau attendu.

```text
    Résilience
RÉSILIENCE                           Les systèmes d'échanges (producteur + composant de découplage +
                                     consommateur) sont conçus pour être résilients.
```

```text
             Raisonnement            (a) La résilience est essentielle afin de garantir la disponibilité et la fiabilité
                                     des échanges de données.
                                     (b) Il est indispensable de s'assurer que des mécanismes sont prévus afin de
                                     minimiser les interruptions et les pertes de données.
```

```text
       Conséquences et               (a) Construire des systèmes en gardant à l'esprit la résilience (voir aussi
             exigences               Découplage des échange) afin de garantir la continuité des performances en
                                     cas de pannes ou de perturbations. Mettre en œuvre des mécanismes de
                                     redondance, de basculement et des stratégies de reprise après sinistre pour
                                     maintenir les performances dans des conditions défavorables.
                                     (b) La fiabilité du système d'échange est mise en place par :
                                     •    La capacité de récupération des transactions (point d'attention : garantir
                                          la confidentialité), mettre en place des mécanismes de reprise sur
                                          incident.
                                     •    La tolérance aux défaillances.
                                     •    Un plan de reprise est défini en cas de sinistre majeur.
                                     •    Une gestion des erreurs, du suivi et des alertes. Pour les interfaces
                                          asynchrones, les erreurs métiers doivent pouvoir être observés et corrigés
                                          par le métier sans le besoin d'interaction avec la DGNSI.
                                     •    Effectuer des tests réguliers de résilience.
```

```text
     Quelques exemples               Utilisation de l'ESB comme composant de découplage :
                                     •    La capacité de rejouer les échanges au niveau de l'ESB, via la réinjection
                                          des messages.
                                     •    L'audit technique.
                                     Exemples de construction avec résilience :
                                     •    Réplication des serveurs et des données.
                                     •    Mise en place de clusters haute disponibilité.
                                     •    Utilisation de systèmes de sauvegarde automatique.
                                     •    Configuration de politiques de basculement automatique.
                                     •    Test régulier des plans de reprise du système applicatif après sinistre
                                          (PSA).
```

## Page 11 / 18

```text
   Performance
PERFORMANCE                     Les systèmes d'échanges sont conçus pour être performants.
```

```text
        Raisonnement            Ce principe découle des leviers du plan directeur cantonal :
                                "Développement de la résilience des SI" et "Maitriser les temps de réponse des
                                SI". Il sera généralisé dans le document "Directive d'Architecture d'Entreprise".
                                (a) Les niveaux de performances (min/max, mode dégradé) doivent être
                                documentés dans les spécifications du système d'échanges par le producteur
                                des données.
                                (b) Le cas échéant le producteur et le consommateur s'accordent pour adapter
                                ces niveaux au cahier des charges (augmentation de la performance,
                                acceptation d'un mode dégradé, etc).
```

```text
      Conséquences et                (a) Évolutivité : Les systèmes d'échanges doivent être conçus pour faire
            exigences                face à l'augmentation de la charge de travail et des demandes des
                                     utilisateurs sans dégradation significative des performances. Cela implique
                                     de concevoir des architectures qui peuvent facilement évoluer
                                     horizontalement (ajout de machines supplémentaires) ou verticalement
                                     (augmentation des ressources sur les machines existantes).
                                     (a) Optimisation des ressources : Optimiser l'utilisation des ressources
                                     (CPU, mémoire, stockage, bande passante réseau, etc).
                                     (a) Temps de réponse : Viser des temps de réponse acceptables pour les
                                     fonctions critiques. S'assurer que les temps de réponse répondent aux
                                     attentes des utilisateurs dans des conditions de charge normale et de
                                     pointe.
                                     (a) Accès optimisé aux données : Concevoir des modèles d'accès aux
                                     données qui minimisent la latence et maximisent le débit.
                                     (b) Rentabilité : L'architecte est en charge de trouver l'équilibre entre les
                                     exigences de performance et les considérations de coût afin d'obtenir une
                                     valeur optimale pour l'organisation. Il engage l'ensemble des parties
                                     prenantes et escalade dans les comités d'architecture adéquat si
                                     nécessaire
```

```text
    Quelques exemples           1. Evolutivité
                                     •   Architecture en cluster (nœuds, microservices).
                                2. Optimisation des ressources :
                                     •   L'équilibrage de la charge.
                                     •   La mise en cache et la mutualisation des ressources.
                                     •   Utilisation de protocoles efficients (non verbeux)
                                3. Temps de réponse
                                     •   Optimisation des requêtes de base de données.
                                     •   Mise en cache des contenus statiques.
                                     •   Mise à l'échelle automatique des ressources.
```

## Page 12 / 18

```text
                                         •     Optimisation du code côté client (prefetching des données,
                                               compression des messages, utilisation de technologies de websocket).
                                 4. Accès optimisé aux données
                                         •     Cache distribué.
                                         •     Partitionnement horizontal des données.
                                         •     Préchargement de données.
                                         •     Utilisation de techniques d'indexation efficaces.
```

```text
    Évolutivité
ÉVOLUTIVITÉ                      Les systèmes d'échange sont conçus pour qu'ils soient évolutifs sans remettre
                                 en question leur architecture.
```

```text
         Raisonnement            (a) Les métiers évoluent et impactent les mécanismes d'échange.
                                 (b) Le système d'échange et les systèmes associés doivent pouvoir être adaptés
                                 sans que l'architecture des échanges soit remise en question.
```

```text
       Conséquences et           •       (a) Favoriser l’évolutivité en fournissant des informations détaillées sur les
             exigences                   versions de l'API, les modifications, et les dépréciations, la documentation
                                         aide les développeurs à maintenir leur code à jour et à planifier les mises
                                         à niveau nécessaires, ce qui favorise une intégration à long terme plus
                                         stable et évolutive (réf : chapitre 2.10 de la DIRECTIVE DEVELOPPEMENTS
                                         SPECIFIQUES)
                                 (a) Adopter une stratégie de gestion des versions pour les APIs et les protocoles
                                 d'échange afin de permettre une évolution sans rupture, en assurant la
                                 compatibilité ascendante et en communiquant clairement les changements
                                 aux parties prenantes.
                                     •       (b) Les API sont versionnés de façon à éviter toute confusion sur les
                                             capacités des interfaces.
                                     •       (b) Plusieurs versions d'API sont supportées afin de permettre aux
                                             applications d'évoluer indépendamment.
                                     •       (b) Le nombre limité de versions supportées est toutefois limité à 3 pour
                                             des raisons de maintenabilité.
                                     •       (b) Une roadmap de mise à jour des API doit être définie et communiquée
                                             par le GA de l’application productrice.
```

```text
     Quelques exemples            •          eCH-0051 : norme pour l’échange de données dans le champ d’application
                                             de la police. La norme eCH-0051 permet aux systèmes d’échange de
                                             données de grandir et de s’adapter aux besoins sans remettre en question
                                             leur architecture sous-jacente. La norme eCH-0051 est conçue pour être
                                             évolutive tout en préservant la stabilité et la cohérence des échanges
                                             entre les agences de police. Elle offre un cadre flexible pour l’ajout de
                                             nouvelles fonctionnalités sans compromettre l’intégrité du système
                                             global.
```

## Page 13 / 18

```text
    Documentation autoporteuse et publiée
DOCUMENTATION                    La documentation est exhaustive et autoporteuse. Un service d'annuaire
AUTOPORTEUSE ET                  permet de publier et rechercher les API.
PUBLIÉE
```

```text
         Raisonnement            (a) La documentation des API joue un rôle crucial dans la réussite et l'adoption
                                 d'une API, en assurant qu'elle est facile à utiliser et bien comprise.
                                 (b) Un annuaire d'API, également appelé catalogue d'API, centralise et organise
                                 les différentes API disponibles au sein d'une organisation. Il sert plusieurs
                                 objectifs clés pour les développeurs, les architectes et les gestionnaires d'API :
                                      •   Regroupe toutes les API disponibles en un seul endroit, facilitant ainsi
                                          leur découverte et leur utilisation.
                                      •   Classement par catégories, tags, versions, et autres métadonnées pour
                                          faciliter la recherche.
```

```text
       Conséquences et                •   (a) Fournir une documentation complète et à jour pour toutes les
             exigences                    interfaces d'échange, incluant les spécifications techniques, les guides
                                          d'utilisation, et les exemples de code.
                                      •   (a) Fournir les éléments utiles à l'établissement d'une cartographie des
                                          échanges :
                                               o Le type de données échangées (objets métier, type de
                                                   messages, etc),
                                               o Le rattachement des échanges de données aux flux métier.
                                      •   (a) Adopter des normes de codage et des conventions nominales pour
                                          faciliter la compréhension et la maintenance.
                                      •   (b) Mettre en place un annuaire pour les API.
```

```text
    Surveillance et journalisation
SURVEILLANCE ET                  Les échanges sont surveillés et journalisés (cf. DÉFINITIONS).
JOURNALISATION
```

```text
         Raisonnement            La surveillance et la journalisation permettent d’assurer la sécurité, la
                                 conformité, l'auditabilité, l'intégrité et la disponibilité des données.
                                 Les événements collectés et les données journalisées sont nécessaires dans
                                 deux contextes complémentaires :
                                 a) la sécurité pour :
                                    • Identifier les comportements anormaux par rapport aux modèles
                                        établis et de générer en particulier des alertes pour toute activité
                                        suspecte ou non autorisée
                                    • Garantir le respect des régulations et standards en vigueur, et en
                                        particulier la LPrD ou les réglementations spécifiques aux métiers.
                                    • Faciliter les audits en fournissant des enregistrements détaillés des
                                        échanges de données.
                                    • Assurer que les données n'ont pas été altérées et maintenir la
                                        disponibilité des services en détectant les anomalies.
```

## Page 14 / 18

b) L’exploitation pour :
- Obtenir des indicateurs de volumétrie et de performance
- Détecter des problèmes et résoudre rapidement les incidents
- Comprendre les modèles d'utilisation, planifier la capacité et identifier
des opportunités d'optimisation.

```text
Conséquences et                Les conséquences et exigences ci-dessous s’appliquent pour les 2
      exigences                contextes.
                               Génération d’événements
                                      • Développer et configurer les applications et API pour générer des
                                      journaux d'événements détaillés, y compris les requêtes entrantes
                                      et sortantes, les réponses, les erreurs, et les exceptions pour
                                      permettre une analyse approfondie en cas de problèmes.
```

Collecte de données de surveillance
- Mettre en place des mécanismes pour collecter des données de
surveillance pertinentes telles que les temps de réponse, les taux
d'erreur et les volumes de trafic pour chaque échange entre
applications et via des API dans le respect du cadre légal,
réglementaire et des directives sectorielles.
- Analyse des anomalies : Utiliser des outils d'analyse avancés pour
examiner les logs et les transactions en continu, identifier les
comportements anormaux par rapport aux modèles établis et
générer des alertes pour toute activité suspecte ou non autorisée.
Métriques Clés
- Définir des métriques clés pour évaluer la performance et la
fiabilité des échanges, telles que les temps de latence, les taux de
réussite, et les délais de traitement pour surveiller la santé globale
du système.
Tableaux de bord de surveillance
- Créer des tableaux de bord de surveillance pour visualiser et
analyser les données collectées, en fournissant des indicateurs en
temps réel sur l'état et les performances des échanges entre
applications.
Alertes automatiques
- Configurer des alertes automatiques pour signaler les anomalies
ou les problèmes détectés lors de la surveillance, en définissant des
seuils d'alerte basés sur les métriques clés et les comportements
attendus du système.
Analyse et rapports
- Mettre en place des outils d'analyse et de génération de rapports
pour identifier les tendances, les modèles et les opportunités
d'amélioration à partir des données de surveillance collectées.
Traçabilité et audit
- Assurer la traçabilité des échanges de données afin de permettre
le suivi de l'origine, du cheminement et de la destination des
informations

## Page 15 / 18

- Fournir des entrants aux processus réguliers d'audit qui vérifient
la conformité aux régulations et standards en vigueur

```text
         Classification des données échangées
CLASSIFICATION DES DONNÉES                La classification des données échangées doit garantir une protection
ÉCHANGÉES                                 appropriée des informations en fonction de leur sensibilité, de leur
                                          criticité pour son utilisateur et du type de données, conformément aux
                                          contextes législatifs, réglementaires et contractuels appropriés.
```

```text
         Raisonnement            (a) Connaître les types de données échangées et leur classification afin (b)
                                 d'identifier les niveaux de protections nécessaires à appliquer sur les données
                                 en transit et stockées (même temporairement) dans le cadre des échanges.
```

```text
       Conséquences et          •    (a) Le propriétaire des données liste et classe ses données selon la directive
             exigences               en vigueur (05.2 Directive Classification de l’information_SX3118) et sur
                                     demande il est accompagné par la DGNSI.
                                •    (b) La DGNSI respecte les exigences du propriétaire des données.
                                •    (b) Le ou les consommateur(s) des données respectent les exigences du
                                     propriétaire.
                                •    (b) La solution doit garantir la confidentialité des données (ENF-SEC-4,
                                     référentiel des exigences non-fonctionnelles).
                                •    (b) La solution doit garantir un accès aux données aux seul personnes
                                     autorisées afin de protéger leur confidentialité (ENF-SEC-5, référentiel des
                                     exigences non-fonctionnelles).
```

```text
         Minimisation des données
MINIMISATION DES DONNÉES                  Prendre des mesures pour limiter la collecte, la création, l'utilisation, la
                                          diffusion, la maintenance, la conservation et/ou la divulgation des
                                          données échangées à ce qui est directement pertinent et nécessaire
```

```text
         Raisonnement            Limitation de l’impact d’une fuite de donnée (volontaire ou involontaire) en
                                 limitant les données échangées.
       Conséquences et           Pour chaque échange de données, il est essentiel de déterminer et de fournir
             exigences           aux consommateurs les informations minimales requises à l'exécution de la
                                 fonctionnalité prévue.
```

```text
     Quelques exemples                •     Bourse n'a pas besoin de connaitre le RDU, mais de savoir s'il est
                                            inférieur à un certain montant.
                                      •     Pour déterminer si une personne est majeure, on n’a pas besoin de sa
                                            date de naissance, mais uniquement de savoir s'il a plus de 18 ans.
```

## Page 16 / 18

```text
         Conservation des données
CONSERVATION DES DONNÉES                  Veiller à ce que les données temporaires soient conservées
                                          conformément au calendrier de conservation défini et respecter les
                                          obligations légales, réglementaires et contractuelles applicables.
```

```text
         Raisonnement            Protection contre des fuites de données (volontaires ou involontaires) en
                                 limitant la conservation de données temporaires à la durée nécessaire au
                                 traitement.
                                 Permet de répondre aux exigences métier des traitements de données.
```

```text
       Conséquences et          •    Le propriétaire des données statue sur la durée de vie des données,
             exigences               définissant les durées de conservation.
                                •    La DGNSI mettant en place les systèmes d'échanges fournit les outils
                                     nécessaires au propriétaire de données pour qu'il gère la durée de vie des
                                     données dans les systèmes d'échanges ou s'engage à gérer les durées de
                                     conservation conformément aux exigences du propriétaire des données.
```

```text
         Confiance Zéro
           CONFIANCE ZÉRO                 Mettre en œuvre des mécanismes sécurisés d’échanges de données entre
                                          applications basés sur le principe de confiance zéro.
```

```text
         Raisonnement            Le principe de confiance zéro (Zero Trust en anglais) est un modèle de sécurité
                                 qui repose sur l'idée que les menaces peuvent provenir aussi bien de l'intérieur
                                 que de l'extérieur du réseau.
                                 Le principe de confiance zéro permet dans le cadre d’un échange de données:
                                      •     (a) De garantir que seul le couple producteur /consommateur identifié
                                            et authentifié peut participer à l’échange.
                                      •     (b) De limiter l’accès aux données aux seule données nécessaires.
                                      •     (c) De révoquer un accès un tout temps.
```

```text
       Conséquences et           Aucun composant, qu'il s'agisse d'un utilisateur, d'un appareil ou d'une
             exigences           application, ne doit être automatiquement considérée comme fiable.
                                      •     (a) Vérification continue : Chaque tentative de connexion ou de
                                            transfert de données, que ce soit par des utilisateurs, des applications
                                            ou des API, doit être authentifiée et autorisée en permanence.
                                      •     (b) Accès minimal nécessaire : Les applications et API ne doivent se
                                            voir accorder que les permissions minimales nécessaires pour
                                            accomplir leurs tâches spécifiques. Cela inclut des contrôles
                                            granulaires pour l'accès aux données et aux API (ENF-SEC-5).
                                      •     (c) Le propriétaire des données peut révoquer les accès
                                            spécifiquement pour un échange identifié (propriétaire de données -
                                            consommateur).
```

## Page 17 / 18

### 2 ANNEXES

Cas d'usage
Pour illustrer ces principes dans le cadre d'échanges de données entre applications, prenons l'exemple concret
d'un système de gestion de commandes pour une chaîne de magasins (Application A) qui doit échanger des
données avec un système de gestion d'inventaire centralisé (Application B).

Contexte
- Application A : Système de gestion de commandes utilisé par les magasins pour gérer les commandes
clients.
- Application B : Système de gestion d'inventaire centralisé qui suit les niveaux de stock dans les entrepôts.

Scénario
Lorsqu'une commande est passée dans l'un des magasins, les informations de la commande doivent être envoyées
à l'Application B pour vérifier la disponibilité des stocks et ajuster les niveaux de stock en conséquence.

Implémentation des Principes Généraux
1 Favoriser l’interopérabilité des échanges
- Implémentation : "Utiliser des APIs WEB/RESTful" pour permettre à l'Application A d'envoyer des requêtes
HTTP à l'Application B. Les APIs suivent les standards ouverts (JSON, XML) pour garantir l'interopérabilité.
2 L’entité bénéficiaire propriétaire des données maîtrise des échanges
- Implémentation : L'Application B, en tant que propriétaire des données d'inventaire, gère les
autorisations d'accès. Elle fournit les identifiants aux applications autorisées pour les échanges de
données.
3 Découplage des échanges
- Implémentation : Utiliser un message broker (comme ActiveMQ) pour tous les échanges asynchrones.
L'Application A publie un message de commande dans une file d'attente, et l'Application B consomme ce
message pour traiter la commande.
4 Adéquation au niveau de qualité du SI producteur
- Implémentation : L'Application A doit s'adapter aux temps de réponse de l'API de l'Application B et gérer
les erreurs de manière appropriée (par exemple, réessayer en cas de timeout ou d'échec temporaire).
5 Résilience des échanges
- Implémentation : Mettre en place des mécanismes de résilience (retry, circuit breaker) pour gérer les
pannes temporaires. Utiliser des systèmes de files d'attente durables pour garantir que les messages ne
sont pas perdus en cas de panne.
6 Performance
- Implémentation : Optimiser les APIs pour la performance, utiliser des caches lorsque c'est possible et
dimensionner les infrastructures pour gérer les pics de charge.
7 Évolutivité

## Page 18 / 18

- Implémentation : Concevoir les APIs et le système d'échanges (message broker) de manière à pouvoir
ajouter de nouvelles fonctionnalités sans perturber les services existants. Utiliser des versions d'API pour
gérer les évolutions.
8 Documentation exhaustive et de qualité
- Implémentation : Fournir une documentation complète des APIs (OpenAPI/Swagger) et des schémas de
messages pour que les développeurs puissent facilement comprendre et utiliser les interfaces.
Documenter les flux métier en indiquant les objets échangés.
9 Observation des échanges
- Implémentation : Mettre en place des systèmes de monitoring (Appdynamics, ...) pour surveiller les
échanges de données et journaliser toutes les transactions pour faciliter le diagnostic des problèmes.
Enfin, fournir les traces d'audit nécessaires.
10 Classification des données échangées
- Implémentation : Classer les données de commande (nom du client, adresse, produits commandés)
comme sensibles et les chiffrer selon la directive SX3118.
11 Minimisation des données
- Implémentation : Limiter les données échangées aux seules informations nécessaires pour vérifier et
ajuster les stocks (ID de la commande, produits, quantités).
12 Conservation des données contrôlées
- Implémentation : Mettre en place des politiques de rétention pour les messages dans les files d'attente
et s'assurer que les données sont supprimées après traitement ou après une période définie
conformément aux réglementations.
13 Authentification des échanges
- Implémentation : Utiliser des mécanismes d'authentification standards pour les appels (API , …) . Assurer
que seuls les systèmes autorisés (Application A et B) peuvent interagir entre eux.

Liens PDF (annotations de la page) :

