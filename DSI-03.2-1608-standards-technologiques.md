# Standards technologiques

**Identifiant :** DSI-03.2-1608  
**Version :** 6.0  
**Date :** 03.03.2026  
**Classification :** Public (couverture) / Interne DGNSI (en-tête)  
**Statut :** Validé  
**Pages :** 140  
**PDF source :** `03.2 Directive Standards technologiques(2).pdf`  
**SHA-256 :** `883d452de742233fd84e503ce7beffbc15cdd86827d09fbe1f33a1d5b5f3eadc`

Note de conversion (hors texte officiel) : transcription automatique, sans synthèse ni actualisation. Les blocs à colonnes conservent la disposition du PDF ; les sauts de ligne et césures peuvent subsister. Les images de référence ne sont pas des transcriptions textuelles. Le PDF officiel prévaut.

> **Point à vérifier :** classification « Public » en couverture et « Interne DGNSI » dans les en-têtes. Les deux mentions sont conservées.

## Page 1 / 140

```text
Direction générale du numérique et des systèmes d’information
Avenue de Longemalle 1, CH-1020 Renens
www.vd.ch – T 41 21 316 26 00




                                                                                  DIRECTIVE



                           STANDARDS TECHNOLOGIQUES




               Classification :   Public
               Public cible :     Collaborateurs DGNSI + Fournisseurs

               Propriétaire :     ACT-AE
               Identifiant :      DSI-03.2-1608
               Statut :           Validé
               Version & Date : 6.0 du 03.03.2026
               Révision :         Semestrielle
               Emplacement :      Référentiel documentaire DGNSI
               Fichier :          03.2 Directive des Technologies standards.doc
```

## Page 2 / 140

```text
                                                                                             HISTORIQUE
REVISION                     Version    Date           Auteur(s)          Description
                                                                          (Adoption = avec référence au PV de décision)

                             4.5        09.06.2020 CJN,     IGN, MàJ : 2.2.3.3, 2.1.2.3, 6.2
                                                   DPR, DVN
                             5.0        11.02.2021 DVN                    MàJ Roadmap
                             5.1        19.04.2021 JVR, DVN               MàJ :2.4.1, maj roadmap
                             5.2        14.05.2021 DVN                    Màj roadmap + liens mega
                             5.3        20.12.2021 DVN-MKI                Màj 2.1.2.2
                             5.4        09.01.2024 CDIR                   Adoption
                             5.5        30.11.2024 Paride Zizzari, Révision, MàJ Roadmap
                                                   Jérôme Gillioz
                             5.6        13.05.2025 Paride Zizzari Document de travail
                             5.6.1      18.06.2025 Pascal         Relecture et corrections
                                                   Hallard,
                                                   Mathieu
                                                   Grevot, Elodie
                                                   Guillaubey
                             5.6.2      07.07.2025 David Pasquier Relecture et corrections
                             5.6.3      07.08.2025 Pascal Hallard Relecture et corrections
                             5.6.4      09.10.2025 Yves Delay             Relecture et corrections
                             6.0        03.03.2026 CDIR                   Revue forme et n°de version, Adoption
```

## Page 3 / 140

```text
                                                           TABLE DES MATIERES
                   1      INTRODUCTION                                                          6
                          1.1   Préambule                                                       8
                                1.1.1 Note d’utilisation                                        8
                                1.1.2 Nomenclature produits                                     8
                                1.1.3 Produit mutualisé et technologie                         10
                          1.2   Stack technologique et norme d’entreprise                      11
                                1.2.1 Définition                                               11
                                1.2.2 Évolution                                                11
                          1.3   Roadmaps et cycles de vie                                      12
                          1.4   Critères d’inclusion                                           13
                          1.5   Critères de retrait                                            13
                          1.6   Lignes directrices de l'informatique cantonale                 14
                                1.6.1 Acteurs et responsabilités                               15
                                1.6.2 Gestion des demandes changements concernant les
                                        standards                                              15
                   2      EXIGENCES SUR LES TECHNOLOGIES ET LES STACKS
                          TECHNOLOGIQUES                                                       16
                          2.1   Soutien technique                                              16
                                2.1.1 Identités et accès – plateforme IAM                      16
                                2.1.2 Gestion de contenu d’entreprise                          16
                                2.1.3 Automatisation de processus métier - BPM                 19
                                2.1.4 E-learning                                               19
                                2.1.5 Bureautique                                              20
                                2.1.6 Plateforme de conteneurisation OpenShift                 21
                          2.2   Soutien métier                                                 22
                                2.2.1 Finance                                                  22
                                2.2.2 Plateforme géomatique                                    22
                                2.2.3 Achat et Logistique                                      22
                                2.2.4 CyberAdministration                                      23
                                2.2.5 Ressources humaines                                      23
                                2.2.6 Archives cantonales                                      23
                                2.2.7 Informatique                                             23
                          2.3   Échanges                                                       24
                          2.4   Pilotage                                                       25
                                2.4.1 Plateforme décisionnelle, de reporting et de pilotage
                                        de la performance                                      25
                          2.5   Référentiels                                                   25
                                2.5.1 Registres des Tiers                                      25
                                2.5.2 Territoire                                               26
                                2.5.3 Registre du commerce                                     26
```

## Page 4 / 140

```text
                   3      EXIGENCES TECHNOLOGIQUES DU SOCLE D’INFRASTRUCTURE                     27
                          3.1   Serveurs Applicatifs                                             27
                          3.2   Bases de données (DB)                                            27
                          3.3   Systèmes d’exploitation (OS)                                     27
                   4      REGISTRES ASSOCIÉS                                                     28
                   5      INDICATEURS DE PERFORMANCE ET MÉTRIQUES DE CONTRÔLE                    29
                   6      ANNEXES                                                                30
                          6.1   Versions et cycle de vie des technologies du socle applicatif    30
                          6.2   Versions et cycle de vie des technologies d’infrastructure       37
                          6.3   Versions et cycle de vie des technologies de l’environnement
                                de travail numérique                                             44
                          6.4   Fiches produits                                                  46
                                6.4.1 Microsoft Exchange                                         46
                                6.4.2 API Exchange – Happy Exchange                              49
                                6.4.3 Conservation Probatoire                                    51
                                6.4.4 Éditique                                                   58
                                6.4.5 Plateforme Emailing                                        63
                                6.4.6 IAM ACV                                                    66
                                6.4.7 Certificat numérique VD                                    73
                                6.4.8 PartageVD – Partage et coédition                           75
                                6.4.9 Plateforme Appian                                          79
                                6.4.10 Plateforme Bonita                                         83
                                6.4.11 Plateforme de conteneurisation OpenShift                  86
                                6.4.12 Produit GED                                               89
                                6.4.13 RSD FOLDERS                                               94
                                6.4.14 Smart Edit                                                97
                                6.4.15 Produit Tungsten Automation                               99
                                6.4.16 TYPO3 CMS                                                103
                                6.4.17 Wiki Projets ACV                                         105
                                6.4.18 Surveillance de la performance                           109
                                6.4.19 GITAM (Gestion Industrialisée des Terminaux et
                                        Applications Mobiles)                                   113
                                6.4.20 REFINF                                                   116
                                6.4.21 SIF – Système d’Information Finance                      119
                                6.4.22 Produit de Centralisation et gestion des logs            121
                                6.4.23 Cognos                                                   124
                                6.4.24 Tableau                                                  126
                                6.4.25 RCEnt                                                    129
                                6.4.26 RCPers                                                   132
                                6.4.27 REFINF                                                   135
                                6.4.28 SITI                                                     138
```

## Page 5 / 140

```text
                                                               TABLE DES FIGURES
                   Figure 1 – Le SI de l’ACV et ses produits                                         8
                   Figure 2 – Positionnement des types de produits sur le SI de l'ACV                9
                   Figure 3 - Roadmap et cycles de vie des technologies                          13
```

Visuel de référence (page originale 5, y compris les couleurs et figures) :

![Page 5 — DSI-03.2-1608](assets/DSI-03.2-1608/page-005.png)

## Page 6 / 140

### 1 INTRODUCTION

```text
OBJECTIFS                           Connaître les technologies standards et leurs versions supportées à la DGNSI afin
                                    de maîtriser les éléments d’infrastructures qui soutiennent les produits de
                                    l’Administration Cantonale Vaudoise.
                                    Guider les choix des fournisseurs, prestataires et intégrateurs de solutions
                                    informatiques dans l’utilisation des technologies afin de limiter des produits qui
                                    n’entrent pas dans ces standards.
                                    Avoir une référence sur les versions des technologies standards afin de préparer
                                    les plans de maintenance.
                                    Participer à la rationalisation des produits technologiques
```

```text
DOMAINE D’APPLICATION               La présente directive s’applique :
                                    • Au périmètre tel que défini par le règlement informatique (RIC), soit à
                                       toutes les entités de l’Administration cantonale, à l’exception de
                                       l’informatique pédagogique, de l’informatique des hautes écoles et de
                                       l’informatique de Hospices/CHUV
                                    • A l’ordre judiciaire vaudois dans le respect des conventions spéciales
                                      réglant ses relations avec la DGNSI.
                                    • Par convention, à toute autre entité partenaire.
```

```text
PUBLIC CIBLE                        Collaborateurs DGNSI, fournisseurs, prestataires et intégrateurs de solutions
                                    informatiques.
```

```text
VALIDITE                            Immédiate
```

REFERENCES

##### 172.62.1 Règlement relatif à l’informatique cantonale (RIC)

```text
              DSI-02.1-1329         02.1 Politiques pour une architecture d’entreprise
              DSI-03.2-1800         03.2 Directive Standard de développements spécifiques
            DSI-05.2-SX3023         05.2 Directive Gestion des actifs
            DSI-05.2-SX3027         05.2 Gestion surveillance et journalisation
              DSI-02.3-1931         02.3 Procédure Traiter les exceptions aux standards
              DSI-04.2-2274         04.2 Directive Homologation des technologies.pdf
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/6100cd92-577e-40cd-975e-6cd5a81336a0/03.2+Directive+Standard+Developpements+specifiques.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/ef47ae91-d473-4b19-9c96-73bfd9d2e26c/05.2+Directive+Gestion+des+actifs.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/c30713f8-3ab1-488c-aae3-68276c595672/05.2+Directive+Gestion+surveillance+et+journalisation_SX3027.pdf
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/78487380-175b-40d3-adfa-a9cf8b959e89/02.3+Proc%c3%a9dure+Traiter+les+demandes+d+exception+aux+standards+d+architecture+et+aux+exigences+de+s%c3%a9curit%c3%a9.pdf
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/0f81362e-9737-4512-a512-9f67426a3d2a

## Page 7 / 140

```text
ACRONYMES
                     AdmCV         Administration cantonale vaudoise
                           EB      Entité bénéficiaire
```

```text
DEFINITIONS
                     Produit       Un actif tangible ou un ensemble d'actifs. Un produit est l’élément tangible,
                                   matériel ou immatériel, fournit par la DGNSI à l’utilisateur de la prestation.
               Technologie         Un élément matériel ou logiciel, proposé et reconnu par le marché, nécessaire
                                   au fonctionnement d’une application ou d’un de ses composants et que l'on
                                   peut réutiliser sans modification. Elle se caractérise par une version et un
                                   cycle de vie.
   Technologies standards          Les technologies standards sont un ensemble de technologies et de
                                   prescriptions d'utilisation produites par la DGNSI relevant du domaine
                                   d’application de cette directive.
     Stack technologique           Ensemble des technologies, langages de programmation, frameworks, outils et
                                   services utilisés ensemble pour développer, faire fonctionner et déployer une
                                   application, un produit ou un système informatique.
  Roadmap technologique            La roadmap technologique est le plan d'évolution d'une technologie standard de
                                   la DGNSI et a pour objectif de suivre les évolutions proposées par son éditeur
                                   afin d'éviter l'obsolescence. Ce plan trace l’évolution souhaitée (ou nécessaire)
                                   des technologies et des produits de la DGNSI.
         Cycle de vie des          Le cycle de vie des technologies est inclus dans la roadmap technologique. Il
            technologies           contient les versions, les dates et l’état de la technologie en cours à la DGNSI.
     Plan de maintenance           Livrable annuel élaboré pour chaque produit lors de l'initialisation de la
                                   maintenance de l’année N+1. Il s’appuie sur le catalogue des maintenances
                                   adaptatives, qui recense les produits et technologies en fin de vie (EOL – End Of
                                   Life) issus de la roadmap technologique.
                        Socle      Selon le RIC art. 3 al. 3, par socle des systèmes d'information, on entend
                                   l'ensemble des éléments communs aux systèmes d'information métiers ou
                                   supportant ces derniers. Il s'agit notamment de l'ensemble :
                                        •    des infrastructures techniques ;
                                        •    des plateformes logicielles communes ;
                                        •    des référentiels et des données de base partagés ;
                                        •    des standards en matière de technologies de l'information et de la
                                             communication.
```

Liens PDF (annotations de la page) :

- https://prestations.vd.ch/pub/blv-publication/actes/consolide/172.62.1?key=1546876278124&id=ae59adff-f4e5-4e55-8f9f-4251a850adbd

## Page 8 / 140

#### 1.1 Préambule

##### 1.1.1 Note d’utilisation

Cette directive est structurée de manière à mettre en correspondance les produits mutualisés (Annexe 6.4) avec
les exigences sur les technologies sur lesquelles ces produits sont basés (Section 2 et 3).
Par exemple le produit 6.4.26 RCPers fait usage des technologies mentionnées dans la section 2.5.1.1 Registre
cantonal des personnes (RCPers).

##### 1.1.2 Nomenclature produits

Selon le plan directeur cantonal des systèmes d'information, le SI de l'ACV est constitué des systèmes
d’information métiers sectoriels (composante « 1 », couleur orange dans le schéma ci-dessous) soutenus par un
socle des systèmes d’information (composantes « 2 à 9 », couleur turquoise, selon le RIC art. 3 al. 3).

Figure 1 – Le SI de l’ACV et ses produits

Liens PDF (annotations de la page) :

- https://prestations.vd.ch/pub/blv-publication/actes/consolide/172.62.1?key=1546876278124&id=ae59adff-f4e5-4e55-8f9f-4251a850adbd

Visuel de référence (page originale 8, y compris les couleurs et figures) :

![Page 8 — DSI-03.2-1608](assets/DSI-03.2-1608/page-008.png)

## Page 9 / 140

Les produits du SI de l’ACV sont classifiés selon le schéma suivant (figure 2) :

Figure 2 – Positionnement des types de produits sur le SI de l'ACV

```text
  Catégorie         Type de produit          Définition                                         Exemples (non exhaustifs)
  Produits          Produits Métiers         Produits portés par une Entité Bénéficiaire        NEO, LAGAPEO, TAO-PP,
  sectoriel                                  (EB) et utilisés uniquement pour l'EB elle-        PPMS, REFEDU
                    Spécifiques              même.
  Produits          Produits Métiers         Produits portés par une EB et mis à                RCPERS, RCENT, SI-
  mutualisés        transverses              disposition de l’ensemble des EB.                  Finance, JBM, vd.ch
                    Produits                 Produits portés par la DGNSI et mis à              Activités VD, GED,
                    Transverses              disposition de l’ensemble des EB.                  Dématérialisation, Gestion
                                                                                                des identités (IAM)
                    Produits                 Ces produits sont une partie du socle des          Serveurs physiques,
                    Technologiques           systèmes d’information de l’ACV tel que            serveurs virtuels, Bases de
                                             décrit dans le plan directeur cantonal. Ils sont   données, Enterprise
                                             les briques de base sur lesquelles sont            Service Bus, Appian
                                             construits les autres produits de la DGNSI.
```

Visuel de référence (page originale 9, y compris les couleurs et figures) :

![Page 9 — DSI-03.2-1608](assets/DSI-03.2-1608/page-009.png)

## Page 10 / 140

##### 1.1.3 Produit mutualisé et technologie

La DGNSI distingue la notion de « produit mutualisé » de celle de « technologie » sur la base des critères
suivants :
a)   Un « produit mutualisé » (par exemple, le produit GED) :
- est maintenu, supporté et recommandé par une entité dédiée de la DGNSI, telle que l’équipe ETN-GDC.
- peut garantir sa compatibilité avec d’autres produits (comme c’est le cas du produit GED avec le produit
Conservation Probatoire).
- peut être constitué de plusieurs composants, qu’il s’agisse d’autres produits ou de technologies
spécifiques. Par exemple, le produit GED intègre Alfresco, Alfred Desktop, ged.vd et l’API GED.

b)   Une « technologie » (par exemple Alfresco) :
- est issue du marché ou de la communauté open source et sa maintenance est assurée par son fournisseur
ou sa communauté.
- elle dispose d’un cycle de vie propre au fournisseur et un cycle de vie adapté par la DGNSI
- peut également être constituée d’autres technologies intégrées.

Si un projet veut utiliser une technologie qui n’est pas portée par un produit mutualisé, il a la responsabilité de
la gérer.

## Page 11 / 140

#### 1.2 Stack technologique et norme d’entreprise

##### 1.2.1 Définition

Lorsqu’un produit (ou un composant de produit) peut être implémenté avec plusieurs stacks technologiques, la
DGNSI sélectionne celles qu’elle adopte comme standard.
Par exemple, pour le composant Alfresco du produit GED (voir tableau ci-dessous), il est possible de
l’implémenter avec diverses bases de données tels qu’Oracle, PostgreSQL, MySQL ou d’autres encore, mais la
DGNSI n’en retient que deux dans ses standards (voir tableau ci-dessous).

```text
                    Stack technologique pour Alfresco                 Norme d’entreprise
                    Linux-Tomcat-Oracle EE                            privilégié
                    Linux-Tomcat-PostgreSQL                           non standard
                    Linux-Tomcat-MySQL                                non standard
                    Linux – OpenShift – Oracle EE                     accepté
```

La norme d'entreprise représente l’état de standardisation que la DGNSI a défini pour une technologie ou une
stack technologique. Les définitions sont les suivantes :

```text
 Norme d’entreprise          Définition
```

```text
                             Technologies le plus souvent mises à disposition dans le cadre d’un produit DGNSI, pour lequel
 Privilégié                  la DGNSI assure une intégration homologuée et un accompagnement de prestations
                             garantissant un niveau de service et une gestion de l’obsolescence.
```

```text
                             Technologies répondant aux critères de base d’exploitation, dont le choix est motivé par
 Accepté
                             l’absence d’alternative privilégiée ou par le coût trop élevé des solutions de niveau supérieur.
                             • Technologies que la DGNSI ne souhaite pas.
 Non standard                • Technologies qui ont pu constituer un standard privilégié ou accepté à un moment donné,
                               mais qui ont depuis été écartées par la DGNSI
À noter que :
    •    Une technologie peut être Privilégiée tout en comportant des versions retirées ou en fin de vie.
    •    À l’inverse, une technologie Non standard peut avoir des versions encore en production avec des dates
         de fin de support à venir.
```

##### 1.2.2 Évolution

La norme d’entreprise d’une technologie ou d’une stack technologique est amenée à évoluer.
Le Gestionnaire d’Application (ou le porteur de la technologie) est responsable de proposer un changement et
de mandater une étude d’impact qui sera soumise au comité d’architecture d’entreprise pour validation.

## Page 12 / 140

#### 1.3 Roadmaps et cycles de vie

Chaque technologie évolue au fil du temps et se décline généralement en plusieurs versions successives. La
DGNSI a défini un cycle de vie en 4 états pour les versions d’une technologie :

```text
                      En homologation            En production            En fin de vie        Retiré
```

```text
     En                    La version de la technologie est en phase de validation et suit le processus
     homologation           d’homologation de la DGNSI.
                           Elle n’est pas encore autorisée pour un usage en production.
                           Cette étape permet d’évaluer sa conformité technique, sécuritaire et fonctionnelle.
     En production         La version de la technologie est validée et déployée en production. Elle peut être
                            utilisée pour tout nouveau projet ainsi que pour garantir la continuité des systèmes
                            existants.
     En fin de vie         Lorsque la fin de support, qu’elle soit générale ou spécifique à la DGNSI, est atteinte
                            dans une période de moins de 12 mois.
                           La version de la technologie est encore utilisée au sein de la DGNSI, mais elle n’est
                            plus recommandée par l’architecture pour de nouveaux usages.
                           Seules les versions encore en production doivent être utilisées, tant pour les solutions
                            que pour la gestion des habilitations et des droits d’accès.
                           La version de la technologie est en cours de sortie progressive du portefeuille.
                           Un plan de migration ou de remplacement doit être proposé.
     Retiré                Plus aucune application ne l’utilise.
                           Tous les contrats associés ont été arrêtés.
```

Plusieurs versions d’une même technologie peuvent donc être déployées sur les environnements de production
si leur statut le permet.
La roadmap technologique est le plan d'évolution de l’ensemble des technologie exploitées à la DGNSI et a pour
objectif de suivre les évolutions proposées par son éditeur afin d'éviter l'obsolescence. Ce terme est aussi utilisé
pour désigner la roadmap de l'ensemble des technologies de la DGNSI (cf figure 3).

Visuel de référence (page originale 12, y compris les couleurs et figures) :

![Page 12 — DSI-03.2-1608](assets/DSI-03.2-1608/page-012.png)

## Page 13 / 140

Figure 3 - Roadmap et cycles de vie des technologies

#### 1.4 Critères d’inclusion

L’inclusion d’une technologie dans cette directive repose sur l’analyse de sa pertinence à la DGNSI dans la
conception et la réalisation de solutions informatiques. Elle est réalisée selon les processus de la DGNSI et validée
par le comité d’architecture d’entreprise.
Concrètement, seules les technologies qui ont un impact direct ou structurant sur l’architecture, la sécurité, ou
la performance des systèmes informatiques sont retenues dans le périmètre de cette directive.
Les utilitaires génériques tels que « 7-zip », « Capture d’écran », ne jouant pas un rôle déterminant dans la
construction ou l’intégration d’une solution informatique, sont donc exclus (hormis les technologies listées dans
le produit Bureautique transverse).

#### 1.5 Critères de retrait

Le retrait d’une technologie de cette directive repose sur les critères ci-dessous (liste non exhaustive) :

1. Critères de retrait immédiat (priorité critique)
- Risques de sécurité majeurs
- Fin de support éditeur/communauté
- Incompatibilité bloquante

2. Critères de retrait programmé (dépréciation planifiée)
- Obsolescence technique
- Inadéquation stratégique
- Coût total de possession (TCO) défavorable
- Déclin d'usage et de pertinence
- Disponibilité d'alternatives matures
Le retrait est réalisé selon les processus de la DGNSI et validé par le comité d’architecture d’entreprise.

Visuel de référence (page originale 13, y compris les couleurs et figures) :

![Page 13 — DSI-03.2-1608](assets/DSI-03.2-1608/page-013.png)

## Page 14 / 140

#### 1.6 Lignes directrices de l'informatique cantonale

```text
L'informatique de l'AdmCV est structurée selon des lignes directrices qui définissent le processus de sélection
des solutions applicatives. Ce processus repose sur les règles de priorité suivantes, appliquées dans l'ordre :
❶ Rationalisation et mutualisation :
   •   Utiliser prioritairement
           o     Les produits mutualisés,
           o     Des systèmes existants (applications ou composants applicatifs) déjà utilisés par d'autres entités
                 de l’état ou d’autres administrations (confédération, cantons, …),
           o     Des produits du marché.
❷ Utilisation des produits mutualisés (PM) :
   •   Les projets doivent exploiter les fonctionnalités des PM lorsqu’elles couvrent leurs besoins fonctionnels.
   •   Si un PM ne couvre pas la majorité des besoins, il est possible d’adapter ses fonctionnalités à partir de
       son modèle d'architecture, tout en respectant l’objectif de mutualisation.
   •   Pour des besoins spécifiques, un module dédié peut être développé dans le cadre du projet. Le CoPil des
       PM décidera de son intégration éventuelle dans le catalogue produit.
❸ Développements spécifiques :
   •   Si les points ❶ et ❷ ne peuvent être suivis, il est alors seulement possible de recourir à des
       développements spécifiques
   •   Les développements spécifiques doivent respecter les principes définis dans la directive des
       développements spécifiques.
❹ Gestion de l’obsolescence des composants techniques :
   •   Le choix des composants techniques doit respecter la politique de gestion de l’obsolescence, gérée dans
       le référentiel d’architecture du SI (Hopex).
❺ Préférence pour les solutions légères :
   •   La DGNSI privilégie les solutions sous la forme de clients légers (applications web accessibles via un
       navigateur) et adaptées aux terminaux mobiles (responsive design).
   •   L’utilisation de clients lourds reste exceptionnelle et doit être dûment justifiée.
```

## Page 15 / 140

##### 1.6.1 Acteurs et responsabilités

```text
 Acteurs                      Responsabilités
 Comité d’architecture          •   Définit et fait évoluer les standards technologiques (ajout, retrait),
 d’entreprise                   •   fait évoluer le cadre de la présente directive,
                                •   valide les demandes d’ajouts de technologie aux standards.
 Gestionnaire                   •   Contribue à la rédaction et à la mise à jour de la présente directive en
 d’application, porteur             définissant les roadmaps des technologies.
 de technologie
 Architecte                     •   Propose et analyse les demandes d’ajout aux standards,
                                •   prépare et argumente les « Demandes de décision d’exception d’architecture».
 Direction de la DGNSI          •   Valide la directive et le plan de mise en œuvre,
                                •   valide ou refuse une exception aux standards.
```

##### 1.6.2 Gestion des demandes changements concernant les standards

Les standards définis par la DGNSI sont appelés à s’adapter à l’évolution des technologies et des besoins.
Afin de prendre en compte ces changements, ce document est révisé au minimum une fois par an. Les demandes
d'évolution ou de corrections sont communiquées par Jira, projet «Système de Management DGNSI».
Tous les acteurs liés à l'informatique peuvent en tout temps demander une évolution de ce document.

## Page 16 / 140

```text
      2 EXIGENCES SUR LES TECHNOLOGIES ET LES
                      STACKS TECHNOLOGIQUES

2.1 Soutien technique

2.1.1 Identités et accès – plateforme IAM
Bloc fonctionnel                  Technologie                                Stack technologique        Norme
                                                                                                        d’entreprise
Identités et accès                OpenAM                                     Linux                         Accepté
                                  PIAM (développement spécifique)            Linux - Java                  Privilégié
                                  IDM ACV (Sailpoint IIQ)                    Linux                         Privilégié
                                  IAM admin (développement                   Linux - Java                  Privilégié
                                  spécifique)
                                  IAM Cyber                                  Linux - Java                  Privilégié
                                  Self-Service                               Linux - Java
                                                                                                           Privilégié
                                  (développement spécifique)
                                  OpenDJ AM                                  Linux - LDAP                  Privilégié
                                  OpenDJ CTS                                 Linux - LDAP                  Privilégié
                                  OpenDJ ConfigStore                         Linux - LDAP                  Privilégié
                                  OpenDJ ACE (annuaire ACE)                  Linux - LDAP                  Privilégié
                                  ADFS                                       Windows                       Privilégié
                                  Entra ID                                   Azure (Cloud)                 Accepté
                                  Keycloak (transverse IAM)                  Openshift / Linux - Java      Privilégié
                                  Shared-IAM (développent                    Lib Java, OS indép.           Privilégié
                                  spécifique)




2.1.2 Gestion de contenu d’entreprise

               Acquisition
Bloc fonctionnel                  Technologie                                Stack technologique        Norme
                                                                                                        d’entreprise
Gestion de contenu                Kofax
d’entreprise                      (Capture, KFS, KTM – RAD, OCR,             Windows-IIS-SQL Server        Privilégié
Acquisition, documents papier     ICR)
```

Visuel de référence (page originale 16, y compris les couleurs et figures) :

![Page 16 — DSI-03.2-1608](assets/DSI-03.2-1608/page-016.png)

## Page 17 / 140

```text
                Gestion électronique des documents
Bloc fonctionnel                   Technologie                                Stack technologique      Norme
                                                                                                       d’entreprise
GED legacy                         Alfresco                                   Linux-Tomcat-Oracle EE      Accepté
                                   Alfresco                                   OpenShift – Oracle EE       Privilégié
Client collaboratif                Alfred Desktop                             Windows                   Non standard
Produit GED                        Alfresco
                                                                              OpenShift – Oracle EE       Privilégié
                                   API GED
Front GED                          GED.VD                                     OpenShift                   Privilégié




                Case Management
Bloc fonctionnel                   Technologie                                Stack technologique      Norme
                                                                                                       d’entreprise
Case Management                    Appian                                     Linux- Oracle/Postgres      Privilégié




                Plateforme de développement rapide en bases de données
Bloc fonctionnel                   Technologie                                Stack technologique      Norme
                                                                                                       d’entreprise
Plateforme de
développement rapide de DB
Serveur applicatif                 Filemaker Pro                              Windows Server              Privilégié
Client lourd (dev. et
                                   Filemaker Pro                              Windows (PC)                Privilégié
maintenance)
Client lourd pour mobile           Filemaker Go                               iOS                         Accepté




                Diffusion et publication

                Éditique
Bloc fonctionnel                   Technologie                                Stack technologique      Norme
                                                                                                       d’entreprise
Gestion de contenu
d’entreprise
Diffusion et publication
                                   Streamserve                                Linux - Oracle              Privilégié
Éditique
Conception, Composition            Streamserve                                Linux - Oracle              Privilégié
Tri, Regroupement                  Streamserve                                Linux - Oracle              Privilégié
Impression directe                 Streamserve +                              Linux - Oracle              Privilégié
Impression de masse                Streamserve +                              Linux - Oracle              Privilégié
Transformation APF to
                                   Compart                                    Linux                       Privilégié
PDF
```

Visuel de référence (page originale 17, y compris les couleurs et figures) :

![Page 17 — DSI-03.2-1608](assets/DSI-03.2-1608/page-017.png)

## Page 18 / 140

```text
Bloc fonctionnel                   Technologie                               Stack technologique           Norme
                                                                                                           d’entreprise
Conversion de documents            ConversionService (Aspose)                Windows – MS SQL                 Privilégié
Plateforme éditique pour SAP
                                   Document Presentment                      Linux - Oracle                   Privilégié
4/Hana


                Edition interactive
Bloc fonctionnel                   Technologie                               Stack technologique           Norme
                                                                                                           d’entreprise
Gestion de contenu
d’entreprise
Édition interactive                Semeion                                   Windows – IIS – MS SQL           Privilégié


                E-mailing
Bloc fonctionnel                   Technologie                               Stack technologique           Norme
                                                                                                           d’entreprise
Gestion de contenu
d’entreprise
Diffusion et publication, E-
                                   Oem Pro                                   Linux-Apache-MySQL-PHP            Accepté
mailing




               Système de Conservation Probatoire
Bloc fonctionnel                      Technologie                            Stack technologique           Norme
                                                                                                           d’entreprise
Gestion de contenu
d’entreprise                          Spark Archives
                                                                             Linux-Oracle EE                  Privilégié
Système de conservation               Version : Eldorado
probatoire
Définition du référentiel de          Archiclass                             Windows                          Privilégié
conservation probatoire
Service de dépôt entre la GED et
le système de conservation            Service de dépôt                       Linux-Oracle EE-Apache Nifi      Privilégié
probatoire




               Stockage longue durée
Bloc fonctionnel                   Technologie                               Stack technologique           Norme
                                                                                                           d’entreprise
Gestion de contenu
                                   Folders                                   Linux                             Accepté
d’entreprise
```

Visuel de référence (page originale 18, y compris les couleurs et figures) :

![Page 18 — DSI-03.2-1608](assets/DSI-03.2-1608/page-018.png)

## Page 19 / 140

```text
                Gestion de contenu WEB
Bloc fonctionnel                    Technologie                               Stack technologique       Norme
                                                                                                        d’entreprise
Gestion de contenu
d’entreprise                        Typo3                                     Linux-Apache-MySQL-PHP       Privilégié
  Gestion du contenu Web


                Plateformes collaboratives
Bloc fonctionnel                    Technologie                               Stack technologique       Norme
                                                                                                        d’entreprise
Gestion de contenu
                                    Confluence                                Linux-Tomcat-PostgreSQL      Privilégié
Plateforme collaborative
Serveur de messagerie               MS Exchange                               Windows                      Privilégié
Client lourd-messagerie             Outlook                                   Windows                      Privilégié
                                    Outlook for Mac                           MacOs                        Privilégié
Client léger                        OWA (Outlook Web Access)                  Windows/Linux/Ubuntu         Privilégié


                Partage
Bloc fonctionnel                    Technologie                               Stack technologique       Norme
                                                                                                        d’entreprise
Gestion de contenu
d’entreprise                        HCP Anywhere                              Appliance                    Privilégié
PartageVD
                                    OOS (Office Online Server)                Windows                      Privilégié
Client lourd                        HCP Anywhere (client)                     Windows,MacOS                Privilégié


2.1.3 Automatisation de processus métier - BPM
Bloc fonctionnel                     Technologie                              Stack technologique       Norme
                                                                                                        d’entreprise
Automatisation de processus
                                     BonitaBPM                                Tomcat-Oracle EE-Linux       Privilégié
métier
    Développement                    BonitaBPM-Studio                         Linux, Windows               Privilégié


2.1.4 E-learning
Bloc fonctionnel                    Technologie                               Stack technologique       Norme
                                                                                                        d’entreprise
E-learning                          Claroline
                                                                              Linux-Apache-MySQL-PHP       Privilégié
                                    (Format du livrable - SCORM)
```

Visuel de référence (page originale 19, y compris les couleurs et figures) :

![Page 19 — DSI-03.2-1608](assets/DSI-03.2-1608/page-019.png)

## Page 20 / 140

```text
2.1.5 Bureautique
 Bloc fonctionnel                   Technologie                               Stack technologique            Norme
                                                                                                             d’entreprise
 Bureautique                        MS Word                                   Windows                           Privilégié

                                    MS Excel                                  Windows                           Privilégié

                                    MS PowerPoint                             Windows                           Privilégié

                                    MS Visio Viewer                           Windows                           Privilégié
 Runtime                            Java JRE (*)                              Windows                          Non standard

                                    MS Access Runtime (*)                     Windows                          Non standard

                                    Oracle Client (*)                         Windows                          Non standard
(*) Ces composants ont été sortis des standards de développement, mais ils sont encore installés sur les postes de travail
pour supporter l'historique.


                 Navigateurs web
Les applications développées et achetées sont indépendantes du type de navigateur au travers d'une
compatibilité avec les standards du web (HTML, CSS, JS) publiés par le World Wide Web Consortium (W3C). Tout
autre choix doit être soumis via une lettre d'exception.


 Bloc fonctionnel                   Technologie                               Stack technologique            Norme
                                                                                                             d’entreprise
                                    Firefox ESR                               Windows, MacOS, Linux             Privilégié
 Navigateur pour les
 applications métiers et            Safari                                    MacOS et iOS                      Privilégié
 internet
                                    Edge*                                     Windows, MacOS                    Privilégié
                                    Chrome*                                   Windows, MacOS, Linux             Privilégié
                                    Autres                                    Tous                             Non standard

*Mise à jour automatique sans exception, même sectorielle. De plus Chrome ne sera disponible qu’en libre-service (interdit
dans les regroupements métiers).


                 Bureautique transverse
 Bloc fonctionnel                   Technologie                               Stack technologique            Norme
                                                                                                             d’entreprise
 Bureautique transverse             MS Access                                 Windows                          Non standard
                                    MS Project Standard                       Windows                            Accepté
                                    ProjectLibre                              Windows                           Privilégié
                                    MS Visio Standard                         Windows                           Privilégié
                                    FileMaker                                 Windows                          Non standard
                                    Scribus                                   Windows                           Privilégié
                                    GIMP                                      Windows                           Privilégié
                                    Adobe Photoshop                           Windows                            Accepté
                                    Adobe Lightroom                           Windows                            Accepté
```

Visuel de référence (page originale 20, y compris les couleurs et figures) :

![Page 20 — DSI-03.2-1608](assets/DSI-03.2-1608/page-020.png)

## Page 21 / 140

```text
 Bloc fonctionnel                   Technologie                               Stack technologique             Norme
                                                                                                              d’entreprise
                                    Adobe Creative Cloud                      Windows                            Accepté
                                    Adobe Acrobat Pro                         Windows                            Accepté
                                    Kofax Power PDF                                                              Privilégié
                                    XnView                                    Windows                            Privilégié
                                    Inskape                                   Windows                            Privilégié
                                    Windows Movie Maker                       Windows                            Privilégié
                                    Audacity                                  Windows                            Privilégié
                                    Mind Manager Pro                          Windows                          Non standard
                                    XMind                                     Windows                            Privilégié
                                    Ingres Client*                            Windows                          Non standard
                                    MS SQL Server Client*                     Windows                          Non standard
                                    FileZilla                                 Windows                            Privilégié
                                    KeePass                                   Windows                            Privilégié
                                    Greenshot                                 Windows                            Privilégié
                                    PDF Creator                               Windows                            Privilégié
                                    PDF Split and Merge                       Windows                            Privilégié
                                    ActivePresenter                           Windows                            Privilégié
                                    Putty, MTPutty                            Windows                            Privilégié
                                    Notepad++                                 Windows                            Privilégié
                                    Paint.Net                                 Windows                            Privilégié
                                    Rweb                                      Linux- Tomcat                      Privilégié
*Ces composants sont encore installables sur demande sur les postes de travail pour supporter l'historique.


2.1.6 Plateforme de conteneurisation OpenShift
Note : l’utilisation d’OpenShift repose nécessairement sur des conteneurs exécutés sous Linux.


 Bloc fonctionnel                  Technologie                                Stack technologique             Norme
                                                                                                              d’entreprise
 Gestionnaire de paquets           HELM Chart                                                                    Privilégié

 Gestionnaire des images           Librairie DGNSI                                                               Privilégié

 Déploiement des applications      TESSERAKT                                                                     Privilégié

 Gestionnaire des journaux         Stdout, stderr, & splunk                                                      Privilégié

 Gestionnaire de                                                                                                 Privilégié
                                   ConfigMaps & Secret
 configurations
```

Visuel de référence (page originale 21, y compris les couleurs et figures) :

![Page 21 — DSI-03.2-1608](assets/DSI-03.2-1608/page-021.png)

## Page 22 / 140

```text
2.2 Soutien métier

2.2.1 Finance
    Bloc fonctionnel                    Technologie                               Stack technologique             Norme
                                                                                                                  d’entreprise
    Finance                             SAP S/4 HANA                              Hana-Linux                          Privilégié
    Client lourd                        SAP GUI                                   Windows                             Accepté
    Client léger                        SAP Fiori launchpad                       Edge, Firefox, Chrome, Safari       Privilégié


2.2.2 Plateforme géomatique
    Bloc fonctionnel                    Technologie                               Stack technologique             Norme
                                                                                                                  d’entreprise
    Patrimoine Géomatique
        DAO                             AutoCAD                                   Windows                             Accepté
       Cartographie                     ArcGIS                                    Windows                             Privilégié
                                        Topobase                                  Windows                             Accepté
                                        QGIS                                      Windows                           Non standard
       Échange géodonnées               FME                                       Windows                             Privilégié
                                                                                  OracleSpatial - Surcouche
        SGBD géomatique                 ArcSDE                                                                        Privilégié
                                                                                  Géographique - Unix
        Server WEB SIG                  ArcGIS Server                             Windows                             Privilégié


Outre les applications citées ci-dessus, la plate-forme géomatique s’appuie sur un certain nombre de standards reconnus au
niveau international dans ce domaine. Il s’agit en particulier de :
•   REST : Representational State Transfer, on accède à une ressource (par son URI unique) pour procéder à diverses
    opérations.
•   WMS : Web Map Service, protocole de communication avec les serveurs Web cartographiques permettant de récupérer
    des données de type image.
•   WFS : Web Feature Service, protocole de communication avec les serveurs Web cartographiques permettant de
    récupérer des données de type vectoriel.

•      Interlis : format de description et d’échange de données géomatiques


2.2.3 Achat et Logistique
                                               Technologie                        Stack technologique             Norme
              Bloc fonctionnel
                                                                                                                  d’entreprise

    Achat et logistique y compris Stock        SAP S4 Hana                        Hana-Linux                          Privilégié

                Client lourd                   SAP GUI                            Windows                             Accepté

                Client léger                   SAP Fiori launchpad                Edge, Firefox, Chrome, Safari       Privilégié

    Gestion de stock, uniquement suite                                            Python-PostgreSQL Javascript-
                                               Odoo                                                                   Privilégié
           à l’accord de la DAL                                                   XML
```

Visuel de référence (page originale 22, y compris les couleurs et figures) :

![Page 22 — DSI-03.2-1608](assets/DSI-03.2-1608/page-022.png)

## Page 23 / 140

```text
2.2.4 CyberAdministration
N/A


2.2.5 Ressources humaines
N/A


2.2.6 Archives cantonales
N/A


2.2.7 Informatique

                Plateforme d’Assurance qualité / Tests
                                        Technologie (*)                       Stack technologique   Norme
          Bloc fonctionnel
                                                                                                    d’entreprise
                                        ALM Octane
            Informatique                (décommissionnement fin               Windows                   Accepté
      Assurance qualité / Tests         2026)
                                        Xray (Plug-in JRA)                    Web                       Privilégié
                                        Unified Functional Testing
                                                                              Windows                   Privilégié
                                        (UFT)
   Tests fonctionnels automatisés
                                        QA Tools: Selenium,
                                                                              Java                      Privilégié
                                        RestAssured, Serenity
                                        Load Runner Enterprise                Windows                   Privilégié
  Tests de charge et performance
                                        JMeter                                Linux                     Privilégié
       Test multiplateformes des
                                        BrowserStack                          Web                       Privilégié
             navigateurs




                Urbanisme du système d'information
 Bloc fonctionnel                        Technologie                          Stack technologique   Norme
                                                                                                    d’entreprise
 Informatique
 Urbanisme du système                    Hopex                                Windows - MS SQL          Privilégié
 d'information
```

Visuel de référence (page originale 23, y compris les couleurs et figures) :

![Page 23 — DSI-03.2-1608](assets/DSI-03.2-1608/page-023.png)

## Page 24 / 140

```text
                 Gestion Industrialisée des Terminaux et Applications Mobiles
                 (GITAM)
Bloc fonctionnel                        Technologie                          Stack technologique             Norme
                                                                                                             d’entreprise
Informatique
Gestion Industrialisée des                                                   MS Windows Server, MS IIS MS
                                        WorkSpace One                                                            Privilégié
Terminaux et Applications Mobiles                                            SQL Server et Appliance Linux
(GITAM)
    Navigateur web                      Web de Workspace One                 iOS                                 Privilégié




                 Gestion des logs
Bloc fonctionnel                        Technologie                          Stack technologique             Norme
                                                                                                             d’entreprise
Gestionnaire de la collecte et
                                        Splunk                               Linux                           Privilégié
l’indexation des logs
Gestionnaire des performances des                                                                            Privilégié
                                        AppDynamics                          Linux
applications




2.3 Échanges
Bloc fonctionnel                        Technologie                          Stack technologique             Norme
                                                                                                             d’entreprise
Plateforme EAI                          ESB                                  Apache ActiveMQ - Linux             Privilégié

                                        ESB                                  Apache Karaf - Linux                Privilégié
```

Visuel de référence (page originale 24, y compris les couleurs et figures) :

![Page 24 — DSI-03.2-1608](assets/DSI-03.2-1608/page-024.png)

## Page 25 / 140

```text
2.4 Pilotage

2.4.1 Plateforme décisionnelle, de reporting et de pilotage de la
      performance
Bloc fonctionnel                        Technologie                        Stack technologique             Norme
                                                                                                           d’entreprise
Aide à la décision
   Reporting                            Cognos Analytics                   Windows-Oracle EE                   Privilégié
   Requêtes Ad-hoc                      Cognos Analytics                   Windows-Oracle EE                   Privilégié
   Analyse     multidimensionnelle      Cognos Analytics                   Windows-Oracle EE                   Privilégié
    Visualisation et exploration,
    Cartographie,
    Tableaux de bord,                   Tableau                            Windows - PostgresSQL               Privilégié
    Storytelling
    Statistique et   prévisionnel
                                                                                                              Privilégié
   Pilotage de la     performance       Tableau                            Windows - PostgresSQL
                                                                                                              (en cours)
   ETL, DQM                             Talend                             Linux-Oracle EE                     Accepté
                                        Pypeliner                          Linux-Python-Postgress/Oracle       Privilégié



2.5 Référentiels

2.5.1 Registres des Tiers

                Registre Cantonal des personnes (RCPers)
Bloc fonctionnel                       Technologie                          Stack technologique            Norme
                                                                                                           d’entreprise
Registres des Tiers
Registre cantonal des personnes -
                                       Développement spécifique             Linux-Tomcat-Oracle EE             Privilégié
RCPers


                Registre Cantonal des Entreprises (RCEnt)
Bloc fonctionnel                       Technologie                          Stack technologique            Norme
                                                                                                           d’entreprise
Registres des Tiers
Registre Cantonal des
                                       Talend Data Services                 Linux-Oracle EE                    Privilégié
Entreprises - RCEnt
```

Visuel de référence (page originale 25, y compris les couleurs et figures) :

![Page 25 — DSI-03.2-1608](assets/DSI-03.2-1608/page-025.png)

## Page 26 / 140

```text
                Système d’identification des tiers (SiTi)
 Bloc fonctionnel                      Technologie                          Stack technologique      Norme
                                                                                                     d’entreprise

 Registres des Tiers
 Système d’identification
                                       Développement spécifique             Linux-Tomcat-Oracle EE       Privilégié
 des tiers - SiTi


2.5.2 Territoire

                Référentiel des Infrastructures (Ref-INF)
 Bloc fonctionnel                      Technologie                          Stack technologique      Norme
                                                                                                     d’entreprise
 Territoire
 Référentiel des Infrastructures -
                                       Développement spécifique             Linux-Tomcat-Oracle EE       Privilégié
 Ref-INF




2.5.3 Registre du commerce
L’instanciation de produit pour une entité de l’état se fait par un paramétrage dédié sur le même stack
technologique que le produit (voir Annexe 6.4).
```

Visuel de référence (page originale 26, y compris les couleurs et figures) :

![Page 26 — DSI-03.2-1608](assets/DSI-03.2-1608/page-026.png)

## Page 27 / 140

```text
                                           3 EXIGENCES TECHNOLOGIQUES
                                             DU SOCLE D’INFRASTRUCTURE

3.1 Serveurs Applicatifs
Bloc fonctionnel                        Technologie                          Stack technologique   Norme
                                                                                                   d’entreprise
Plateforme WEB/applicatif               Tomcat                               Linux                     Privilégié
                                        Open JDK                             Linux RHE                 Privilégié
                                        Jboss                                Linux                   Non standard
                                        Weblogic                             Linux                   Non standard
                                        Websphere                            AIX                     Non standard
                                        Open Shift                           Kubernetes                Privilégié
PHP                                     Apache HTTPD                         Linux RHE                 Privilégié
Reverse Proxy                           Apache HTTPD                         Linux RHE                 Privilégié
ASP/.NET                                IIS                                  Windows                   Privilégié



3.2 Bases de données (DB)
Bloc fonctionnel                        Technologie                          Stack technologique   Norme
                                                                                                   d’entreprise
Plateforme DB                           Oracle EE                            Oracle Linux              Accepté
                                        MS SQLServer                         Windows                   Privilégié
                                        PostGreSQL                           Linux                     Privilégié
                                        MySQL                                Linux                     Privilégié
                                        Ingres                               Linux                   Non standard
                                        DB2                                  zOS / Linux             Non standard



3.3 Systèmes d’exploitation (OS)
Bloc fonctionnel                        Technologie                          Stack technologique   Norme
                                                                                                   d’entreprise
Plateforme OS Serveurs                  Windows Server                                                 Privilégié
                                        AIX                                                          Non standard
                                        Solaris                                                      Non standard
                                        RedHat Linux                                                   Privilégié
                                        zOS                                                          Non standard
                                        Windows                                                        Privilégié
Plateforme OS Poste de travail          Linux                                                        Non standard
                                        MacOS                                                          Accepté
Plateforme OS Poste de travail
                                        Ubuntu                                                         Privilégié
développeur
                                        iOS                                                           Privilégié
Plateforme OS Mobile                    Android                                                      Non standard
```

Visuel de référence (page originale 27, y compris les couleurs et figures) :

![Page 27 — DSI-03.2-1608](assets/DSI-03.2-1608/page-027.png)

## Page 28 / 140

```text
                                                               4 REGISTRES ASSOCIÉS

Nom                   Emplacement                    Propriétaire                Protection   Rétention

Référentiel du SI     MEGA + CMDB                    Dir. Stratégie et           Standard     Standard
                                                     organisation
```

Visuel de référence (page originale 28, y compris les couleurs et figures) :

![Page 28 — DSI-03.2-1608](assets/DSI-03.2-1608/page-028.png)

## Page 29 / 140

```text
                               5 INDICATEURS DE PERFORMANCE
                                   ET MÉTRIQUES DE CONTRÔLE
Indicateurs                                   Définitions

Taux de conformité technologique              Taux de conformité des solutions aux standards privilégiés ou
                                              acceptés
Taux de conflits technologiques               Taux de solutions présentant un conflit technologique dans les
                                              12 mois
Evolution de l’obsolescence                   Suivi trimestriel des applications sujettes à une obsolescence
technologique                                 technologique majeure
```

Visuel de référence (page originale 29, y compris les couleurs et figures) :

![Page 29 — DSI-03.2-1608](assets/DSI-03.2-1608/page-029.png)

## Page 30 / 140

```text
                                                                                                                         6 ANNEXES

           6.1 Versions et cycle de vie des technologies du socle applicatif

                                           En
                                                                      En production           En fin de vie             Retiré
                                           homologation



           Le passage de l’état En homologation à l’état En production dépend des tests de conformité réalisés par la
           DGNSI, comme décrit dans la directive 04.2 Directive Homologation des technologies.pdf.


                     Bloc                                                 Édition /                                                      Fin de support
                                    Technologie             Version                    Etat              En PR dès le   Fin de support
                     fonctionnel                                          Distribution                                                   étendu



                                                            4.6.0.38
              Partage de            HCP Anywhere
                                                            Hotfix:                    En fin de vie     01.02.2024     31.08.2028       31.08.2028
               fichiers             (HITACHI)
                                                            0002

                                    IAM ACV / Agent                                    En
                                                            2025.X                                       31.03.2026
                                    Web (OpenAM)                                       homologation
                                    IAM ACV / Agent
                                                            5.9.1                      En fin de vie
                                    Web (OpenAM)

                                    IAM ACV / OpenAM        7.2.0                      En fin de vie     10.05.2023     07.04.2025       07.04.2027

                                                            7.X ou                     En
                                    IAM ACV / OpenAM                                                     30.09.2026
                                                            8.X                        homologation

                                    IAM ACV / OpenDJ
                                                            7.3.3                      En fin de vie                    09.10.2025       07.04.2027
                                    ACE

                                    IAM ACV / OpenDJ                                   En
                                                            7.5.2                                        30.09.2025     07.04.2027       07.04.2029
Identités et accès




                                    ACE                                                homologation
                                    IAM ACV / OpenDJ
                                                            7.5.2                      En production 15.07.2025         07.04.2027       07.04.2029
                                    AM

                                    IAM ACV / Sailpoint
                                                            8.4p1                      En production 26.11.2024         21.09.2026       21.07.2027
                                    IIQ

                                    IAM Cyber / Open
                                                            7.3.0                      En fin de vie     30.07.2023     30.10.2025
                                    AM

                                    IAM Cyber / Open
                                                            7.2.0                      En fin de vie     31.03.2023
                                    IDM
                                    IAM Cyber /
                                                            7.1.2                      En fin de vie     31.03.2023
                                    OpenDJ

                                                                                       En
                                    IAM Cyber Keycloak      26.2                                         31.12.2025
                                                                                       homologation
                                    IAM Keycloak
                                                            26.2.4                     En production 13.02.2025
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/0f81362e-9737-4512-a512-9f67426a3d2a

Visuel de référence (page originale 30, y compris les couleurs et figures) :

![Page 30 — DSI-03.2-1608](assets/DSI-03.2-1608/page-030.png)

## Page 31 / 140

```text
                                   Bloc                                                   Édition /                                                      Fin de support
                                                      Technologie             Version                  Etat              En PR dès le   Fin de support
                                   fonctionnel                                            Distribution                                                   étendu

                                                      Privileged Access
                                                      Management PAM          8.0                       En production 30.09.2025        31.12.2028       31.12.2028
                                                      (Safeguard)

                                                      ADFS                    2019                      En production 20.06.2020        13.10.2026       14.10.2031

                                                      Microsoft Entra ID                                En
                                                                                                                         31.03.2026
                                                      (Azure AD)                                        homologation

                                                                                                        En                              No EOS Date      No EOS Date
                                                      Kofax Capture           11.2                      homologation     2026           Assigned         Assigned

                                                      Kofax Capture           11.1                      En production 07.06.2023        03.03.2026       03.03.2027

                                                      Kofax Front Office
                                                                              4.3                       En production 07.06.2023        31.12.2028       NO EOS
                                                      server

                                                      Kofax Total Agility     7.1                       Retiré                          17.12.2024       17.12.2025
                                       Acquisition




                                                      Kofax
                                                      Transformation          7.1.0.2                   En production 07.06.2024        09.05.2026       09.05.2027
                                                      Module

                                                      kofax
                                                                                                        En
                                                      Transformation
                                                                                                        homologation
                                                      Modules                 2025.1                                     2026           11.03.2028       11.03.2029

                                                      Kofax VRS               5.2                       En fin de vie    07.06.2020     10.01.2024       10.01.2025

                                                                                                        En
                                                      Kofax VRS               5.3                                        31.12.2025     31.12.2029
                                                                                                        homologation

                                                      Alfresco                23.4.x                    En production 01.12.2025        01.11.2025       01.11.2027

                                                      Alfresco                4.x.x                     Retiré                          03.12.2024       01.06.2018

                                                      Alfresco                5.0.x                     En fin de vie                   01.12.2027       01.12.2018

                                                      Alfresco                5.1.x                     En fin de vie                   01.06.2018       01.03.2019
Gestion de contenu d’ entreprise




                                                      Alfresco                5.2.x                     En fin de vie    01.01.2019     01.02.2020       01.02.2022
                                       GED




                                                      Alfresco                6.2.x                     En fin de vie    01.02.2021      01.11.2021         01.11.2022

                                                      Alfresco                7.2.x                     En fin de vie    01.09.2022      01.03.2024         01.03.2025

                                                      Xenit Alfred
                                                                              3.8.15                    En fin de vie    2021
                                                      Desktop

                                                      Xenit Alfred
                                                                              4.4.x                     En production 2026
                                                      Desktop
```

Visuel de référence (page originale 31, y compris les couleurs et figures) :

![Page 31 — DSI-03.2-1608](assets/DSI-03.2-1608/page-031.png)

## Page 32 / 140

```text
Bloc                                                                   Édition /                                                      Fin de support
                                   Technologie             Version                  Etat              En PR dès le   Fin de support
fonctionnel                                                            Distribution                                                   étendu

                                   Appian                  24.4                      En fin de vie    28.05.2024     07.11.2025
manage
 ment
 Case




                                   Appian                  25.3                      En production 25.02.2026        15.08.2026       17.02.2027


                                   Filemaker               20/2023                   En production                   31.12.2025
   Plateforme de développement
    rapide en bases de données




                                   Filemaker server        18                        En fin de vie                                    31.01.2025

                                   Filemaker server        19.x                      En fin de vie                                    30.06.2025
                                                                                     En
                                   Filemaker               21/2024                                                   30.06.2026
                                                                                     homologation

                                                                                     En
                                   Filemaker               22/2025                                                   30.07.2027
                                                                                     homologation

                                                           APM :
                                   SMART EDIT (ex
                                                           3.141129                  En production 27.01.2025
                                   BICE)
                                                           .1140

                                   OEM Pro (outil e-
                                                           4.7.0                     Retiré           29.05.2014     30.06.2027       30.06.2020
                                   mailing)
       Diffusion et publication




                                   OEM Pro (outil e-
                                                           4.13                      Retiré           29.05.2014     30.06.2022       30.06.2022
                                   mailing)

                                   OEM Pro (outil e-                                 En
                                                           5.x.x                                      2023
                                   mailing)                                          homologation

                                                           22.3.GA.                                2024 avec
                                   Exstream Doc
                                                           16.6.60.2                 En production SAP for           31.08.2027
                                   Presentement
                                                           86                                      HANA

                                                           23.3
                                   Exstream                Build                     En
                                                                                                      2026           31.12.2031
                                   Streamserve             16.6.70.9                 homologation
                                                           83
                                                           21.3
                                   Exstream
                                                           Build                     En production 01.04.2021        31.08.2026
                                   Streamserve
                                                           16.6.4

                                                           RSD
                                                           Solution
                                   RSD Folders             1.6.0                     Retiré           01.11.2023     31.01.2025
                                                           Folders
                                                           6.4
       Conservation




                                                           RSD
                                                           Solution
                                   RSD Folders             1.7.0                     En production 01.01.2025
                                                           Folders
                                                           6.4

                                                           2.8
                                   SPARK Archives          (Eldorado Spark           En production 31.10.2025        31.12.2027
                                                           )         Archives
```

Visuel de référence (page originale 32, y compris les couleurs et figures) :

![Page 32 — DSI-03.2-1608](assets/DSI-03.2-1608/page-032.png)

## Page 33 / 140

```text
     Bloc                                                                                                    Édition /                                                     Fin de support
                                                                        Technologie             Version                   Etat             En PR dès le   Fin de support
     fonctionnel                                                                                             Distribution                                                  étendu

                                                                                                2.8
                                                                        SPARK Archives          (Eldorado                 En production 31.10.2025        30.09.2027       30.06.2028
                                                                                                )         Archives

                                                                        Service de dépôt
                                                                                                1.0.8                     En production 01.10.2025        30.09.2027       30.06.2028
                                                                        (Amexio)

                                                                        ArchiClass              3.2.4                     Retiré           25.02.2020

                                                                        ArchiClass              3.5.0                     En production 25.08.2025

                                                                        TYPO3                   10                        En fin de vie    30.04.2021     01.05.2023       01.05.2026
                                              Gestion de contenu WEB




                                                                        TYPO3                   11                        En production 30.04.2024        01.11.2024       01.11.2027

                                                                        TYPO3                   12                        En               -              01.05.2026       01.05.2029
                                                                                                                          h     l   ti
                                                                        TYPO3                   7                         En fin de vie    2016           30.04.2018       31.12.2022

                                                                        TYPO3                   8                         Retiré           2018           01.04.2020       01.04.2024

                                                                        TYPO3                   9                         En fin de vie    31.12.2019     01.10.2021       01.10.2024

                                                                        Confluence              9.2                       En fin de vie    15.07.2025     10.12.2026       10.12.2026

                                                                        MS Exchange on                       On
                                                                                                SE                        En production 31.08.2025        Pas connu        Pas connu
                                       collaboratives




                                                                        premise                              Premise
                                        Plateformes




                                                                                                Evolution
                                                                                                Continue
                                                                                                (Monthly
                                                                        Outlook 365                                       En production 31.12.2021        31.12.2099       31.12.2099
                                                                                                Enterpris
                                                                                                e
                                                                                                Channel)

                                                                        BonitaBPM               2021.1-                   En fin de vie    05.12.2023     20.01.2023
n de processus
Automatisatio

 métier - BPM




                                                                                                0811
                                                                                                (7.12.7)
                                                                        BonitaBPM               2024.2-                   En production 31.12.2024        03.02.2026
                                                                                                u0
                                                                                                (10.0.1)

                                                                        Loadrunner
                                                                                                25.1                      En production                   31.08.2027
                                                                        Enterprise
    Plateforme d’ Assurance qualité / Tests




                                                                        Loadrunner                                        En
                                                                                                25.3                                       01.11.2025     31.08.2028
                                                                        Enterprise                                        homologation

                                                                        UFT One                 25.2                      En fin de vie                   30.11.2026

                                                                                                                          En
                                                                        UFT One                 25.4                                       01.11.2025     30.04.2027
                                                                                                                          homologation

                                                                        Octane                  15.1.40.83                En fin de vie                   31.08.2024

                                                                        Xray                    7.11.1                    En production

                                                                        QA Tools                3.4                       En fin de vie                   01.03.2026

                                                                        QA Tools                3.6                       En production 12.01.2026

                                                                        BrowserStack            8.9                       En production
```

Visuel de référence (page originale 33, y compris les couleurs et figures) :

![Page 33 — DSI-03.2-1608](assets/DSI-03.2-1608/page-033.png)

## Page 34 / 140

```text
     Bloc                                                         Édition /                                                      Fin de support
                              Technologie             Version                  Etat              En PR dès le   Fin de support
     fonctionnel                                                  Distribution                                                   étendu

Urbanisme du                                                                    En
                              Mega                    Aquila                                                    31.01.2026       30.06.2026
   système                                                                      homologation
d’information                 Mega                    V5                        En fin de vie    27.09.2023     31.12.2024       30.09.2025

                              SAP WS                  v1.0                      En production

                                                      2022
                              SAP S/4H                                          En production 01.04.2024        31.12.2027
                                                      FPS02

                                                      2023                      En
                              SAP S/4H                                                           10.05.2026     31.12.2030       31.12.2031
                                                      FPS04                     homologation

                              CRM 7.0 EHP4            SPS 23                    En production 25.05.2025        31.12.2027       31.12.2030

                                                                                En
                              CRM 7.0 EHP4            SPS 25                                     10.05.2026     31.12.2027       31.12.2030
                                                                                homologation

                              SAP NETWEAVER
                                                      SPS 31                    En production 25.05.2025        31.12.2027       31.12.2030
                              7.5 (BW inclus)

                              SAP NETWEAVER                                     En
                                                      SPS 33                                     10.05.2026     31.12.2027       31.12.2030
     Finances




                              7.5 (BW inclus)                                   homologation

                              SAP Interfaçe des
                              flux de paiement -
                                                                                En
                              mise à jour de pain     v1.X
                                                                                homologation
                              QR-facture et
                              CAMT

                              SAP Interfaçe des
                                                      v1.X                      En production
                              flux de paiement

                              SAP Interfaçe ACI       v1.X                      En production

                                                       2.0 SPS
                                                      07
                              SAP Hana                                          En production                   30.04.2028
                                                      Revision
                                                      079

                              Inkasso - SAP ECC6                                En fin de vie

                              API Cartographique
                                                      4.2.96                    Retiré           2024           30.06.2025       30.06.2025
                              - topomaps

                              API Cartographique      4.2.96AG
     Plateforme géomatique




                                                                                En fin de vie    2025           30.06.2026       30.06.2026
                              - topomaps              S113

                              API Geo - Esri js api 1.1.1                       En fin de vie    2024           30.06.2026       30.06.2026

                              API Geo - Esri js api 1.2.0                       En production 2025              30.06.2028       30.06.2028

                              ArcGIS Desktop          10.6.1                    En fin de vie    2021

                              ArcGIS Desktop          10.8.2                    En fin de vie    2024           30.06.2026       30.06.2026

                              ArcGIS Enterprise       11.3                      En production 2025              31.05.2026       31.05.2028
```

Visuel de référence (page originale 34, y compris les couleurs et figures) :

![Page 34 — DSI-03.2-1608](assets/DSI-03.2-1608/page-034.png)

## Page 35 / 140

```text
          Bloc                                                                   Édition /                                                      Fin de support
                                             Technologie             Version                  Etat              En PR dès le   Fin de support
          fonctionnel                                                            Distribution                                                   étendu

                                             ArcGIS Enterprise       11.5                      En fin de vie    2025           31.05.2027       31.05.2029

                                             ArcGIS Pro              3.2                       En production 2023              30.06.2026       31.05.2025

                                             ArcGIS Pro              3.3                       En production 2024              31.05.2026       31.05.2027

                                             AutoCAD                 2021        AUTODESK      En fin de vie    2022

                                             AutoCAD                 2024        AUTODESK      En production 2025              15.05.2027

                                             BaCAD                   2023         AUTODESK     En fin de vie    2024

                                             BaCAD                   2024         AUTODESK     En production 2025

                                             AutoCADMap 3D           2021         AUTODESK     En fin de vie    2020           30.06.2025       30.06.2025

                                             AutoCADMap 3D           2025         AUTODESK     En production 2025              30.06.2028       30.06.2028

                                             FME                     2021.2                    En fin de vie    2022           31.12.2024

                                             FME                     2023.1                    En production 2023              31.12.2026

                                             FME                     2025.x                    En production 2025              31.12.2028

                                             QGIS                    3.28.8                    En production 2023

                                             Sync'Serv.Net           2.x                       En               2026           30.06.2028       30.06.2028
                                                                                               homologation
                                             Sync'Serv.Net           1.3.2630                  En fin de vie    2021           30.06.2025       30.06.2025

                                             Sync'Serv.Net           1.6.5                     En fin de vie    2023           30.06.2026       30.06.2026

                                             TopoMaps                4.2.96       TOPOMAT En fin de vie         2023           30.06.2026       30.06.2026

                                             _Maps                                TOPOMAT En production 2025

                                             Apache ActiveMQ         5.18                      En production 22.05.2024        11.03.2025

                                             Servicemix              Karaf 4.1                 Retiré           2018
              Echanges techniques EAI/ESB




                                             Servicemix              Karaf 4.2                 En fin de vie    2020

                                             Servicemix              Karaf 4.3                 En production 19.07.2023
Echange




                                             Servicemix              Karaf 4.4                 En production 09.02.2024

                                             esb-client              5.9.x                     En production 22.12.2023

                                             esb-client              6.x                       En production 19.12.2023

                                             client Sedex            7.13                      En production 11.09.2025        18.05.2026
```

Visuel de référence (page originale 35, y compris les couleurs et figures) :

![Page 35 — DSI-03.2-1608](assets/DSI-03.2-1608/page-035.png)

## Page 36 / 140

```text
           Bloc                                                                           Édition /                                                      Fin de support
                                                      Technologie             Version                  Etat              En PR dès le   Fin de support
           fonctionnel                                                                    Distribution                                                   étendu

                                                      Cognos Analytics        12.0.1                    En production 2024              30.06.2027       30.06.2027
                    reporting et de pilotage de la
                    Plateforme décisionnelle, de




                                                      Tableau (Tableau                                  En production 09.2025           24.10.2026       24.10.2027
                                                                              2024.2.13
                                                      Prep)
                            performance




                                                      Tableau (Tableau        2024.2.13                 En production 09.2025           22.07.2027       22.07.2028
Pilotage




                                                      Server, portail)

                                                      Tableau (Tableau        2024.2.1                  En production 10.02.2025        24.10.2026       24.10.2027
                                                      Desktop)                3
                                                      Tableau (Tableau                                  En production 10.02.2025        24.10.2026       24.10.2027
                                                                              2024.3.0
                                                      Reader)

                                                      Talend                  7.3.1                     En fin de vie    30.11.2021     30.11.2024       31.05.2025

                                                      Talend                  8.0.1                     En production 10.2025
                                                                                                        En
                                                      Pypeliner               1.0.0
                                                                                                        homologation

                                                      Microstrategy           2021                      En fin de vie                   01.09.2025       01.09.2026

                                                                                                        En
                                                      JIRA DGNSI              10.3.6                                     15.09.2025     05.12.2026
                                                                                                        homologation
           Gestion des activités




                                                      JIRA DGNSI              8.20.12                   En fin de vie    15.09.2022     31.10.2023       31.12.2024


                                                      JIRA SPEI               8.5.4                     Retiré           27.05.2021     07.10.2021       07.10.2022


                                                      JIRA SSCM               10.3.6                    En fin de vie    08.06.2025     05.12.2026

                                                      ActivitésVD (Jira
                                                                              9.6.0                     En fin de vie    10.07.2023     24.01.2025
                                                      ACV)

Gestion des                                           Odoo                    14                        En fin de vie    05.07.2021     30.11.2023       30.09.2027
stocks                                                Odoo                    15                        En fin de vie    30.11.2023     30.11.2024       30.09.2027

                                                      NeoPlayer               V4                        En production 4T.2017

                                                      eSirius                 14.3.0.0                  En fin de vie    25.05.2022     16.12.2025       16.12.2025
Ticketing
                                                                                                        En
                                                      eSirius                 14.6.6.0                                   T3 2025
                                                                                                        homologation
```

Visuel de référence (page originale 36, y compris les couleurs et figures) :

![Page 36 — DSI-03.2-1608](assets/DSI-03.2-1608/page-036.png)

## Page 37 / 140

```text
6.2 Versions et cycle de vie des technologies d’infrastructure
Domaine              Bloc                                                                                                            Fin de
                                                                       Edition /                        En production   Fin de
Technolo             foncti              Technologie     Version                      État                                           support
                                                                       Distribution                     dès le          support
gie                  onnel                                                                                                           étendu
                                                         1.8                          En production     18.03.2014      30.11.2026   30.11.2026
                                                         11                           En fin de vie     2018            01.10.2024
                                         Open JDK
                                                         17                           En production     2022            01.09.2026
                                                         21                           En production     2023            01.09.2026
                                         JDK Oracle      1.8                          En fin de vie     01.03.2016      31.12.2030
                                                         10.1          Application    En production                     01.05.2027   30.08.2028
                                         Apache                        Server
                       Plateformes WEB




                                         Tomcat          9             Application    En production                     31.12.2025   31.12.2026
                                                                       Server
                                         Apache          2.4                          En production                     31.05.2027   29.09.2028
                                         Webserver
                                         Microsoft IIS   10                           En production                     09.01.2028   01.09.2029
                                                         5.4                          En fin de vie     10.06.2014      30.12.2019   30.12.2021
                                                         5                            En fin de vie     10.06.2014      30.12.2019   30.06.2024
                                         PHP
                                                         7                            En production     30.03.2020      30.03.2020   31.03.2028
                                                         8                            En production     15.02.2024      31.05.2030   31.05.2032
                                         OpenShift       4.14                         En production                     28.08.2026
                                                         4.1x                         En production                     31.12.2025   27.06.2027
                                                         19                           En production     01.01.2021      31.12.2029   31.12.2032
   Infrastructures




                                         Oracle                                       En homologation
                                                         23IA                                           01.04.2025      01.04.2032
                                         Database
                                         Server          12c                          Retiré                            31.07.2022
                                                         Release 1
                                         Ingres          11.2          Ingres         En fin de vie                     30.11.2025   31.05.2029
                                                                       Database
                                                                       Server
                                         DB2             IBM     DB2                  Retiré                            30.04.2023
                                                         Database
                                                         Server10.5
                                                         5.7           Database       Retiré                            31.10.2020   31.10.2023
                       Plateformes DB




                                                                       Server
                                                         8             Database       En fin de vie     01.01.2023      01.04.2025   01.04.2026
                                                                       Server
                                         MySQL
                                                         8.4           Database       En production     01.09.2024      30.04.2029   30.04.2032
                                                                       Server
                                                                       Database       En homologation
                                                         9                                              01.01.2025
                                                                       Server
                                                         2016                         Retiré                            13.07.2021   14.07.2026
                                                         2022                         En production     01.06.2024      11.01.2028   11.01.2033
                                         MS SQL Server
                                                         2017                         En fin de vie                     11.10.2022   12.10.2027
                                                         2019                         En fin de vie                     14.01.2024   08.01.2030
                                                         9                            Retiré                            11.11.2021
                                         PostgreSQL      10                           Retiré                            10.11.2022
                                                         11                           Retiré                            09.11.2023
```

Visuel de référence (page originale 37, y compris les couleurs et figures) :

![Page 37 — DSI-03.2-1608](assets/DSI-03.2-1608/page-037.png)

## Page 38 / 140

```text
Domaine    Bloc                                                                                                               Fin de
                                                                Edition /                        En production   Fin de
Technolo   foncti                    Technologie    Version                    État                                           support
                                                                Distribution                     dès le          support
gie        onnel                                                                                                              étendu
                                                    12                         En fin de vie                     14.11.2024
                                                    13                         En fin de vie     21.09.2020      13.11.2025   13.11.2025
                                                    14                         En production                     12.11.2026
                                                    15                         En production     01.01.2024      11.11.2027
                                                    16                         En production     01.08.2025      30.11.2028
                                                    5           Enterprise     Retiré                            30.11.2020
                                                    6           Enterprise     Retiré                            30.11.2020
                                     Redhat Linux   7           Enterprise     En fin de vie                     30.06.2024
                                                    8           Enterprise     En production                     31.05.2029   31.05.2032
                                                    9           Enterprise     En production                     31.05.2032   31.05.2035
                                     Solaris        10                         Retiré                            N/A          N/A
                                                    2012 R2                    Retiré                            10.10.2023

                                     Windows        2016                       En fin de vie                     12.01.2027
                                     Server                                    En production
             Plateformes OS




                                                    2019                                                         09.01.2029
                                                    2022                       En production                     14.10.2031
                                                    10                         Retiré                            15.10.2025   15.10.2026
                                     Windows        11                         En production     01.01.2025
                                                    12                         En homologation                   14.10.2031
                                                    13                         En production     01.01.2023      01.10.2025   N/A
                                                    (Ventura)
                                                    14                         En production
                                     MacOs                                                       01.01.2024      01.10.2026   N/A
                                                    (Sonoma)
                                                    15                         En homologation   01.01.2025      01.10.2027
                                                    (Sequoia)
                                     iOS            iOS 16                     En fin de vie     12.09.2022      01.09.2023
                                                    iOS 17                     En production     27.09.2023      01.09.2024
                                                    iOS 18                     En homologation   01.09.2024      01.09.2025
                                     MS Exchange
           ageri
           Mess




                                                    SE          On Premise     En production     31.08.2025      Pas connu    Pas connu
             e




                                     on premise

                                                    14100                      Retiré            01.10.2024

                                     Netscaler      26100                      Retiré            Suit la
                                                                                                 roadmap du
                                                                                                 fabriquant
             Technologies diverses




                                                    VELOS                      En production     Suit la         01.01.2029
                                     F5 Big IP      CX410                                        roadmap du
                                                                                                 fabriquant
                                     macOS - Jamf Version
                                                                               En production     01.10.2024
                                     Pro          Cloud
                                                    V2306                      Retiré            déc.23          01.05.2025
                                     Workspace      V24.10                     En production     01.07.2025      30.04.2027   30.04.2027
                                     One
                                                    Version
                                                                               En homologation   01.01.2027
                                                    CLOUD
                                     Cisco Secure   3.10.3.19
                                                                Cisco          En production
                                     Workload
```

Visuel de référence (page originale 38, y compris les couleurs et figures) :

![Page 38 — DSI-03.2-1608](assets/DSI-03.2-1608/page-038.png)

## Page 39 / 140

```text
Domaine    Bloc                                                                                                       Fin de
                                                        Edition /                        En production   Fin de
Technolo   foncti          Technologie     Version                     État                                           support
                                                        Distribution                     dès le          support
gie        onnel                                                                                                      étendu
                           (CSW) (ex-
                           Tetration)
                           Signature
                           électronique                                Retiré
                                         4.2.8                                           31.12.2019
                           / LocalSigner
                           + SuisseID
                           Signature                                   En production
                                           2                                             31.12.2022
                           électronique
                           Portail SSO
                           de la
                                           4.1.1                       En fin de vie     31.03.2021      31.12.2028
                           Confédératio
                           n
                                           Solution
                                           cloud, la
                                           version
                                           est
                                           indicative
                                           au niveau
                                           plateform
                           Secure                                      En production
                                           e, plus    Zscaler                            01.2023
                           Internet ZIA
                                           important
                                           e pour les
                                           clients
                                           ZCC
                                           (Windows,
                                           Mac,
                                           Linux)
                           Cortex XDR      4.0                         En production     30.11.2025
                           Anti-
                           malwares /      6.5                         En fin de vie
                                                                                         01.01.2012
                           IWSVA
                           PGP
                           Encryption
                           Suite- (anc.
                           Symantec        11.5.x                      En homologation   17.07.1905
                           Encryption
                           Desktop
                           client (PGP))
                           Symantec        10.5.1
                           Encryption      MP2HF1                      En fin de vie     16.07.1905      12.09.2025
                           Desktop         (Build
                           client (PGP)    1389)
                           Pétale WS       4.9.4                       En production     2013
                           RCEnt WS        3                           En fin de vie     2018            31.12.2027
                           RCEnt WS        4                           En production     31.01.2024
             Webservices




                           RCPers WS       5                           En fin de vie                     31.12.2024   31.12.2025
                                           6.0 - eVD-                  En fin de vie
                           RCPers WS                                                     2016            31.12.2024   01.01.2025
                                           0001-6-4
                                           6.0 - eVD-                  En production
                           RCPers WS                                                     01.05.2024
                                           0001-6-5
                           REGLIS WS       v1                          En production     12.06.2025
                           RCPers WS       Cdh v2                      En production     01.01.2020
```

Visuel de référence (page originale 39, y compris les couleurs et figures) :

![Page 39 — DSI-03.2-1608](assets/DSI-03.2-1608/page-039.png)

## Page 40 / 140

```text
Domaine    Bloc                                                                                                            Fin de
                                                             Edition /                        En production   Fin de
Technolo   foncti                Technologie     Version                    État                                           support
                                                             Distribution                     dès le          support
gie        onnel                                                                                                           étendu
                                 Ref-Inf WS /                               En production
                                                 v5.0
                                 ACV
                                 Ref-Inf WS /                               En production
                                                 v5.1
                                 ACV
                                 Ref-Inf WS /                               En fin de vie
                                                 v1.0                                                         31.12.2024   01.05.2025
                                 Communes
                                 Ref-Inf WS /                               En homologation
                                                 v2.0                                                         01.01.2027   31.12.2027
                                 Communes
                                 Ref-Inf WS /                               En homologation
                                                 v3.0                                         01.12.2025
                                 Communes
                                 Prefec WS       v5.1.1                     En production     2013            31.12.2030   31.12.2030
                                 Interface UPI   v1.0                       En fin de vie     2008
                                 Interface UPI   v2.0                       En production     01.01.2024
                                 SAP WS          v1.0                       En production
                                 SiTi WS         v1.0                       En production
                                 WS Post-      v1                           En production     01.01.2024
                                 finance -
                                 (checkoutflex
                                 )
                                 Agile                                      En production
                                                 6.15.2                                       16.01.2025      31.12.2028   31.12.2028
                                 Provisioning
                                                4.8.7-
                                 Analytics (ex-                             En production
                                                RELEASE /                                     01.05.2023      31.12.2026   31.12.2026
                                 CallTax)
                                                13
                                 AppDynamics     24.7.3-                    En production     2020
                                                 10102
                                                 Asterisk
                                                 11.15.0 -                  En production
                                 Asterisk                                                     01.06.2015
                                                 Elastix
                                                 2.5.0
                                 BitBucket       7.21.0                     En fin de vie
             Autres composants




                                                 9.4 LTS                    En production                     3.12.2026
                                 Callmanager     15.0.1.12                  En production     01.03.2025
                                 Admin           900-234
                                 Callmanager     14.0.1.13                  En production     01.11.2023      01.08.2026   01.08.2026
                                 ARC             900-155
                                 Callmanager     15.0.1.12                  En production     01.03.2025
                                 UCCE            900-234
                                 Chronobase                                 En fin de vie
                                 ConVerCe        24P1.A.0                   En fin de vie
                                 CUIC            12.6.1                     En production     15.11.2021      31.12.2026   31.12.2026
                                 Easyvista                                  En fin de vie
                                                 2018                                         2011            31.12.2024
                                 Discovery
                                 Easyvista                                  Retiré
                                                 Automne                                      31.05.2023
                                 Discovery
                                 Easyvista       Automne                    En production     31.10.2023
                                 Easyvista       FIXE2025                   En homologation   31.03.2026
```

Visuel de référence (page originale 40, y compris les couleurs et figures) :

![Page 40 — DSI-03.2-1608](assets/DSI-03.2-1608/page-040.png)

## Page 41 / 140

```text
Domaine    Bloc                                                                                                     Fin de
                                                  Edition /                            En production   Fin de
Technolo   foncti   Technologie      Version                      État                                              support
                                                  Distribution                         dès le          support
gie        onnel                                                                                                    étendu

                    Finesse          12.6.1                       En production        15.11.2021      31.12.2026   31.12.2026
                    Fusion           3.3                          En production        15.11.2021      31.12.2029   31.12.2029
                    Intelligent                                   En production
                                     15.2                                              01.12.2022      01.06.2026   01.06.2026
                    Recorder
                    IP Dect                                       En production
                                     12.0.13                                           01.03.2025
                    Gateway
                    IP IVR           12.6.1                       En production        15.11.2021      31.12.2026   31.12.2026
                                     14.1.4.30                    En fin de vie
                    Jabber                                                             13.03.2023      31.10.2026   31.12.2029
                                     7510 Mac
                                     14.1.4.57
                    Jabber           561                          En fin de vie        10.05.2023      31.10.2026   31.12.2029
                                     Windows
                    Jenkins          2.516.2                      En production        2025            30.06.2026   31.12.2026
                    PPMS
                    (Planisware      7.0.5.1                      En fin de vie        2022            31.03.2024   30.11.2024
                    enterprise)
                    ProjectVD
                    (Planisware      7.2.21                       En fin de vie        31.01.2025      25.12.2026
                    Orchestra)
                    SondageVD                                     En fin de vie
                                     IQ3                                               30.04.2025      25.12.2026
                    (SPHINX)
                    Statsweb                                      En fin de vie
                                     5.2.2                                             31.08.2025      25.12.2026
                    (MATOMO)
                    RECOS
                    Reception        1.8.2                        En production        23.09.2025
                    Desk
                    Nexus PRO        3.84                         En production        2025
                    Nexus            3.67.0-03                    En production        31.08.2024
                    PassaVD -        3.3.0                        En production        15.02.2024
                    Client
                    PassaVD -        4.0.2                        En production        20.02.2024
                    Console
                    PassaVD -        4.0.0                        En production        21.02.2024
                    Serveur
                    Prestakit        v22.03                       Retiré               01.04.2022
                    Prestakit        v22.09                       Retiré               30.09.2022
                    Prestakit        V23.03                       Retiré               01.05.2023
                    Prestakit        V23.09                       En fin de vie        02.11.2023
                    Prestakit        V24.03                       En fin de vie        09.07.2024
                    Prestakit        V25.09                       En homologation      30.09.2025
                    RCEnt
                    Evénements/      eVD-023                      En fin de vie                        31.12.2027
                    Annonces/No      v3.x
                    tifications
                    RCEnt
                    Evénements/      eVD-023                      En production        31.01.2024
                    Annonces/No      v4.x
                    tifications
```

Visuel de référence (page originale 41, y compris les couleurs et figures) :

![Page 41 — DSI-03.2-1608](assets/DSI-03.2-1608/page-041.png)

## Page 42 / 140

```text
Domaine    Bloc                                                                                                      Fin de
                                                      Edition /                         En production   Fin de
Technolo   foncti   Technologie         Version                      État                                            support
                                                      Distribution                      dès le          support
gie        onnel                                                                                                     étendu
                    RCEnt
                    Evénements/         eVD-024                      En fin de vie                      31.12.2027
                    Annonces/No         v3.x
                    tifications
                    RCEnt
                    Evénements/         eVD-024                      En production      31.01.2024
                    Annonces/No         v5.x
                    tifications
                                        eVD-001
                    RCPers              v5.x -
                    Evénements/         context:                     En fin de vie
                    Annonces/No         CivilEvent
                    tifications         .dispatche
                                        r.v5
                                        Evd-001
                    RCPers              v6.x -
                    Evénements/         context:                     En production
                    Annonces/No         civilEvent.
                    tifications         dispatcher
                                        .v6
                    Ref-Inf
                    Evénements/                                      En production
                                        v1.0
                    Annonces/No
                    tifications
                                        v2025.1.3
                    SonarQube                                        En production
                                        (110580)                                        2025
                    Developer
                                        (LTA)
                    Splunk              9.3.2                        En production      09.12.2024      24.07.2026
                    UCCE (Roger,                                     En production
                                        12.6.1                                          15.11.2021      31.12.2026   31.12.2026
                    PG, AWHDS)
                                        15.0.1.12                    En production
                    Unity                                                               01.03.2025
                                        900-43
                    Vidyo               22.2.1                       En fin de vie      01.01.2014      30.11.2021   30.11.2023
                    Webex               Cloud                        En production      01.03.2020
                    Control-M           9.0.20.20                    En fin de vie      01.03.2023      30.04.2024   23.07.2025
                                        0
                    PilOp               R11.0                        En production      20.05.2021
                    Varonis                                          En fin de vie
                                 8.6.22                                                 15.07.1905
                    DatAdvantage




                                                                                               En
                                                                                                                     Fin de
Domaine                                                         Edition /                      product Fin de
                          Technologie                 Version                  État                                  support
Technologie                                                     Distribution                   ion dès support
                                                                                                                     étendu
                                                                                               le
                          ActiveMQ                    5                        En production   2015
              Framework

              développe




                          ActiveMQ                    6                        En production   2020
                 s de




                          Angular                     4                        Retiré
                          Angular                     7                        Retiré
```

Visuel de référence (page originale 42, y compris les couleurs et figures) :

![Page 42 — DSI-03.2-1608](assets/DSI-03.2-1608/page-042.png)

## Page 43 / 140

```text
                                                                                               En
                                                                                                                   Fin de
Domaine                                                      Edition /                         product Fin de
                       Technologie               Version                    État                                   support
Technologie                                                  Distribution                      ion dès support
                                                                                                                   étendu
                                                                                               le
                       Angular                   8                          Retiré
                       Angular                   9                          Retiré

                                                                            En fin de vie              12.11.202
                       Angular                   12                                                                12.11.2022
                                                                                                       1
                                                                            Retiré                     02.06.202
                       Angular                   13                                                                04.05.2023
                                                                                                       2
                                                                            Retiré                     18.11.202
                       Angular                   14                                                                18.11.2023
                                                                                                       2
                                                                            En fin de vie              03.05.202
                       Angular                   15                                                                18.05.2024
                                                                                                       3
                                                                            En fin de vie              08.11.202
                       Angular                   16                                                                08.11.2024
                                                                                                       3
                                                                            En fin de vie              08.05.202
                       Angular                   17                                                                15.05.2025
                                                                                                       4
                                                                            En production              19.11.202
                       Angular                   18                                                                21.11.2025
                                                                                                       4
                                                                            En production              28.05.202
                       Angular                   19                                                                19.05.2026
                                                                                                       5
                                                                            En production              21.11.202
                       Angular                   20                                                                21.11.2026
                                                                                                       5
                       Apache POI                3                          Retiré
                       Apache POI                4                          En fin de vie
                       Apache POI                5                          En production
                       Atomikos                  4                          Retiré
                       Atomikos                  5                          En fin de vie
                       Atomikos                  6                          En production
                       Camel                     2                          Retiré
                       Camel                     3                          En production
                       CXF                       3                          En production
                       Hibernate                 4.x                        Retiré             2015
                       Hibernate                 5.x                        En fin de vie      2018
                       Hibernate                 6.x                        En production      2020
                       JBoss RichFaces           4                          Retiré

                                                                            Retiré                     31.12.201
                       Jetty                     7
                                                                                                       4
                                                                            Retiré                     31.12.201
                       Jetty                     8
                                                                                                       4
                       Jetty                     9                          Retiré                                 31.12.2026

                                                                            En fin de vie              01.01.202
                       Jetty                     10                                                                31.12.2026
                                                                                                       4
                                                                            En production              01.01.202
                       Jetty                     11                                                                31.12.2026
                                                                                                       4
                                                                            En production              31.12.202
                       Jetty                     12
                                                                                                       6
                       JSF                       2                          En production
```

Visuel de référence (page originale 43, y compris les couleurs et figures) :

![Page 43 — DSI-03.2-1608](assets/DSI-03.2-1608/page-043.png)

## Page 44 / 140

```text
                                                                                                                                        En
                                                                                                                                                              Fin de
               Domaine                                                                                Edition /                         product Fin de
                                                               Technologie                Version                    État                                     support
               Technologie                                                                            Distribution                      ion dès support
                                                                                                                                                              étendu
                                                                                                                                        le
                                                               Oracle Driver for JDK      11                         En fin de vie
                                                               Oracle Driver for JDK      12                         En production
                                                               Oracle Driver for JDK      19                         En production
                                                               Oracle Driver for JDK      21                         En fin de vie
                                                               Oracle Driver for JDK      23                         En production
                                                               PrimeFaces                 2                          Retiré
                                                               PrimeFaces                 13                         En production
                                                               Spring                     4.x                        En fin de vie 2016
                                                               Spring                     5.x                        En production 2020
                                                               Spring                     6.x                        En production 2023
                                                               Spring-Boot                1                          Retiré

                                                               Spring-Boot                2                          En fin de vie              23.05.2025
                                                               Spring-Boot                3                          En production              30.06.2026
                                                               SpringCloud                1                          Retiré
                                                               SpringCloud                2                          Retiré
                                                               SpringCloud                3                          En fin de vie
                                                               SpringCloud                4                          En production
                                                               TomcatEmbedded             8                          En fin de vie
                                                               TomcatEmbedded             9                          En production
                                                               TomcatEmbedded             10                         En production




           6.3 Versions et cycle de vie des technologies de l’environnement
              de travail numérique
                                                                                                Éditio
                           Bloc
                                                                                                n/                                              Fin de       Fin de support
                           foncti                     Technologie             Version                     Etat                 En PR dès le
                                                                                                Distrib                                        support           étendu
                           onnel
                                                                                                ution



                                                      Filemaker Pro           18                          En fin de vie                                      1.2025
Environnement de travail



                             Bureautique transverse




                                                      Filemaker Pro           19.x                        En fin de vie                                      2025
       numérique




                                                      Filemaker (le Pro est 20/2023                       En production
                                                      tombé avec cette
                                                      version)

                                                      Filemaker               21/2024                     En homologation
```

Visuel de référence (page originale 44, y compris les couleurs et figures) :

![Page 44 — DSI-03.2-1608](assets/DSI-03.2-1608/page-044.png)

## Page 45 / 140

```text
                  Firefox                 ESR 128                    En fin de vie        03.10.2024   16.09.2025   16.09.2025


                  Firefox                 ESR 140                    En homologation      sept.25      Q3 2026      Q3 2026
Navigateurs WEB




                  Safari                                             En production

                  Google Chrome           127.0.6533.8               En production
                                          9

                  Google Chrome_MAC 127.0.6533.8                     En production
                                    9
```

Visuel de référence (page originale 45, y compris les couleurs et figures) :

![Page 45 — DSI-03.2-1608](assets/DSI-03.2-1608/page-045.png)

## Page 46 / 140

#### 6.4 Fiches produits

##### 6.4.1 Microsoft Exchange

```text
Caractéristiques
 Nom du produit                                 Microsoft Exchange
 Acronyme du produit                            Exchange
 Synonyme(s) du nom du produit                  Messagerie M365, Outlook back‑end.
 Tags                                           Messagerie; calendrier; contacts; ActiveSync; SMTP; IMAP;
                                                Outlook, mail.
 Description                                    Plateforme de messagerie (e‑mail, calendriers, contacts,
                                                tâches) disponible on premise (Exchange Server)
 Références                                     Tous les collaborateurs qui ont un compte e-mail à l’ACV
 Version                                        Exchange Server (version supportée SE)
 Public cible                                   Tous les collaborateurs de l’ACV (messagerie, calendriers
                                                partagés, mobilité)
 Produits similaires                            Proton for Business, IceWarp, HCL Domino.
 Produits connexes                              Inclus : filtres anti‑spam Fortimail (selon licence),
                                                Fortisandbox,
                                                client Outlook, Webmail, Smartphones (via ActiveSync),
                                                Webex.
 Bénéfices, valeur                              •    Sécurité et fiabilité de la messagerie
                                                •    Productivité (calendriers/salles)
                                                •    Mobilité (ActiveSync)
                                                •    Réduction des spam
```

```text
Interopérabilité
 Composition                                    • Outlook
                                                • Webmail
                                                • API Happy Exchange
 Produits connexes                              Produit facultatif :
                                                 • Incamail
Classification
```

Visuel de référence (page originale 46, y compris les couleurs et figures) :

![Page 46 — DSI-03.2-1608](assets/DSI-03.2-1608/page-046.png)

## Page 47 / 140

```text
RSI Porteur                                  Christophe Berney
Fonction/Arborescence                        1. Collaboration & productivité
fonctionnelle                                    • Messagerie : boîtes aux lettres, dossiers, règles côté
                                                    serveur, alias, délégation, listes de distribution.
                                                 • Calendriers : calendriers partagés,
                                                    disponibilité/Free-Busy, salles & ressources,
                                                    planification de réunions.
                                                 • Contacts & Carnets d’adresses : contacts personnels,
                                                    GAL (Global Address List), contacts partagés
                                                 • Tâches & Notes : tâches, suivis, catégories.
                                                 • Clients: Outlook (Windows/Mac/mobile), Outlook on
                                                    the Web (OWA), ActiveSync (mobile).
                                             2) Flux de messagerie
                                                 • Connecteurs & routage : connecteurs
                                                    entrants/sortants, relais SMTP, domaines.
                                                 • Règles de transport : mentions légales, redirections,
                                                    classification.
                                                 • Sécurité anti-spam/anti-malware : filtres intégrés,
                                                    pièces jointes en quarantaine.
                                             3) Sécurité & conformité
                                                 • Gouvernance du cycle de vie
                                                 • Audit : journaux d’audit utilisateur/admin
                                                 • Contrôles d’accès
                                             4) Administration & exploitation
Canal d’acquisition                          Automatiquement mis à disposition lors de l’installation
                                             d’Outlook sur un poste de travail, utilisation du Webmail, ainsi
                                             que la configuration d’un smartphone avec ActiveSync.
Type                                         Sur étagère.
Niveau de gamme                              N/A
```

Conditions

```text
Obtention du produit                         Prérequis : Compte ACV
Utilisation (CGUP)                           L’interopérabilité via des applications métiers est à effectuer
                                             au travers de l’API façade Happy Exchange.
Service                                      Accompagnement : guides d’usage Outlook, sensibilisation au
                                             phishing
                                             Support et maintenance : Help Desk
```

Documentation

## Page 48 / 140

```text
Plaquette du produit                        Aucune
Documentation                               Installation de la messagerie sur smartphones
                                            Messagerie d'entreprise : Intranet de l'Etat de Vaud
```

Liens PDF (annotations de la page) :

- https://intranet.etat-de-vaud.ch/themes/informatique-telephonie/catalogue-des-prestations-dgnsi/prestation/?tx_vdfrontend_recorddetail%5Brecord%5D=11&cHash=f0b06dcf42436fdbb1b6df0402bc64c8

## Page 49 / 140

##### 6.4.2 API Exchange – Happy Exchange

```text
Caractéristiques
 Code produit
 Nom du produit                                 Happy Exchange
 Acronyme du produit                            API Exchange
 Synonyme(s) du nom du produit                  N/A
 Tags                                           Exchange, API façade, EWS
 Description                                    Happy Exchange est l’API façade pour Exchange. Il fait appel
                                                à l’API natif d’Exchange EWS.
                                                Happy Exchange doit être utilisé par les applications pour
                                                interagir avec Exchange. Elles ne doivent pas appeler
                                                directement EWS.
 Références                                     N/A
 Public cible                                   Entités amenées à créer des solutions, produits et applications
                                                devant faire appel à Exchange.
 Produits similaires                            N/A
 Produits comparables                           N/A
 Bénéfices, valeur                              Utiliser le standard d’appel à Exchange.
 Engagements                                    N/A
```

```text
Interopérabilité
 Composition                                    N/A77
 Produits connexes                              Infrastructure Microsoft Exchange.
```

```text
Classification
 RSI Porteur                                     Christophe Berney
 Fonction/Arborescence                           N/A
 fonctionnelle
```

Visuel de référence (page originale 49, y compris les couleurs et figures) :

![Page 49 — DSI-03.2-1608](assets/DSI-03.2-1608/page-049.png)

## Page 50 / 140

```text
Canal d’acquisition                           N/A
Type                                          Générique
Niveau de gamme                               Unique
```

```text
Conditions
Obtention du produit                         N/A
Mise en œuvre                                API disponible sur appel.
Utilisation (CGUP)                           Respecter la définition de l’API.
Service                                      N/A
```

```text
Documentation
Évolutions à 3 ans                           Aucune évolution prévue.
Plaquette du produit                         N/A
Documentation                                HappyExchange Swagger-docs.json
                                             HappyExchange API v1.1.0.postman_collection.json
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/e9619e9c-f8c7-458f-b2f2-527dbc0aa78a
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/67dc7513-d85c-43cb-b302-f1aa361107f4

## Page 51 / 140

##### 6.4.3 Conservation Probatoire

```text
Famille de produits/solutions                Prestations mutualisées
```

```text
Type de produit/solution                     Produit métier transverse
Macro-prestation                             Contenu d'entreprise
Fiche prestation                             MUT007 - Conservation probatoire
                                             Voir fiche prestation
Code produit/solution                        SOL-9B829C395F335784
```

```text
Produit/solution                             Conservation Probatoire
Acronyme du produit/de la                    SCP (Système de Conservation Probatoire)
solution
Synonyme(s) du nom du produit
CI Mega                                      Conservation Probatoire
```

```text
Produit(s)/solution(s)                       Non
comparable(s)
Produit(s)/solution(s) similaire(s)          De nombreuses solutions de SAE (Système d’Archivage
                                             Electronique) existent ,certaines étant des produits
                                             indépendants, d’autres étant des modules de solutions
                                             majeures, types SAP. On ne peut pas les lister toutes dans le
                                             cadre de cette fiche produit.
                                             Si une entité bénéficiaire demande l’un de ces produits, lui
                                             indiquer que :
                                                 • Cette solution similaire n’est pas dans le catalogue
                                                    des produits
                                                 • Le produit SPARK Archives a le même périmètre
                                                    fonctionnel. Il a fait l’objet d’une analyse de
                                                    sécurité, de protection et d’intégration dans le SI
                                                    ACV. Son obsolescence technologique est anticipée.
                                                    Dans ce contexte, c’est le produit SPARK Archives qui
                                                    a été retenu dans le catalogue des produits.
```

Liens PDF (annotations de la page) :

- https://intranet.etat-de-vaud.ch/themes/informatique-telephonie/catalogue-des-prestations-dgnsi/prestation/?tx_vdfrontend_recorddetail%5Brecord%5D=22&cHash=3491f73e0a65c3907bc415f9d1907c4b

Visuel de référence (page originale 51, y compris les couleurs et figures) :

![Page 51 — DSI-03.2-1608](assets/DSI-03.2-1608/page-051.png)

## Page 52 / 140

Le produit SPARK Archives est donc proposé comme réponse à
la demande de l’entité bénéficiaire.

```text
Description                                 Le Système de Conservation Probatoire (SCP) permet de
                                            conserver les archives temporaires des entités bénéficiaires
                                            pendant leur durée d’utilité administrative et légale. Au-delà
                                            de cette période, et après validation par l’entité bénéficiaire
                                            et le service des Archives Cantonales Vaudoises (ACV), le futur
                                            module du traitement du sort final permettra soit d’éliminer
                                            les documents et leurs métadonnées liés aux dossiers
                                            d’affaire, soit de les verser au futur Système d’Archivage
                                            Historique (SAH).
                                            L’objectif du Système de Conservation Probatoire est
                                            d’assurer la conservation pérenne et la légalité à long terme
                                            des documents en conformité avec les normes internationales
                                            ISO 15789 sur le Record Management et ISO 14641-1 sur les
                                            systèmes à valeur probatoire (NF Z42-013) ainsi qu’avec les
                                            normes Suisses, notamment la LArch (Archivage des
                                            documents des autorités).
```

- La pérennité et l’intégrité des données sont assurées
par :
o Le stockage sur des baies HCP avec réplication
des données sur trois serveurs dont un est
éloigné de plus de 20 km et offrant par ailleurs
plusieurs mécanismes de protection des
données (auto-correction, modification ou
suppression impossible, chiffrement, etc.)
o La génération d’une preuve de dépôt avec
horodatage, calcul d’empreinte et signature
électronique permettant de prouver que le
document n’a été ni altéré ni modifié
o La conversion des fichiers bureautiques aux
formats de préservation à long terme,
notamment le format PDF/A1 dans un premier
temps puis à terme PDF/A2u, ainsi que JPEG
2000 pour les images
o Le chaînage des fichiers log permettant de
prouver que les données n’ont pas été altérées
ou modifiés via un accès direct au système.
- La sécurité est assurée par :
o Les accès aux données afin de s’assurer que les
données de chaque entité bénéficiaire ne sont
accessibles qu’aux seuls préposés aux archives
de l’entité bénéficiaire.
o Sécurisation physique et logicielle des
systèmes renforcées à plusieurs niveaux

## Page 53 / 140

```text
                                                        •
                                                        La traçabilité de toutes les actions de dépôt, de
                                                        consultation ou de suppression permet un audit
                                                        indépendant.
                                               Le Système de Conservation Probatoire gère le cycle de vie des
                                               documents selon un référentiel de conservation défini par
                                               l’entité bénéficiaire avec validation archivistique avec les
                                               Archives Cantonales Vaudoises. Ce référentiel de conservation
                                               défini dans le logiciel ArchiClass puis importé dans le SCP
                                               contient un plan de classement ainsi que des métadonnées,
                                               notamment des règles de conservation définies pour chaque
                                               rubrique du plan de classement.
Composition                                    Le produit de Conservation Probatoire comprend les éléments
                                               suivants :
                                                    • SPARK     Archives :    SAE     (Système  d’Archivage
                                                      Electronique) de la société SPARK. Fournit les
                                                      fonctionnalités de stockage, de recherche, d’audit,
                                                      etc.
                                                  • AmexHub : composant technique permettant de
                                                      transférer les documents des GED vers SPARK (société
                                                      Amexio)
                                                  • HCP (Hitachi Content Platform) : composant assurant
                                                      un stockage sécurisé à long terme avec notamment des
                                                      baies de stockage répartis sur 3 différents sites (2 à
                                                      Lausanne, 1 à Berne)
Audience                                       Toutes les entités bénéficiaires de l’Etat
Bénéfices                                    Bénéfices pour les entités bénéficiaires :
                                                 • Conservation pérenne des documents
                                                 • Garantie de l'intégrité des documents
                                                 • Respect des exigences légales et réglementaires
                                                 • Preuve de conformité en cas de contrôle ou de litige
                                                 • Réduction des risques juridiques
                                                 • Traçabilité des accès et actions
                                                 • Gestion des durées de conservation
                                                 • Sécurisation contre la perte, l’altération ou la
                                                    suppression
                                                 • Horodatage et scellement des documents
                                                 • Facilitation de l’audit et de la restitution
                                                 • Accès maîtrisé selon les habilitations
                                                 • Support à la gouvernance documentaire
Références                                   Liste des entités bénéficiaires utilisant la Conservation
                                             Probatoire :
                                                 • Archives Cantonales Vaudoises
Plaquette      du      produit/de         la Présentation de SPARK Archives par l’éditeur
solution
```

Liens PDF (annotations de la page) :

- https://www.spark-archives.com/fr/nos-expertises/editeur-de-logiciel-darchivage/archivage-electronique/

## Page 54 / 140

```text
Architecture fonctionnelle                   Pour le diagramme de capacité, voir « Archives Cantonales »
applicative                                  dans : cartomega.etat-de-vaud.ch/acv/ (pas de lien direct)
```

```text
Évolutions prévues à 1-3 ans                 La future mise en place de l’application de gestion du Sort
                                             Final va permettre soit d’éliminer les documents dont la durée
                                             d’utilité est échue, après validation humaine, ou de les verser
                                             en totalité ou en partie dans le futur Système d’Archivage
                                             Historique des Archives Cantonales Vaudoises
```

```text
CGUP (conditions générales                   Cas d’usage standard :
d’utilisation du produit)
                                             La Conservation Probatoire autorise le dépôt pour les
                                             opérations documentaires suivantes :
                                                1) Clôture d’un dossier d’affaire
                                                2) Document abouti : version majeure d’un document
                                                3) Mise à jour des métadonnées d’un dossier d’affaire
                                             Ces termes précis correspondent aux notions archivistiques et
                                             de gouvernance documentaire portées par les Archives
                                             Cantonales Vaudoises.
                                             Le cas d’usage standard s’inscrit dans le cadre d’une
                                             application métier connectée à une GED de type « Produit
                                             GED ». Les utilisateurs de l’application métier effectuent les
                                             trois opérations mentionnées ci-dessus. Les dossiers et
                                             documents sont ensuite déposés dans la Conservation
                                             Probatoire par la GED.
                                             Est également possible le cas d’une GED qui n’est pas
                                             connectée qui n’est pas de type « Produit GED » mais qui
                                             répond aux exigences de la gouvernance documentaire.
                                             Dans ce cas, la GED en question peut mettre en place une
                                             couche technique d’échange (selon spécifications fournies par
                                             la DGNSI) avec la Conservation Probatoire afin d’effectuer les
                                             dépôts de dossiers d’affaire et de documents ainsi que les
                                             mises à jour de dossiers d’affaire.
                                             Des préposés aux archives de chaque entité bénéficiaire
                                             peuvent en parallèle consulter les dossiers et documents
                                             déposés en Conservation Probatoire via un accès direct à
                                             l’application web SPARK Archives disponible via IAM.
                                             Hors périmètre d’utilisation :
                                             Ne sont pas prises en compte pour le moment :
                                                • Traitement du sort final : l’élimination ou le
                                                    versement aux archives des documents dont la
                                                    période de rétention est échue
                                             Conditions d’usage du produit :
                                             L’entité bénéficiaire doit être engagée dans une démarche
                                             archivistique, notamment la production d’un référentiel
```

Liens PDF (annotations de la page) :

- https://cartomega.etat-de-vaud.ch/acv/

## Page 55 / 140

```text
                                              documentaire (plan de classement et ses métadonnées) validé
                                              par les Archives Cantonales Vaudoises.
                                              Modalités de vérification :
                                              Le référentiel documentaire (plan de classement) produit par
                                              l’entité bénéficiaire doit être validé par les Archives
                                              Cantonales Vaudoises avant toute mise en œuvre.
                                              Limitation du produit vs le produit du marché :
                                              La DGNSI n’a pas enrichi la solution SPARK Archives utilisée
                                              pour la Conservation Probatoire. La seule modification a
                                              consisté en une adaptation des termes afin de les rendre
                                              compatibles avec la terminologie archivistique de l’Etat.
                                              La DGNSI n’a pas déployé le module de traitement du sort final
                                              qui permet l’élimination ou le versement aux archives des
                                              dossiers d’affaires et documents dont la durée de rétention
                                              est échue. Un projet spécifique est en cours à ce sujet.
Prérequis                                     Disposer d’un référentiel documentaire validé par les Archives
                                              Cantonales Vaudoises, ou en cours de validation
                                              L’application métier devra mettre en place 4 exigences
                                              principales pour être compatible avec la gouvernance
                                              documentaire :
                                                  1) Disposer de la fonctionnalité de la clôture d’un
                                                     dossier d’affaire
                                                  2) Aboutir un document
                                                  3) Implémenter la fonctionnalité de mise à jour d’un
                                                     dossier d’affaire (exemple : modifier une méta-
                                                     donnée, déplacer le dossier dans une autre
                                                     rubrique,…)
                                                  4) Accéder à un référentiel sectoriel permettant
                                                     d’affecter un agent (tiers) à une affaire.
Prestations et produits liés                  Obligatoire(s) :
                                                  • ArchiClass : logiciel de gestion de référentiels
                                                     documentaires (plan de classement).
                                                  • Une des deux solutions suivantes :
                                                         o Une application de Gestion des Affaires :
                                                              permet de gérer les dossiers d’affaires d’une
                                                              manière compatible aux exigences
                                                              archivistiques de l’Etat.
                                                         o Une GED qui n’est pas du type « Produit GED »
                                                              mais qui peut effectuer des dépôts en
                                                              Conservation Probatoire (nécessite un
                                                              développement spécifique dans cette GED)
                                              Facultatif(s) :
Prestations connexes
```

## Page 56 / 140

```text
Engagements                                   Mise à disposition du produit, accompagnement pour la mise
                                              en service (Configuration), maintenance du produit
                                              RTO : 48h (Recovery Time Objective : Objectif accordé entre
                                              les parties prenantes de la durée de restauration d’un actif
                                              informatique      (application,   système  d’infrastructure,
                                              composant, …), dans un mode potentiellement dégradé, à
                                              partir du moment où l’on décide d’activer les solutions de
                                              continuité à la suite d’un incident)
                                              RPO : 24h (Recovery Point Objective : Correspond à la perte
                                              maximum de données admise, exprimée en durée, à partir du
                                              moment de l’incident, et permettant de respecter le RTO)
Marche à suivre                               Le RSI, le chef de projet et éventuellement le GA métier sont
                                              les points d’entrée car la mise en place de la Conservation
                                              Probatoire nécessite tout un travail de préparation de mise en
                                              place.
Livraison                                     Dans le cas standard où le métier dispose d’une application
                                              métier fonctionnelle associée à une GED de type « Produit
                                              GED », la mise en place de la Conservation Probatoire
                                              nécessite uniquement des actions de configuration et de
                                              vérification :
                                                  • Chargement d’une version validée du plan de
                                                      classement dans SPARK Archives
                                                  • Création de l’entité dans SPARK Archives
                                                  • Configuration des accès utilisateurs pour les préposés
                                                      aux archives de l’entité dans SPARK Archives
                                                  • Mise en place des flux de données spécifiques à
                                                      l’entité dans le module de transfert AmexHub
                                              Ces étapes ne nécessitent pas de développement spécifique
                                              mais nécessitent une validation dans un environnement hors-
                                              production afin de s’assurer que tout est correctement
                                              paramétré.
                                              Durée : effort réparti sur 5 jours/homme
                                              Dans le cas où le métier utiliserait une GED qui n’est pas de
                                              type « Produit GED », alors il faudrait envisager des
                                              développements spécifiques. L’estimation de temps doit faire
                                              partie des livrables du projet.
Procédure de mise en œuvre                    La mise en œuvre de la solution nécessite une procédure
                                              spécifique qui inclut une première analyse ainsi que des
                                              actions de configuration dans le SCP.
                                              https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/zYCMd
```

```text
Documentation complémentaire                  Informations relatives à la LArch et ses directives :
                                              LARCH : Loi sur l'archivage
                                              RLARCH : Règlement d'application de la loi sur l'archivage
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/zYCMd
- https://prestations.vd.ch/pub/blv-publication/actes/consolide/432.11?id=f09bdf70-5553-4116-b2df-82226faac73a
- https://prestations.vd.ch/pub/blv-publication/actes/consolide/432.11.1?id=6a67c756-74fa-4a85-8618-51d0f829c062

## Page 57 / 140

Directive DRUIDE sur l'archivage (version détaillée)
Directive DRUIDE sur l'archivage (version courte)
Gouvernance documentaire : le manuel du RM et annexes (tous
les liens)
Pour les prestataires externes, ces éléments peuvent être
fournis sur simple demande à l’architecte ou lors de
l’élaboration de la solution.

Liens PDF (annotations de la page) :

- https://intranet.etat-de-vaud.ch/fileadmin/user_upload/intranet/directives_procedures/cyberdruide/fichier_pdf/Usages551versionlongue.pdf
- https://intranet.etat-de-vaud.ch/fileadmin/user_upload/intranet/directives_procedures/cyberdruide/fichier_pdf/Usages551versioncourte.pdf
- https://intranet.etat-de-vaud.ch/themes/metiers/archives-cantonales/gouvernance-documentaire/

## Page 58 / 140

##### 6.4.4 Éditique

```text
Caractéristiques
Code produit
Nom du produit                              Éditique
Acronyme du produit                         CCM
Synonyme(s) du nom du produit               Exstream
Tags                                        Composition de documents, production de documents
Description                                 L’Éditique, c'est la production dynamique de documents à
                                            partir de données électroniques et de modèles développés
                                            avec un logiciel ad ’hoc dans un processus de production
                                            industrialisé. Editique assure la distribution et la traçabilité
                                            des documents produits. La plateforme éditique permet de
                                            gérer un référentiel de modèles de documents. La plateforme
                                            est constituée de 2 principaux composants :
                                                - Le moteur de composition de document fusion entre
                                                    flux de données, fonds de page et modèles pour
                                                    générer en sortie des documents au formats PDF et
                                                    AFP, PCL, …
                                                - Le moteur de post production pour le regroupement
                                                    des documents selon des critères définis par le métier
                                                    avec les métadonnées permettant la mise sous pli
                                                    automatisée et la gestion des annexes
                                            Les composants de la plateforme transverse éditique mettent
                                            en œuvre à l’Etat de Vaud, 4 fonctionnalités majeures :
                                             Traitement à la demande (ou mode direct)
                                                 •  Le but étant de générer un document destiné à une
                                                    impression décentralisée ou pour une utilisation
                                                    numérique.
                                                 1) Traitement de masse (mode batch)
                                                 • Le but étant de générer des lots de documents à
                                                    destination de l’impression centralisée au centre
                                                    d’impression en masse à la DAL.
                                                 2) Traitement des documents pour les prestations en ligne
                                                    du portail de la cyberadministration (mode direct
                                                    uniquement)
```

Visuel de référence (page originale 58, y compris les couleurs et figures) :

![Page 58 — DSI-03.2-1608](assets/DSI-03.2-1608/page-058.png)

## Page 59 / 140

```text
                                                    •  Le but étant de générer des documents à utilisation
                                                       numérique dans les guichets électroniques de la
                                                       cyberadministration.
                                                    3) Traitement des documents numériques à destination du
                                                       stockage long terme dans un système dédié.
Références                                     Nombreuses.
Public cible                                   Entités bénéficiaires
Produits similaires                            De nombreuses solutions de CCM (Customer Communication
                                               Management) existent, certaines étant des produits
                                               indépendants, d’autres étant des modules de solutions
                                               métiers. On ne peut pas les lister toutes dans le cadre de cette
                                               fiche produit.
                                               Si une entité bénéficiaire demande l’un de ces produits, lui
                                               indiquer que :
                                                   • Cette solution similaire n’est pas dans le catalogue
                                                      des produits
                                                   • Le produit éditique similaire a le même périmètre
                                                      fonctionnel. Il a fait l’objet d’une analyse de sécurité,
                                                      de protection et d’intégration dans le SI ACV. Son
                                                      obsolescence technologique est anticipée. Dans ce
                                                      contexte, c’est le produit éditique
                                                      Streamserve/Exstream qui a été retenu dans le
                                                      catalogue des produits.
                                               Le produit éditique Streamserve/Exstream est donc proposé
                                               comme réponse à la demande de l’entité bénéficiaire.
Produits comparables                           N/A
Bénéfices, valeur                              Bénéfices pour l’entité bénéficiaire :
                                                  - Génération des documents métiers automatisée
                                                  - Gestion des modèles de document centralisée et
                                                      sécurisée
                                                  - Expertise du domaine CCM pour accompagner les
                                                      projets dans l’intégration et la réalisation des
                                                      documents
                                                  - Accompagnement pour élaborer les maquettes de
                                                      document en conformité avec la charte graphique de
                                                      l’Etat de Vaud et les contraintes techniques et
                                                      postales.
                                                  - Performance de traitement de masse
                                                  - Performance de génération de document à la demande
                                                      pour la cyberadministration
                                                  - Intégration native avec ERP majeur du marché : SAP
                                                  - Processus de déploiements standard : intégration,
                                                      validation, production
                                                  - Processus de test de non-régression complet
                                                  - Un référentiel de test anonymisé le plus exhaustif des
                                                      variantes des documents métiers
```

## Page 60 / 140

```text
 Engagements                                       -    Mise à disposition d’une instanciation du produit
                                                        EDITIQUE (environnement ; IN, VA et PR) configurée
                                                        selon les besoins métier du service
                                                   -    Évolution et maintenance des modèles éditique d’un
                                                        point de vue technique.
                                                   -    Mise en place et suivi d’une roadmap du produit
                                                        EDITIQUE et de ses composants
                                                   -    RTO éditique : 24h
```

```text
Interopérabilité
 Composition                                  Il existe trois instances en production :
                                                   1. Instance transverse métier : mode direct (traitement à
                                                      la demande) et batch
                                                        La version Streamserve V16.6.4 est dédiée à la
                                                        production des documents des applicatifs métiers et se
                                                        trouve connectée pour un métier sur SAP ECC
                                                   2. Instance dédiée SAP 4/HANA : mode direct et batch
                                                        La version Document Presentment est connectée
                                                        uniquement avec SAP S4HANA (traitement à la
                                                        demande et batch)
                                                   3. Instance dédiée à la cyberadministration
                                                        Une instance de Streamserve V16.6.4 est dédiée à la
                                                        Cyberadministration pour uniquement du traitement à
                                                        la demande.
 Produits connexes                            Obligatoire(s) :
                                              L’application appelante doit être en mesure d’utiliser
                                              ESB/ESGATE
                                              Facultatif(s) :
                                              Acquisition - Documents papier
                                              Conservation probatoire et archivage historique
                                              Folders : Archivage des document éditique (Produit RSD)
```

```text
Classification
 RSI Porteur                                   Christophe Berney
 Fonction/Arborescence                         N/A
 fonctionnelle
 Canal d’acquisition                           Veuillez contacter votre Gestionnaire de la Relation Métier
                                               (GRM) ou votre Responsable de Système d’Information (RSI)
                                               pour une présentation produit pouvant déboucher sur une
                                               demande d’offre.
```

## Page 61 / 140

```text
Type                                          Générique
Niveau de gamme                               Haut de gamme
```

```text
Conditions
Obtention du produit                         Doit être fourni :
                                                 - Maquette du modèle
                                                 - Spécification du modèle
                                                 - Flux XML
Mise en œuvre                                Délai de mise à disposition : variable selon le nombre de
                                             modèles nécessaire, habituellement constaté : 3 semaines
Utilisation (CGUP)                           Cas d’usage standard :
                                                - Besoin de générer un document numérique, PDF par
                                                    exemple.
                                                - Besoin de générer des documents en masse pour une
                                                    impression au CED (Centre d’édition)
                                                - Besoin de générer un document numérique pour un
                                                    guichet électronique et/ou stockage numérique ou
                                                    archivage.
                                                - Besoin pour un applicatif métier de générer des
                                                    documents à partir de modèles (non bureautique)
                                                - Besoin d’imprimer des documents en masse (mise au
                                                    norme technique spécifique d’impression au CED) mais
                                                    qui sont générés par d’autres produits.
                                                - Besoin d’imprimer des documents en masse pour du
                                                    publipostage de gros volume avec adjonction
                                                    d’annexes.
                                             Hors périmètre d’utilisation :
                                             Aujourd’hui, la plateforme éditique ne propose pas de
                                             fonctionnalité d’édition interactive.
                                             Cette plateforme ne doit pas être utilisée en vue de la
                                             conversion de format.
                                             Les fichiers bureautiques ne sont pas acceptés en entrée.
                                             Les formats de sortie des documents ne peuvent être que : A3,
                                             A4 et A5.
                                             Les documents de type publication ne sont pas dans le
                                             périmètre éditique.
                                             Conditions d’usage du produit :
                                             Un applicatif métier se connecte aux services éditique (API
                                             Editique) via un ESB pour transmettre le flux de donnée au
                                             format XML en entrée de la plateforme gérant le modèle de
                                             document approprié.
                                             Pour certaine application propriétaire majeure du marché
                                             (exemple SAP), des connecteurs certifiés peuvent être mis en
```

## Page 62 / 140

```text
                                             œuvre pour utiliser les fonctionnalités de la plateforme
                                             éditique.
                                             Modalités de vérification :
                                             Les services éditique procèdent à plusieurs contrôles de
                                             conformité des flux de donnée (structure xml conforme,
                                             balises obligatoires, norme de jeu de caractères utilisés, …).
                                             Dans le cas de traitement en masse en mode batch, les chaines
                                             d’orchestration des phases de composition et de
                                             postproduction développés sur mesure, contrôlent des
                                             informations d’intégrité, de conformité technique en vue
                                             d’impression et mise sous pli ainsi que la complétude des
                                             traitements.
                                             Limitation du produit vs le produit du marché :
                                             Une API nommée les « services éditique » a été créée en
                                             entrée de la plateforme afin de mener des contrôles de
                                             conformité, mais aussi de préparer les flux de données pour
                                             optimiser les traitements par la plateforme. (service
                                             d’agrégation XML notamment).
                                             L’usage du canal de sortie mail n’est pas mis en œuvre à ce
                                             jour.
Service                                          - Accompagnement à la mise en œuvre
                                                 - Support et maintenance
```

```text
Documentation
Évolutions à 3 ans                           N/A
Plaquette du produit                         EDITIQUE - Plaquette du produit.pptx
Documentation                                Architecture fonctionnelle :
                                             Streamserve_DARCHE_1.0.doc
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/6ef6a43b-72dc-4e41-9fd7-c4df94e924ae
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/9e2f716b-fbaa-40b5-a9e0-2b73b8f3a59c

## Page 63 / 140

##### 6.4.5 Plateforme Emailing

```text
Caractéristiques
Nom du produit                                 Plateforme Emailing
Acronyme du produit                            N/A
Synonyme(s) du nom du produit                  Oempro
Tags                                           Emailing, Newsletter, Marketing Automation
Description                                    Plateforme d’email marketing et d’automatisation on-premise
                                               éditée par Octeth. Elle couvre la gestion des listes d’abonnés,
                                               la conception, l’envoi planifié de campagnes et les statistiques
                                               de celles-ci.
Références                                     Services de l’État :
                                                   • BIC
                                                   • Bureau de l’égalité (BEFH) Communication
                                                   • DAL Communication
                                                   • DCIRH Marchés publics
                                                   • DEF
                                                   • DEIS
                                                   • DGAIC
                                                   • DGE
                                                   • DGNSI
                                                   • DGS DSAS
                                                   • DGTL
                                                   • DSAS
                                                   • DGEJ
Version                                        4.7.0
Public cible                                   Services communication, équipes marketing de toutes les
                                               entités bénéficiaires
Produits similaires                            MailChimp
                                               Newsletter Infomaniak
                                               Odoo
Produits comparables                           N/A
Produits connexes                              N/A
Bénéfices, valeur                              Souveraineté & conformité
```

Visuel de référence (page originale 63, y compris les couleurs et figures) :

![Page 63 — DSI-03.2-1608](assets/DSI-03.2-1608/page-063.png)

## Page 64 / 140

Hébergement on-premise : contrôle total des données,
conformité RGPD, traçabilité des consentements et des envois.
Productivité
Modèles réutilisables, automations (welcome, relances), auto-
resend et A/B testing pour apprendre vite et itérer.
Ciblage pertinent & expérience utilisateur (profil)
Meilleure satisfaction des destinataires.

```text
Classification
 RSI Porteur                                  Marie-Pascale Gazeau
 Fonction/Arborescence                        Campagnes & contenu : éditeur de campagne, support de
 fonctionnelle                                canevas, pièces jointes/médias, personnalisation, Envoi par e-
                                              mail ou SMS, suivi d’ouvertures des liens envoyés par e-mail,
                                              gestion de campagnes
                                              A/B testing & relances : tests multi-variantes (sujet, contenu,
                                              timing), auto-resend pour les personnes qui n’ont pas lu le
                                              message avec délai configurable.
                                              Segmentation       &    ciblage    :   segmentation           selon
                                              attributs/activités, envoi simultané multi-campagnes.
                                              Analytics & événements : rapports              statistiques    des
                                              campagnes (email/SMS, audience).
 Canal d’acquisition                          Contacter le RSI ou le GA
 Type                                         Sur étagère
 Niveau de gamme                              N/A
```

```text
 Conditions
 Obtention du produit                         Prérequis
 Mise en œuvre                                La mise en place d’une nouvelle newsletter est estimée à 5
                                              jours dès l’acceptation de l’offre et la communication des
                                              entrants nécessaires
                                              Ouverture d’un espace sur l’application d’emailing
                                              Mise à disposition des gabarits existants (mise en page) de
                                              courriels
                                              Importation d’une liste de courriels
                                              Mise en place d’un formulaire d’inscription sur un site
 Utilisation (CGUP)                           La version actuelle de l’outil est aujourd’hui obsolète car il
                                              utilise des technologies qui ne sont plus supportées ni en terme
```

## Page 65 / 140

```text
                                            fonctionnel ni en terme sécuritaire. Une mise à jour est prévue
                                            courant 2026.
Service                                     La DGNSI met en place l’outil d’emailing et l’accompagnement
                                            des services bénéficiaires est sous la responsabilité du BIC
```

Documentation

```text
Plaquette du produit                        N/A
Documentation                               https://intranet.etat-de-
                                            vaud.ch/themes/communication/lettre-dinformation/
                                            Plateforme Emailing - Oempro - Manuel utilisateur ACV.pptx
```

Liens PDF (annotations de la page) :

- https://intranet.etat-de-vaud.ch/themes/communication/lettre-dinformation/
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/4c6d0d32-6db8-487d-b86a-c80322dd0e2f

## Page 66 / 140

##### 6.4.6 IAM ACV

```text
Famille de produits/solutions                 Prestations mutualisées
```

```text
Type de produit/solution                      Produit transverse
Macro-prestation                              Sécurité
Fiche prestation
Code produit/solution
```

```text
Produit/solution                              IAM ACV
Acronyme du produit/de la                     Gestion des Identités et des Accès
solution
Synonyme(s) du nom du produit                 IAM, Plateforme IAM
CI Mega                                       IAM
```

```text
Produit(s)/solution(s)                        Non
comparable(s)
Équivalence du marché                         Il existe des produits similaires sur le marché, mais
                                              l’intégration avec des solutions d’authentification non géré par
                                              la DGNSI est proscrit selon la directive « 05.2 Directive Gestion
                                              des Identités et des Accès_SX3119.docx » :
                                              https://portail.etat-de-
                                              vaud.ch/ecm/app6/wcservice/api/node/content/workspace/S
                                              pacesStore/0d8724e3-d6ef-49d1-9fb1-
                                              f13b06b1b0c7/05.2+Directive+Gestion+des+identit%c3%a9s+et+
                                              des+acc%c3%a8s_SX3119.pdf
                                              Extrait :
                                              Toutes les applications métiers accédées par les collaborateurs
                                              de l’ACV, ou des personnes tierces, doivent être intégrée à IAM.
                                              Dans le cas où cela n’est pas possible, une demande formelle
                                              d’exception doit être faite auprès de l’équipe PS-SEC (sécurité
                                              des S.I.) de la DGNSI. Cette demande d’exception devra être
                                              revalidée chaque année et un plan de mitigation sur le long
                                              terme, pour assurer la sécurité des SI, devra être fournis.
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/0d8724e3-d6ef-49d1-9fb1-f13b06b1b0c7/05.2+Directive+Gestion+des+identit%c3%a9s+et+des+acc%c3%a8s_SX3119.pdf

Visuel de référence (page originale 66, y compris les couleurs et figures) :

![Page 66 — DSI-03.2-1608](assets/DSI-03.2-1608/page-066.png)

## Page 67 / 140

```text
Description                                  L’accès sécurisé aux ressources de l'État de Vaud est assuré par
                                             la plateforme IAM, autant pour les applications intranet que
                                             celles accessibles sur internet. Cela inclus aussi les solutions en
                                             Cloud / SaaS (Software-as-a-Service) qui doivent déporter la
                                             gestion de leur accès à la plateforme IAM.
                                             Cette plateforme assure aussi bien la gestion des accès sécurisés
                                             que la gestion des identités et offre de divers moyens
                                             d'authentification et d’autorisation comme l’authentification
                                             unique (SSO, Single-Sign-On) ou d’authentification multi-facteur
                                             (SMS, carte OTP, Application Mobile)
Composition                                  Accéder à ses applications : Portail IAM
                                             Le Portail IAM sécurisé (aussi appelé « PIAM ») affiche à
                                             l'utilisateur authentifié la liste des liens vers les applications
                                             auxquelles il a droit en fonction des autorisations qui lui ont été
                                             accordées (à sa demande ou par son responsable). Il affiche
                                             également pour chaque application les éventuels messages de
                                             maintenance prévue ou d'indisponibilité par application.
                                             Mettre à jour ses informations personnelles,
                                             d’authentification : Self-Service
                                             Application destinée aux utilisateurs, leur permettant de mettre
                                             à jour certains paramètres d’utilisation :
                                                 - Authentification multifacteur (activer une carte OTP,
                                                     activer l’authentification par application Mobile,
                                                     changer son numéro de téléphone mobile)
                                                 - Mot de passe et adresse courrielle privée pour récupérer
                                                     son mot de passe
                                             Gérer les droits des utilisateurs : IDM ACV
                                             Sailpoint IIQ (Identity IQ) est l'outil de gestion des identités et
                                             des accès. Il permet de :
                                                 - Gérer les identités numériques des collaborateurs ACV et
                                                     des partenaires (PolCom, paraétatique)
                                                 - Créer ou supprimer des comptes applicatifs dans les
                                                     annuaires IAM, Active Directory et à terme dans les
                                                     différentes applications du SI
                                                 - Gérer et octroyer des droits applicatifs sur le Portail IAM
                                                     (tuiles), des droits fins de l’annuaire central d’entreprise
                                                     (ACE) ou de l’Active Directory.
                                                 - Mise en place de RBAC (Role Based Access Control) pour
                                                     combiner des droits applicatifs dans des rôles métiers
                                                     avec possibilité d’automatiser l’attribution (ex :
                                                     attribuer l’accès automatiquement à tous les
                                                     collaborateurs du service sur un espace wiki)
                                             Authentifier les utilisateurs : ADFS / EntraID / Keycloak / AM
                                             Il existe 2 plateformes distinctes du contrôle d’accès :
```

## Page 68 / 140

```text
                                                    - Microsoft ADFS et Entra ID
                                                    - Redhat Keycloak et Ping AM (anciennement Forgerock
                                                      OpenAM)
                                               Lors de la qualification des intégrations par l’équipe PS-SEC-SA
                                               (IAM), le choix sera fait selon les exigences et possibilité
                                               d’intégrations de l’application, mais l’équipe IAM défini en
                                               dernier lieu la plateforme la plus adéquate.
                                               Annoncer les maintenances de mes applications : IAM Admin
                                               L’outil de gestion des tuiles du portail IAM permet au GA de
                                               mettre les messages d’annonce des maintenances de leur
                                               application sur le portail IAM qui sera affiché à tous les
                                               utilisateurs ayant la tuile.
                                               Lire les attributs d’identité et les droits fins : Annuaire ACE
                                               Les attributs (nom, prénom, département/service) et les droits
                                               fins gérés par l’annuaire ACE – Annuaire Central d’Entreprise
                                               sont disponibles pour les applications via 2 interfaces :
                                                   - LDAP avec connexion direct sur l’annuaire ACE
                                                   - Webservices REST avec un appel à IDM ACV
                                               Cela permet aux applications de déporter la gestion des droits
                                               fins attribués via l’IDM ACV (voir plus haut) et de synchroniser
                                               ces informations via LDAP ou appel Webservice avec leur
                                               application
Audience                                       En tant qu’utilisateur du produit Portail IAM et Self-Service :
                                                   - Toutes les entités de l’État de Vaud
                                                   - Certains partenaires (PolCom, ARAS, FVP, FUS)
                                               IDM ACV :
                                                   - Administrateurs au Service Desk N1/N2, GDS et l’équipe
                                                      IAM
                                                   - Administrateurs d’identité spécifiques dans certaines
                                                      entités de l’État (ex : PolCom, Grand Conseil)
                                                   - Gestionnaires d’application (GA) DGNSI ou Répondant
                                                      d’Applications (RA) des entités de l’État pour
                                                      l’attribution des droits.
                                               ADFS / EntraID / Keycloak / AM :
                                                   - Certains collaborateurs de la DGNSI
                                               IAM Admin :
                                                   - Certains collaborateurs de la DGNSI
                                               Annuaire ACE :
                                                   - Certains collaborateurs de la DGNSI
Bénéfices                                      Protéger les accès aux applications.
                                               Se connecter qu’une seule fois pour accéder à plusieurs
                                               applications (SSO – Single Sign-On).
```

## Page 69 / 140

```text
                                                Retenir qu’un seul mot de passe compliqué plutôt que plusieurs
                                                mots de passe (réduction du risque de blocage du compte et des
                                                mots de passe « faibles »).
                                                S’assurer que l’utilisateur qui se connecte à une application est
                                                bien la personne se déclarant comme telle (vérification de
                                                l’identité).
                                                Affaiblir le risque d’usurpation de l’identité d’un collaborateur
                                                par le changement régulier et la complexité des mots de passe.
                                                Pouvoir révoquer rapidement l’accès aux applications en cas
                                                d’usurpation, de perte ou de compromission du mot de passe de
                                                l’utilisateur.
                                                Offrir la possibilité de déléguer la gestion des accès à une entité
                                                de l’état (plutôt que de faire des demandes à la DGNSI).
                                                Gérer automatiquement les droits d’accès et leurs révocations
                                                selon le rattachement organisationnel et/ou de la fonction du
                                                collaborateur (« droits naissance ») via le modèle de sécurité
                                                RBAC (Role-Based Access Control - Contrôle d'Accès Basé sur les
                                                Rôles).
                                                Obtenir une meilleure visibilité sur qui accède à quoi et quand
                                                (audit et traçabilité)
                                                À noter que le déport des authentifications des applications ACV
                                                sur les plateformes IAM est obligatoire.
Références                          L’ensemble des entités de l’État de Vaud utilise les plateformes
                                    IAM avec :
                                       - Plus de 300 applications intégrées sur Ping AM/Keycloak
                                       - Plus de 20 applications intégrées sur ADFS/Entra ID
Plaquette du produit/de la solution N/A
```

```text
Architecture fonctionnelle                      https://cartomega.etat-de-
applicative                                     vaud.ch/acv/pages/b722b8e94e82024f.htm
                                                Pour les prestataires externes, ces éléments peuvent être
                                                fournis sur simple demande à l’architecte ou lors de
                                                l’élaboration de la solution.
Évolutions prévues à 1-3 ans                        - Rationalisation des plateformes IAM avec Keycloak &
                                                       Entra ID (ADFS et Ping AM retiré à terme)
                                                    - Homologation en 2026 pour positionner le tenant EntraID
                                                       (pour 2025, uniquement les applications DGNSI en pilote
                                                       sont autorisées)
                                                    - Usage authentification biométrique (Windows Hello)
                                                    - Intégration des applications par entête http sera
                                                       déprécié et uniquement les protocoles OIDC ou SAML
                                                       seront supportés. Un mode proxy Oauth2.0 sera mis en
                                                       place pour les applications qui ne pourront pas s’adapter
```

Liens PDF (annotations de la page) :

- https://cartomega.etat-de-vaud.ch/acv/pages/b722b8e94e82024f.htm

## Page 70 / 140

```text
CGUP (conditions générales                   Cas d’usage standard :
d’utilisation du produit)
                                             Nouvelle application (hébergé à la DGNSI ou en Cloud) mise à
                                             disposition des collaborateurs d’une entité ou une population
                                             paraétatique.
                                             Application existante non adossée encore à la plateforme IAM
                                             qui peut s’interfacer avec la plateforme IAM suite à une
                                             évolution technologique ou la fin de validité d’une exception.
                                             Hors périmètre d’utilisation :
                                             La plateforme IAM ACV est réservée aux collaborateurs et
                                             populations paraétatiques comme PolCom, ARAS, FVP, etc. Pour
                                             les entreprises, communes et usagers, la gestion des identités
                                             et accès est effectuée par la Plateforme IAM Cyber (voir la fiche
                                             produit :                               https://portail.etat-de-
                                             vaud.ch/ecm/app6/wcservice/api/node/content/workspace/S
                                             pacesStore/c8ff5b53-f6be-48de-98e1-
                                             e3e5c004c77a/IAM+Cyber+-+Fiche+Produit_canevas.docx)
                                             Conditions d’usage du produit :
                                             L’arrivée et la création des accès d’un collaborateur est
                                             effectué par l’outil PeopleSoft via la fonction RH et complétée
                                             par une demande de service EasyVista « Compte et identité >
                                             Arrivée et départ ».
                                             Pour les autres populations (externes, paraétatique), l’annonce
                                             est faite par DS EasyVista uniquement.
                                             Pour les paraétatiques, il est possible de déléguer la gestion via
                                             l’IDM ACV au service bénéficiaire qui est référent pour cette
                                             population (ex. la gestion des identité PolCom est faite
                                             directement par la PCV/DAAP)
                                             Le choix de la plateforme du contrôle d’accès (EntraID/ADFS ou
                                             Keycloak/AM) est laissé à discrétion de l’équipe IAM après
                                             qualification des besoins.
                                             Un arbre de décision est mis à disposition, globalement, en
                                             fonction des exigences de sécurité (ex : accès depuis Internet,
                                             l’authentification multi-facteur/forte est obligatoire), la
                                             plateforme permet des accès via les modes suivants :
                                                 - Authentification Simple
                                                        o Identifiant et mot de passe
                                                        o Transparente via Kerberos pour les accès depuis
                                                            poste ACV
                                                 - Authentification Forte avec plusieurs moyens possibles :
                                                        o SMS contenant un code unique envoyé à
                                                            l'utilisateur
                                                        o Carte OTP avec un code unique généré sur la
                                                            carte (voir la fiche produit : https://portail.etat-
                                                            de-
                                                            vaud.ch/ecm/app6/wcservice/api/node/conten
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/c8ff5b53-f6be-48de-98e1-e3e5c004c77a/IAM+Cyber+-+Fiche+Produit_canevas.docx
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/155c44f1-0692-4af3-8d5c-d383a6d5da17/Carte+OTP+-+Fiche+Produit.docx

## Page 71 / 140

```text
                                                             t/workspace/SpacesStore/155c44f1-0692-4af3-
                                                             8d5c-d383a6d5da17/Carte+OTP+-
                                                             +Fiche+Produit.docx)
                                                          o Certificat SG-PKI pour le portail IAM intranet
                                                             uniquement
                                                          o Application Mobile (ex : Microsoft Authenticator)
                                                          o Fonctionnalité « Remember MFA » qui permet de
                                                             ne plus demander le 2ème facteur sur le même
                                                             poste pendant 90 jours.
                                               Modalités de vérification :
                                               N/A
                                               Limitation du produit vs le produit du marché :
                                               N/A
Prérequis                                      L’application doit supporter les modes d’intégration fournis
                                               dans le guide d’intégration IAM (voir la rubrique
                                               « Documentation complémentaire ») qui en résumé est :
                                                  - OIDC (Open ID connect / Oauth2.0)
                                                  - SAML
                                                  - Entête http (historique)
Prestations et produits liés                   Obligatoire(s) :
                                               N/A.
                                               Facultatif(s) :
                                               Carte OTP : Carte OTP - Fiche Produit.docx
                                               Gestion des droits fins et accès à des périmètres de données :
                                               Ref-Sect - Fiche Produit.docx
Prestations connexes                           IAM Cyber : IAM Cyber - Fiche Produit.docx
```

```text
Engagements                                    Accompagnement :
                                                  - Guide utilisateur pour utilisation du portail IAM et
                                                      gestion des moyens d’authentification multi-facteur
                                                      (https://www.vd.ch/fileadmin/user_upload/organisatio
                                                      n/dinf/dsi/fichiers_pdf/Guide_Utilisation_IAM_internet.
                                                      pdf)
                                               Mise en œuvre :
                                                  - Qualification de la meilleur plateforme IAM pour
                                                      nouvelle intégration d’application avec un expert IAM
                                                      (possibilité de faire avec le fournisseur/prestataire)
                                                  - Intégration des applications IAM via demande EasyVista
                                                      selon SLA
                                                  - Maintenance adaptative de la plateforme pour assurer
                                                      mise à jour sécurité ou upgrade
Marche à suivre                                   - Solliciter PS-SEC-SA pour identifier les meilleures
                                                      plateformes adaptées au contexte du projet.
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/155c44f1-0692-4af3-8d5c-d383a6d5da17/Carte+OTP+-+Fiche+Produit.docx
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/155c44f1-0692-4af3-8d5c-d383a6d5da17
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/8c85a290-5564-4404-aced-dc4d1f66e016
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/c8ff5b53-f6be-48de-98e1-e3e5c004c77a
- https://www.vd.ch/fileadmin/user_upload/organisation/dinf/dsi/fichiers_pdf/Guide_Utilisation_IAM_internet.pdf

## Page 72 / 140

```text
                                                    - Si le projet est standard, faire une DS EasyVista « 010 –
                                                      IAM – Demande de nouvelle protection IAM ».
                                                   - Pour l’intégration des nouvelles applications nécessitant
                                                      un DARCH, la shopping liste doit être approuvée pour la
                                                      mise en validation.
                                                   - L’intégration      avec     les    différentes    instances
                                                      d’environnement de l’application cible nécessite une DS
                                                      spécifique.
Livraison                                      Les intégrations sont réalisées sous les 10 jours ou via une date
                                               convenue à l’avance.
Procédure de mise en œuvre                         - Se référer au Guide d’intégration pour les fournisseurs
                                                      ou intégrateur référents
                                                   - Intégration des applications IAM via demande EasyVista
                                                      selon SLA
```

```text
Documentation complémentaire                   Guide d’intégration IAM : Guide d&apos;intégration Portail
                                               IAM.pdf
                                               (https://portail.etat-de-
                                               vaud.ch/ecm/app6/wcservice/api/node/content/workspace/S
                                               pacesStore/0536115e-8e91-4e34-a83b-
                                               68ebdd12f1ef/Guide+d%27int%c3%a9gration+Portail+IAM.pdf)
                                               IAM – Un petit Tour - Intégration IAM pour ACT :
                                               210610_IAM_Overview_ACT.ppt
                                               (https://portail.etat-de-
                                               vaud.ch/ecm/app6/wcservice/api/node/content/workspace/S
                                               pacesStore/cb28ed8c-1290-4c8b-90ea-
                                               cde7b9e5310a/210610_IAM_Overview_ACT.ppt)
                                               Arbre de décision pour Intégration IAM ACV/Cyber :
                                               https://dgnsiwiki.etat-de-
                                               vaud.ch/outils/dgnsiwiki/spaces/PlateformeIAM/pages/108406
                                               4898/Workflow+d%C3%A9cision+protection+IAM+Cyber
                                               Pour les prestataires externes, ces éléments peuvent être
                                               fournis sur simple demande à l’architecte ou lors de
                                               l’élaboration de la solution.
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/0536115e-8e91-4e34-a83b-68ebdd12f1ef
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/0536115e-8e91-4e34-a83b-68ebdd12f1ef/Guide+d%27int%c3%a9gration+Portail+IAM.pdf
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/cb28ed8c-1290-4c8b-90ea-cde7b9e5310a
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/cb28ed8c-1290-4c8b-90ea-cde7b9e5310a/210610_IAM_Overview_ACT.ppt
- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/PlateformeIAM/pages/1084064898/Workflow+d%C3%A9cision+protection+IAM+Cyber

## Page 73 / 140

##### 6.4.7 Certificat numérique VD

```text
Caractéristiques
 Nom du produit                                 Certificat numérique VD
 Acronyme du produit                            N/A
 Synonyme(s) du nom du produit                  Certificat cryptographique
 Tags                                           Certificat, SSL, TLS, X.509, PKI, CA
 Description                                    Un certificat numérique est un fichier électronique qui associe
                                                une identité (organisation, site web, personne) à une clé
                                                cryptographique publique. C’est une carte d’identité
                                                numérique signée par une autorité de confiance (Autorité de
                                                Certification, CA).
                                                Le Certificat numérique VD est un certificat délivré par une CA
                                                gérée par la DGNSI.
 Références
 Version                                        N/A
 Public cible                                   DGNSI
                                                Entités bénéficiaires
                                                Prestataires externes
 Produits similaires                            Les certificats générés de manière autonome (self-signed) et
                                                les certificats provenant d’autres autorités de certification
                                                (ex : Let’s Encrypt), dont l’usage est interdit dans le périmètre
                                                sous gestion de la DGNSI.
 Produits comparables                           Aucun
 Produits connexes                              Signature électronique
 Bénéfices, valeur                              La gestion des certificats numériques repose sur la notion
                                                fondamentale de confiance. Ce produit répond à ce besoin.
```

Classification

Visuel de référence (page originale 73, y compris les couleurs et figures) :

![Page 73 — DSI-03.2-1608](assets/DSI-03.2-1608/page-073.png)

## Page 74 / 140

```text
RSI Porteur                                     Christophe Berney
Fonction/Arborescence                           Authentifier : prouver l'identité d'un serveur, d'une personne
fonctionnelle                                   ou d'un service
                                                Chiffrer : établir une connexion sécurisée (HTTPS, VPN)
                                                Signer : garantir l'intégrité d'un document ou d'un logiciel
                                                Établir la confiance : les utilisateurs et systèmes savent à qui
                                                ils parlent
Canal d’acquisition                                  - Sur demande (Easyvista)
                                                     - Projet (pki.support@vd.ch)
```

```text
Type                                                -    Produit transverse
```

```text
Niveau de gamme                                 Haut de gamme
```

```text
Conditions
Obtention du produit                            Aucun
Mise en œuvre                                   Un certificat est délivré dans les 5 jours ouvrables suivant la
                                                demande.
                                                L’installation du certificat dépend de plusieurs facteurs et est
                                                à déterminer au cas par cas. (Initié par le requérant ou par la
                                                CA, installation manuelle ou automatisée.)
Utilisation (CGUP)                              Les algorithmes utilisés et les clés cryptographiques générées
                                                lors de la création d’un certificat ainsi que les protocoles
                                                utilisés avec des certificats doivent être résilients. Ils
                                                doivent :
                                                    - Permettre l’automatisation de la gestion du cycle de
                                                        vie du certificat
                                                    - Répondre aux normes post-quantiques
Tarifaires                                      Les coûts dépendent du type de certificat et de l’usage pour
                                                lequel il est prévu, ils varient en CHF 0.- et 1'000.- par an.
Service                                             - Accompagnement à la mise en œuvre
                                                    - Support et maintenance
Documentation
Plaquette du produit                           Aucune
Documentation                                  https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/1oNvdg
                                               Les détails techniques d’implémentation peuvent être fournis
                                               sur demande.
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/1oNvdg

## Page 75 / 140

##### 6.4.8 PartageVD – Partage et coédition

```text
Caractéristiques
Code produit
Nom du produit                              PartageVD
Acronyme du produit                         N/A
Synonyme(s) du nom du produit               N/A
Tags                                        Partage, coédition, édition simultanée, création collaborative
                                            de documents
Description                                      •    Produit accessible à disposant d’un compte ACV
                                                      (Internes et externes)
```

Fonctionnalité de partage de documents
- Chaque utilisateur dispose de son espace personnel
- Le produit permet de partager des documents avec des
collaborateurs internes et externes à l’ACV
- ! Les externes doivent disposer d’un compte ACV et
figurer dans l’AD
- ! Les utilisateurs doivent être sensibles aux risques
découlant d’une mise à disposition de données
confidentielles ou soumise au secret de fonction à des
personnes externes à l’ACV ou à son entité.
- Gestion des droits d’accès aux dossiers et documents
par l’utilisateur.
- ! Les utilisateurs doivent être vigilent lors de l’octroi
de droits à un dossier ou document contenant des
informations confidentielles ou soumises au secret de
fonction.
- Permet la génération et l’envoi de liens les documents
et dossiers. Un code d’accès peut également être
ajouté.
- Les documents et dossiers supprimés sont mis dans la
corbeille. Ils y restent accessibles pendant 30 jours.
Passé ce délai ils ne sont plus récupérables.
Fonctionnalités de coédition

Visuel de référence (page originale 75, y compris les couleurs et figures) :

![Page 75 — DSI-03.2-1608](assets/DSI-03.2-1608/page-075.png)

## Page 76 / 140

```text
                                                    • Permet la coédition (Modification simultanée) d’un
                                                      même document par plusieurs utilisateurs.
                                                   • Les fichiers de format Word, Excel et Powerpoint
                                                      peuvent être coédités.
                                                   • Chaque utilisateur en cours de modification peut voir
                                                      qui est en train de travailler sur le document et quelles
                                                      modifications il apporte.
                                                   • Les sauvegardes sont effectuées en temps réel pour
                                                      tous les utilisateurs. Pas d’enregistrement nécessaire.
                                                   • La solution de coédition s’appuie sur un produit
                                                      Microsoft : Office Online Server.
                                                   • L’interface utilisateur est fortement similaire à celui
                                                      des applications poste de travail.
                                                   • Certaines fonctionnalités avancées ne sont pas
                                                      disponibles (Traduction, dictée, …)
                                               ! PartageVD est une solution de création et construction de
                                               documents mais ne constitue pas une solution de stockage
                                               pérenne. Les documents construits dans PartageVD doivent,
                                               une fois aboutis, être stockés dans un espace pérenne (GED,
                                               disque partagé, …)
Références                                     Nombreuses.
Public cible                                   Entités bénéficiaires
Produits similaires                            Produits équivalents disponibles sur le marché mais n’étant
                                               pas au catalogue :
                                                   - OneDrive
                                                   - Google Drive
                                                   - Infomaniak
                                                   - iCloud
                                                   - etc …
                                               Si une entité bénéficiaire demande l’un de ces produits, lui
                                               indiquer que :
                                                    • Cette solution similaire n’est pas dans le catalogue
                                                      des produits
                                                  • Le produit PartageVD a le même périmètre
                                                      fonctionnel. Il a fait l’objet d’une analyse de sécurité,
                                                      de protection et d’intégration dans le SI ACV. Son
                                                      obsolescence technologique est anticipée. Dans ce
                                                      contexte, c’est le produit PartageVD qui a été retenu
                                                      dans le catalogue des produits.
                                               Le produit PartageVD est donc proposé comme réponse à la
                                               demande de l’entité bénéficiaire.
Produits comparables                           N/A
Bénéfices, valeur                                   •    Partage de documents à l’interne ou à l’externe de
                                                         l’AdmCV.
                                                    •    Collaboration sur un même document en simultané
                                                         (Coédition)
```

## Page 77 / 140

```text
 Engagements                                  N/A
```

```text
Interopérabilité
 Composition                                       -    PartageVD : produit de partage de fichiers
                                                   -    Office Online : coédition en ligne de fichiers
                                                        bureautiques.
 Produits connexes                            N/A
```

```text
Classification
 RSI Porteur                                  Christophe Berney
 Fonction/Arborescence                        Partage et collaboration.
 fonctionnelle
 Canal d’acquisition                          Pour accéder au produit, il suffit de:
                                                    • S'inscrire à Partage.vd.ch (https://portail.etat-de-
                                                       vaud.ch/outils/selfpartage ) - la prestation sera
                                                       disponible, environ 30 minutes après inscription.
                                                    • Configurer la solution Partage.vd.ch selon les
                                                       environnements clients désirés :
                                                    • Client WEB
                                                    • Windows ou MacOS (voir le guide sur la page intranet
                                                       dédiée)
                                                    • Mobiles (voir le guide sur la page intranet dédiée)
 Type                                         Générique
 Niveau de gamme                              Milieu de gamme
```

```text
Conditions
 Obtention du produit                         Disposer d’un compte AdmCV.
 Mise en œuvre                                Immédiate.
                                              Le produit est immédiatement accessible à tout collaborateur
                                              de l’ACV via l’URL suivante :
                                              https://partage.vd.ch
                                              Le login se fait avec le user et mot de passe ACV.
 Utilisation (CGUP)                           N/A
 Service                                      Aucun service autre que la gestion des incidents par le
                                              Helpdesk.
```

```text
Documentation
 Évolutions à 3 ans                           Aucune évolution planifiée.
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/outils/selfpartage
- https://intranet.etat-de-vaud.ch/themes/informatique-telephonie/informations-et-ressources/partagevdch/
- https://partage.vd.ch/

## Page 78 / 140

```text
Plaquette du produit                        N/A
Documentation                               Page intranet dédiée
                                            Documentation utilisateur de la fonctionnalité de coédition :
                                            Coédition - Documentation utilisateurs.pdf
```

Liens PDF (annotations de la page) :

- https://intranet.etat-de-vaud.ch/themes/informatique-telephonie/informations-et-ressources/partagevdch/
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/cb4f7d04-54db-4406-96fe-0dbbd1dabe95

## Page 79 / 140

##### 6.4.9 Plateforme Appian

```text
Caractéristiques
Nom du produit                                 Plateforme Appian
Acronyme du produit                            N/A
Synonyme(s) du nom du produit                  Case Management
                                               Plateforme low-code Appian
Tags                                           low-code
                                               case management
                                               process automation
                                               BPM
                                               workflow
Description                                    Appian est une plateforme low-code pour concevoir
                                               rapidement des applications métiers de gestion de cas et de
                                               processus, avec orchestration bout-en-bout, interfaces
                                               web/mobile, intégration de données et automatisations.
Références                                     Enseignement Obligatoire & Pédagogie Spécialisée
                                               Enseignement Postobligatoire
                                               Police Cantonale
                                               Emploi & Marché du Travail
                                               Automobiles & Navigation
                                               Ordre Judiciaire Vaudois
Version                                        24.4
Public cible                                   Equipe de développement interne DGNSI low code Appian et
                                               indirectement toutes les entités bénéficiaires utilisant les
                                               applications développées sur Appian
Produits similaires                            Mendix
                                               Appsmith
                                               Microsoft Power Apps
                                               ServiceNow
```

Visuel de référence (page originale 79, y compris les couleurs et figures) :

![Page 79 — DSI-03.2-1608](assets/DSI-03.2-1608/page-079.png)

## Page 80 / 140

```text
 Produits comparables                        Plateforme Bonita, Mendix, Pega, Outsystem
 Produits connexes                             Portail cyber - eVD.ch
                                               Référentiel des Infrastructures (Ref-INF)
                                               SI Finances (SAP)
                                               Système d'identification des tiers (SiTi)
                                               GED et Produit GED
                                               ESB
                                               IAM
                                               Kofax
                                               Composition : VM Ware, Linux, Openshift, Oracle,
                                                Postgres
 Bénéfices, valeur                           Time‑to‑value rapide
                                             Unification des données (Data Fabric) : moins d’intégrations
                                             point‑à‑point, meilleure gouvernance
                                             Standardisation     &     maintenabilité       dans     le      SI
                                             (sécurité/intégration anticipées)
```

```text
Classification
 RSI Porteur                                  Marie-Pascale Gazeau
 Fonction/Arborescence                        Conception low-code & UI
 fonctionnelle                                   • Concepteur visuel (interfaces, processus, règles,
                                                     données)
                                                 • Sites (pour rôles métiers) et Portals (sites publics)
                                              Data Fabric & “Records”
                                              Unification des données (couche virtuelle) et exposer des vues
                                              “records” temps réel. Gestion fine de la sécurité sur la
                                              donnée.
                                              Automatisation de processus (Hyperautomation)
                                                 • Workflow/BPM & règles décisionnelles
                                                 • RPA (robots pour opérations sans API)
                                                 • Intégrations API (REST/SOAP, connecteurs) pour
                                                    compléter l’automatisation
                                              Process Intelligence (Process Mining & Analytics)
                                              Process Mining / Process Intelligence pour découvrir, visualiser
                                              et améliorer les processus
                                              Expérience utilisateur omnicanale
                                              Web & mobile (UIs réactives), Portals pour cas d’usage
                                              externes (saisie, dépôts, consultation)
                                              DevOps, gouvernance & qualité
                                                 • DevOps intégré (packages, comparaisons,
                                                    déploiements)
                                                 • Health Check/monitoring et contrôles qualité
```

## Page 81 / 140

```text
                                              Déploiement & exploitation
                                              Self-managed (on-prem)
Canal d’acquisition                           Via le point de contact RSI
Type                                          Générique
Niveau de gamme                               Milieu de gamme à haut de gamme
```

```text
Conditions
Obtention du produit                          Via la création d’un projet
Mise en œuvre                                 Projet DGNSI
                                              Délai de livraison : selon périmètre
Utilisation (CGUP)                            Cas d’usage standard :
                                              -    Applications de collaborations entre utilisateurs avec
                                                   workflows de validation ou gestion de dossiers qui
                                                   font intervenir différents services (équipes) et/ou
                                                   systèmes (complexes ou non)
```

-    Applications avec moteur de règles
- Back Office de prestation Cyber
Hors périmètre d’utilisation :
- Besoin de haute disponibilité (24/24, 7/7),
-    Application qui ne fait que des calculs ou des
traitements de données de type ETL

-    Attention aux couts de licence si le nombre
d’utilisateurs est supérieur à 100.
Conditions d’usage du produit :
- Les applications développées ne peuvent pas avoir un
niveau de criticité élevé car l’infrastructure DGNSI du
produit est lui-même en faible criticité,
- Les déploiements des applications métier ne peuvent se
faire que selon un calendrier défini par la DGNSI (car
chaque déploiement nécessite l’arrêt de la plateforme),
- Les projets doivent accepter de suivre la Roadmap
définie par la DGNSI permettant la mise à jour du produit
Appian.
Modalités de vérification :
Une revue de conformité de la solution implémentée est
effectuée par l’équipe Appian avant un passage en production
pour garantir un niveau de performance et de maintenance.
Limitation du produit vs le produit du marché :

## Page 82 / 140

```text
                                             Une solution de stockage de document (GED) doit être
                                             associée au produit si ce besoin est nécessaire
Service                                      Accompagnement à la mise en œuvre
                                             Maîtrise d'œuvre et gestion de projet
                                             Support & maintenance :
                                                - Déploiement des hotfixes et releases Appian
                                                - Maintenance corrective (selon un budget défini)
                                                - RTO (Recovery Time Objective) : 1 heure
                                                - RPO (Recovery Point Objective) : de 0 à 24 heures
```

```text
Documentation
Plaquette du produit                         https://appian.com/fr
Documentation                                Procédure de mise en œuvre :
                                             Procédure pour la mise en place initiale et le 1er
                                             déploiement
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/GCM/pages/833421694/Proc%C3%A9dure+pour+la+mise+en+place+initiale+et+le+1er+d%C3%A9ploiement

## Page 83 / 140

##### 6.4.10 Plateforme Bonita

```text
Caractéristiques
Nom du produit                                 Plateforme Bonita
Acronyme du produit                            N/A
Synonyme(s) du nom du produit                  Bonita
Tags                                           bpm
                                               low‑code
                                               process automation
                                               workflow
                                               open‑source
                                               case management
Description                                    Bonita est une plateforme open‑source et extensible
                                               d’automatisation et d’optimisation des processus métiers ainsi
                                               que de case management.
                                               Elle permet de modéliser en BPMN, d’orchestrer des
                                               systèmes/applications, de développer une gestion des affaires
                                               centrées sur le métier, de concevoir des interfaces web (UI
                                               Designer) et de déployer des applications de workflow et de
                                               case management.
Références                                     Fiscalité (BPM)
                                               Police Cantonale (BPM)
Version                                        2024.2
Public cible                                   Equipe de développement interne DGNSI low code Bonita ou
                                               Java et indirectement toutes les entités bénéficiaires utilisant
                                               les applications développées sur Bonita
Produits similaires                            Mendix
                                               Microsoft Power Apps
                                               ServiceNow
                                               Appsmith
Produits comparables                           Platfeforme Appian
```

Visuel de référence (page originale 83, y compris les couleurs et figures) :

![Page 83 — DSI-03.2-1608](assets/DSI-03.2-1608/page-083.png)

## Page 84 / 140

```text
 Produits connexes                                ESB
                                                  IAM
                                                  Registres cantonaux
                                                  Prestations Cyber
                                                  SI Finance (SAP)
                                                  Composition : VM Ware, Linux, Openshift, Oracle,
                                                   Postgres
 Bénéfices, valeur                                Efficacité - Accélère la numérisation et l’automatisation
                                                   des processus métiers
                                                  Fiabilité - Réduit les erreurs et délais des processus
                                                   métiers
                                                  Flexibilité - Permet de créer des gestions d’affaires
                                                   entièrement adaptées aux métiers
                                                  Ouverture - plateforme ouverte/extensible (connecteurs,
                                                   support Java )
                                                  Support produit de qualité
```

```text
Classification
 RSI Porteur                                  Marie-Pascale Gazeau
 Fonction/Arborescence                            Modélisation & exécution BPMN: Combinaison de tâches
 fonctionnelle                                     humaines ou automatiques, gestion des événements
                                                   (timer/message)
                                                  Case Management : actions ad‑hoc, parcours adaptatifs,
                                                   gestion documentaire des affaires
                                                  UI Designer : création de formulaires, pages web,
                                                   layouts, widgets réutilisables, support multilingue
                                                  Données & intégrations : connecteurs
                                                   REST/SOAP/DB/LDAP, variables métier, mapping
                                                   données‑formulaires
                                                  Règles & décisions : scripts, conditions, règles
                                                   d’assignation
                                                  Gestion des tâches & boîtes de réception : priorisation,
                                                   filtres, délégation, commentaires, pièces jointes
                                                  Monitoring & analytics : suivi des affaires/processus,
                                                   statistiques, alertes
                                                  Identité & sécurité : Rôles utilisateurs, permissions sur
                                                   processus/affaires/données
                                                  DevOps: environnements de packaging, configuration,
                                                   déploiements et supervision
```

```text
 Canal d’acquisition                          Via le point de contact RSI
```

```text
 Type                                         Générique
 Niveau de gamme                              Milieu de gamme à haut de gamme
```

## Page 85 / 140

```text
Conditions
Obtention du produit                         Via la création d’un projet
Mise en œuvre                                Projet DGNSI
                                             Délai de livraison : selon périmètre
Utilisation (CGUP)                           Cas d’usage standard :
                                                - Besoin de haute disponibilité (24/24, 7/7),
                                                - Calculs complexes de type ETL.
                                                - Application ayant des processus métiers longs,
                                                    structurés et traçables.
                                                - Application ayant des exigences de conformité et
                                                    d’audit avec des règles métier stables
                                                - Application nécessitant de nombreuses tâches
                                                    humaines
                                                - Besoin d’intégration de SI hétérogènes
                                             Hors périmètre d’utilisation :
                                                - Attention aux couts de License si le nombre
                                                    d’utilisateurs est inférieur à 20.
                                             Limitation du produit vs le produit du marché :
                                             Prévoir une GED si nécessaire.
                                             Les développements nécessitent l’installation d’un client
                                             lourd.
Service                                      Accompagnement à la mise en œuvre
                                             Maîtrise d'œuvre et gestion de projet
                                             Support & maintenance :
                                                - Packaging des hotfixes et releases Bonita
                                                - Maintenance corrective (selon un budget défini)
                                                - RTO (Recovery Time Objective) : 1 heure
                                                - RPO (Recovery Point Objective) : de 0 à 24 heures
```

```text
Documentation
Plaquette du produit                         Bonitasoft | Automatisez vos processus métier complexes avec
                                             efficacité
Documentation                                Présentation Bonita - Canton de Vaud.pdf
```

Liens PDF (annotations de la page) :

- https://www.bonitasoft.com/fr
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/2677fdc1-081b-4dc5-9b2b-469344c43031/Pr%c3%a9sentation+Bonita+-+Canton+de+Vaud+2023.pdf

## Page 86 / 140

##### 6.4.11 Plateforme de conteneurisation OpenShift

```text
Famille de produits/solutions                 Produits mutualisés
```

```text
Type de produit/solution                      Produit technologique
Macro-prestation                              Middleware
Fiche prestation                              PST041
Code produit/solution
```

```text
Produit/solution                              Plateforme de conteneurisation OpenShift
Acronyme du produit/de la                     OCP (OpenShift Container Platform)
solution
Synonyme(s) du nom du produit                 RedHat OpenShift Container Platform
CI Mega                                       OpenShift
```

```text
Produit(s)/solution(s)                        N/A
comparable(s)
Équivalence du marché                         Kubernetes, Vmware, Tanzu, EKS, AKS, GKE, …
```

```text
Description                                   OpenShift, basé sur Kubernetes, est une solution PAAS
                                              (platform as a service), un orchestrateur qui permet de
                                              faciliter la gestion des applications conteneurisées de manière
                                              sécurisée.
Composition                                   Socle Kubernetes avec une série de briques intégrées par
                                              RedHat telles que : HAProxy, système d’OAuth, monitoring,
                                              logging, console web, catalogue d’opérateurs ainsi que
                                              pipeline CI/CD
Audience                                      DGNSI
                                              Tous les profils entrant en relation sur l’hébergement des
                                              applications au sein de la DGNSI : intégrateurs, développeurs,
                                              équipe d’exploitation (DevOps), sécurités et architectes
```

Visuel de référence (page originale 86, y compris les couleurs et figures) :

![Page 86 — DSI-03.2-1608](assets/DSI-03.2-1608/page-086.png)

## Page 87 / 140

```text
Bénéfices, valeur                               OpenShift permet l’industrialisation et le déploiement de
                                                manière sécurisé d’applications conteneurisées. Avec une
                                                valeur ajoutée sur la productivité, la fiabilité, la sécurisation
                                                et la standardisation. Il amène plus de flexibilité sur la nature
                                                des applications hébergées.
                                                OpenShift est un Kubernetes avancé.
Références                                      En 2025, c’est 74 applications en production qui sont
                                                hébergées sur Openshift.
Plaquette      du      produit/de         la N/A
solution
```

```text
Architecture fonctionnelle                      Couche d’exposition : console web, HAProxy
applicative
                                                Couche de service : réseau interne au cluster
                                                Couche d’exécution : moteur Kubernetes, opérateurs
                                                Couche sécurité : OAuth, RBAC, SCC, RHACS, filtrages
                                                Couche observabilité : monitoring, logging
                                                Couche infrastructure : Vmware, storage SAN, storage NAS,
                                                ADC, réseau ACV, firewall
```

```text
Évolutions prévues à 1-3 ans                    GitOps+, télémétrie, IA, gatekeeper, Cilium, baremetal ?,
                                                hébergement VM ?
```

```text
CGUP (conditions générales                      Cas d’usage standard :
d’utilisation du produit)                          - Application micro-service (cloud native)
                                                   - Besoin de scalabilité horizontal
```

Hors périmètre d’utilisation :
- Progiciel « lourd » (monolithe)
- Contrainte matériel ou de performance forte
- Application sous Windows

Conditions d’usage du produit :
- Hébergement d'une seule application (dans le sens
MEGA) par NameSpace
- Configuration applicative dans les objets configmaps
- Configuration des secrets dans des objets secrets
- Exposer l'accès de l'application à l'externe du Cluster
OpenShift par des routes (Routes / Ingress)
- Respecter les critères de sécurité impératifs Voir :
critères sécurité
- veiller à ce qu'aucun de mes conteneurs ne soit
exécuté en : ROOT

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/pages/viewpage.action?pageId=675152015#S%C3%A9curit%C3%A9-Pr%C3%A9-requispourembarqueruneapplication

## Page 88 / 140

```text
                                                   -  veiller à n'avoir qu'un seul processus applicatif par
                                                      conteneur.
                                                  - veiller à ne pas avoir de vulnérabilités importantes
                                                      dans mes images. (Visible depuis la console
                                                      OpenShift)
                                                      Le scan de vulnérabilité est actuellement fait sur les
                                                      Clusters OpenShift.
                                                      Avec l'arrivée de l'outil RedHat ACS - Le scan de
                                                      vulnérabilités d'images se fera dès la Registry
                                                      d'images.
                                                  - Plusieurs conteneurs dans un POD :
                                                      Oui si nécessité de partager des ressources communes
                                                  - Toutes mes images sont en Registry DGNSI
                                               Modalités de vérification :
                                               N/A
                                               Limitation du produit vs le produit du marché :
                                               N/A
Prérequis                                      Helm charts disponibles
                                               Expertise du fournisseur sur Openshift
Prestations et produits liés                   Obligatoire(s) :
                                               VMware, ADC, Storage, Registry, Bitbucket, TesseraKt, LDAP
                                               ACE
                                               Facultatif(s) :
                                               N/A
Prestations connexes                           N/A
```

```text
Engagements                                    Selon exigences des applications, l’engagement sera identique
                                               à celle fourni pour des applications hébergées sur les
                                               infrastructures legacy
Marche à suivre                                Via EasyVista une semaine avant la date de mise à disposition
Livraison                                      Environ 1 à 2 jours (besoin d’être prévenu 1 semaine à
                                               l’avance)
Procédure de mise en œuvre                     Via EasyVista une semaine avant la date de mise à disposition
                                               Avoir un descriptif détaillant l’infra OpenShift à déployer.
```

```text
Documentation complémentaire                   Wiki OpenShift
                                               DGNSI_PS-TEC-OpenShift.pdf
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/pages/viewpage.action?spaceKey=SECATEC&title=OpenShift
- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/5a8a7aff-f431-4101-8c57-96700fda31e7

## Page 89 / 140

##### 6.4.12 Produit GED

```text
Caractéristiques
Code produit
Nom du produit                              Produit GED
Acronyme du produit                         GED
Synonyme(s) du nom du produit               ECM
Tags
Description                                 Le produit GED offre toutes les fonctionnalités standard de la
                                            Gestion Documentaire (GED) adaptées au contexte de l’Etat
                                            de Vaud et intègre les exigences de la loi sur l’Archivage
                                            (LArch) et notamment du Record Management.
                                            Le produit GED se compose d’un espace documentaire et d’une
                                            API GED et d’un client web « GED.VD» qui est sont maintenus
                                            par l’entité ETN-GDC de la DGNSI. Il peut être déployé sur une
                                            instance dédiée à l’entité bénéficiaire ou sur une instance
                                            mutualisée pour les petits services bénéficiaires.
                                            L’espace documentaire du produit GED est accessible
                                            uniquement par le biais de l’API GED. Il est sécurisé par IAM et
                                            la gestion des groupes d’utilisateurs est déléguée au métier.
                                            L’espace documentaire comprend trois natures d’espace :
                                                • L’espace affaire pour la gestion des dossiers d’affaires
                                                   créés à partir du référentiel de conservation de
                                                   l’entité bénéficiaire
                                                • L’espace document entrant, dont le courrier entrant
                                                • L’espace utilitaire, pour les modèles de documents et
                                                   modèles de dossiers
```

L’API GED permet d’effectuer les opérations suivantes :

- Créer, consulter, et gérer des dossiers d’affaires et
leurs métadonnées
- Créer, téléverser, télécharger, consulter et gérer des
documents et leurs métadonnées
- Clôturer les dossiers d’affaires

Visuel de référence (page originale 89, y compris les couleurs et figures) :

![Page 89 — DSI-03.2-1608](assets/DSI-03.2-1608/page-089.png)

## Page 90 / 140

```text
                                                    • Accéder et consulter des bannettes du courrier entrant
                                                    • Gérer des versions des documents
                                                    • Accéder et consulter des espaces documentaires
                                                    • Consulter des dossiers utilitaires : métadonnées et
                                                      contenu (documents et sous-dossiers)
                                               Le produit GED permet de déposer des dossiers d’affaires et
                                               des documents dans le Système de Conservation Probatoire.
Références
Public cible                                   Entités bénéficiaires
Produits similaires                            Des produits du marché existent, ils permettent de faire de la
                                               gestion électronique de documents néanmoins ils ne
                                               respectent pas les exigences de gouvernance documentaire
                                               concernant les dossiers d’affaires édictées par les Archives
                                               Cantonales Vaudoises.
Produits comparables                           N/A
Bénéfices, valeur                              Les entités bénéficiaires disposent d’un produit qui propose
                                               des fonctionnalités génériques tout en restant configurables
                                               selon les spécificités du métier : plan de classement, modèles
                                               de dossiers et de documents, métadonnées spécifiques métier,
                                               groupes d’utilisateurs, droits d’accès.
                                               Le modèle d’accès par API GED facilite l’intégration avec les
                                               autres applications et produits.
                                               Le produit GED est conforme aux exigences de la loi sur
                                               l’Archivage (LArch) permettant ainsi l’alimentation de la
                                               Conservation Probatoire et de l’Archivage Historique sans
                                               développements additionnels.
                                               Le produit GED simplifie la maintenabilité pour les applications
                                               métiers consommatrices et pour les changements
                                               technologiques.
                                               Le produit GED est conçu pour garantir des performances
                                               satisfaisantes compte tenu des contraintes technologiques
                                               existantes.
Engagements                                    Engagement sur les prestations de mise en œuvre : 10
                                               semaines à partir du kit de configuration validé
                                               Engagement sur la maintenance :
                                                  - Pas de test à réaliser pour les applications métier hors
                                                      changement structurant de l’éditeur pour la
                                                      maintenance adaptative
                                                  - Rétrocompatibilité dans la mesure du possible pour la
                                                      maintenance corrective
                                               RTO : 8h
                                               RPO : 1h
```

## Page 91 / 140

Mise à disposition d’un environnement avec le produit GED
configuré selon les besoins métier du service : chargement
initial du plan de classement, des modèles de dossiers et de
documents, des groupes et des droits d’accès.
Evolution et maintenance du produit GED d’un point de vue
fonctionnel et technique.
Mise en place d’une roadmap produit pour l’API GED.

```text
Interopérabilité
 Composition                                       •    Front GED.VD
                                                   •    API GED
 Produits connexes                                 •    Produit de dématérialisation, Produit conservation
                                                        probatoire
```

```text
Classification
 RSI Porteur                                   Christophe Berney
 Fonction/Arborescence                         N/A
 fonctionnelle
 Canal d’acquisition                           Veuillez contacter votre Gestionnaire de la Relation Métier
                                               (GRM) ou votre Responsable de Système d’Information (RSI)
                                               pour une présentation produit pouvant déboucher sur une
                                               demande d’offre.
 Type                                          Produit générique
 Niveau de gamme                               Standard
```

```text
Conditions
 Obtention du produit                         L’entité demandeuse doit avoir établi son référentiel de
                                              gouvernance documentaire.
 Mise en œuvre                                Selon planification à définir dans la procédure de mise en
                                              œuvre (Projet).
                                              Bien que le produit soit générique, la mise en œuvre est
                                              adaptée à chaque déploiement et est détaillée dans l’offre
                                              spécifique transmise par l’entité PS-ETN / GDC de la DGNSI.
                                              En prérequis au déploiement du produit GED le projet doit
                                              réaliser les activités suivantes :
                                                  • Définir le référentiel de gouvernance documentaire
                                                      validé entre le Service bénéficiaire et les Archives
                                                      Cantonales Vaudoise.
                                                  • Répondre au questionnaire permettant de définir le
                                                      DDARCHe
                                                  • Mise en place d'une Instance
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/APIGED/pages/1240269029/Mise+en+place+d+une+Instance

## Page 92 / 140

```text
                                                  • Alimentation du Kit de configuration
                                                  • Identifier si un besoin de migration de l’existant est
                                                    souhaité ou pas par le Service Bénéficiaire
                                             Une offre de prestations de la LPS ETNGDC sera établie avec
                                             un planning convenu avec le projet.
Utilisation (CGUP)                           Cas d’usage standard :
                                             Disposer d’un système de gestion documentaire intégrant la
                                             gouvernance documentaire permettant la conservation
                                             probatoire.
                                             Hors périmètre d’utilisation :
                                             Pas de workflow/docflow
                                             Conditions d’usage du produit :
                                             Utilisation de l’API
                                             Modalités de vérification :
                                             Pas de vérification.
                                             Limitation du produit vs le produit du marché :
                                             La DGNSI a enrichi le produit Alfresco avec les fonctionnalités
                                             suivantes :
                                                  - Clôture des dossiers d’affaires
                                                  - Accès et consultation des bannettes du courrier entrant
                                                    et des prestations cyber
                                                 - Mise en place d’une API Façade qui permet la gestion
                                                    documentaire en conformité avec les exigences de
                                                    gouvernance documentaire et la loi sur l’Archivage
                                                    (LArch)
                                                 - Alimentation de la Conservation Probatoire
                                             Les fonctionnalités Alfresco qui ne sont pas disponibles dans le
                                             produit GED sont les suivantes :
                                                 - Fonctionnalités portées par le client WEB
                                                    (workflow/docflow, gestion des droits d’accès,
                                                    tableaux de bord, Favoris etc).
Service                                          - Accompagnement à la mise en œuvre
                                                 - Support et maintenance
```

```text
Documentation
Évolutions à 3 ans
Plaquette du produit                         N/A
Documentation                                Espace wiki du produit GED GD.
                                             https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/DoIQQg
                                             Informations relatives à la LArch et ses directives :
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/APIGED/pages/1367114560/Alimentation+du+Kit+de+configuration
- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/DoIQQg

## Page 93 / 140

LARCH : Loi sur l'archivage
RLARCH : Règlement d'application de la loi sur l'archivage
Directive DRUIDE sur l'archivage (version détaillée)
Directive DRUIDE sur l'archivage (version courte)
Gouvernance documentaire : le manuel du RM et annexes (tous
les liens)

Liens PDF (annotations de la page) :

- https://prestations.vd.ch/pub/blv-publication/actes/consolide/432.11?id=f09bdf70-5553-4116-b2df-82226faac73a
- https://prestations.vd.ch/pub/blv-publication/actes/consolide/432.11.1?id=6a67c756-74fa-4a85-8618-51d0f829c062
- https://intranet.etat-de-vaud.ch/fileadmin/user_upload/intranet/directives_procedures/cyberdruide/fichier_pdf/Usages551versionlongue.pdf
- https://intranet.etat-de-vaud.ch/fileadmin/user_upload/intranet/directives_procedures/cyberdruide/fichier_pdf/Usages551versioncourte.pdf
- https://intranet.etat-de-vaud.ch/themes/metiers/archives-cantonales/gouvernance-documentaire/

## Page 94 / 140

##### 6.4.13 RSD FOLDERS

```text
Famille de produits/solutions                 Produits mutualisés
```

```text
Type de produit/solution                      Produit transverse
Macro-prestation                              Métiers transverses
Fiche prestation                              N/A
Code produit/solution                         SOL58D679ED4C7704DC
```

```text
Produit/solution                              RSD Folders
Acronyme du produit/de la                     N/A
solution
Synonyme(s) du nom du produit                 Folders
CI Mega                                       Folders Unix
```

```text
Produit(s)/solution(s)                        N/A
comparable(s)
Équivalence du marché                         N/A
```

```text
Description                                   RSD FOLDERS est une solution d'archivage à long terme. Elle
                                              offre la conservation, la divulgation et la confidentialité des
                                              contenus.
                                              L'intégrité est assurée par un processus respecté, une date et
                                              heures d'archivage pouvant être prouvés sans possibilité de
                                              falsification.
                                              Des contrôles et des livrables lors de migration de données
                                              suivent un protocole respectant des critères de lisibilité et
                                              de traçabilité (migration).
                                              Le système d'archivage a la possibilité de gérer le cycle de
                                              vie des documents selon un calendrier de conservation défini
                                              par les métiers (implémentable en cas de besoin).
Composition                                   ESB, Content Server (API REST RSD Folder)
Audience                                      Toutes les entités de l’État
```

Visuel de référence (page originale 94, y compris les couleurs et figures) :

![Page 94 — DSI-03.2-1608](assets/DSI-03.2-1608/page-094.png)

## Page 95 / 140

```text
Bénéfices, valeur                               -        Conservation
                                                -        Divulgation
                                                -        Confidentialité
                                                -        Intégrité
                                                -        Classement
Références                                      -        DGF (fiscalité)
                                                -        SAGEFI (finance)
                                                -        Les services juridiques et législatifs
                                                -        Les préfectures
                                                -        Le pôle institutionnel
Plaquette      du      produit/de         la N/A
solution
```

```text
Architecture fonctionnelle                      N/A
applicative
```

```text
Évolutions prévues à 1-3 ans                    Suivi des montées de versions
```

```text
CGUP (conditions générales                      Cas d’usage standard :
d’utilisation du produit)
                                                Archivage à long terme : Intégrité, conservation, divulgation
                                                et confidentialité des contenus.
                                                Hors périmètre d’utilisation :
                                                   - Modification des documents en ligne
                                                   - Documents à valeur probants
```

```text
                                                Conditions d’usage du produit :
                                                L’intégration se fait via ESB ou Content Server (API REST RSD
                                                Folder)
                                                Modalités de vérification :
                                                N/A
                                                Limitation du produit vs le produit du marché :
                                                N/A
Prérequis                                       Format du document PDF, ZIP
                                                Les visionneuses ou éditeurs des éléments contenus dans le ZIP
                                                doivent être pérennes à long terme
Prestations et produits liés                    Obligatoire(s) :
                                                Via ESB ou l’API de la solution (Content Serveur)
                                                Facultatif(s) :
                                                N/A
```

## Page 96 / 140

```text
Prestations connexes                           N/A
```

```text
Engagements                                    Intégrité, Disponibilité et performance
Marche à suivre                                Les demandes se font via un ticket Easyvista
Livraison                                      Intégration d’un nouveau client : entre 10 et 15 jours
                                               Intégration d’un nouveau type de document : 5 jours
Procédure de mise en œuvre                     RSD Folders Wiki
```

```text
Documentation complémentaire                   RSD Folders Wiki
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/CEIAEP/pages/27198390/RSD+FOLDERS+archivage+long+terme+-+service+de+copie+conforme

## Page 97 / 140

##### 6.4.14 Smart Edit

```text
Caractéristiques
Code produit
Nom du produit                                 Smart Edit
Acronyme du produit                            Smart Edit
Synonyme(s) du nom du produit                  Edition interactive, BICE
Tags                                           Edition de document, modification de documents, impression
Description                                    Permet la personnalisation d’un document de type courrier de
                                               1 à 2 pages émis dans le cadre d’un système d’information
                                               (ERP, application métier) contenant des données pré-
                                               renseignées dans celui-ci (Exemples : destinataire, adresse,
                                               données métiers, …). Fusion des données dans un modèle de
                                               document et possibilité de personnalisation du document par
                                               l’utilisateur final avant envoi du document pour impression.
                                               Les impressions peuvent être effectuées de manière
                                               centralisée via le CED (Centre d’Edition) ou localement.
                                               Les modèles peuvent être créés par import de modèle MS
                                               Word.
Références                                     Entités bénéficiaires
Public cible                                   Entités bénéficiaires
Produits similaires                            Pas de produit similaire intégrable dans l’infrastructure
                                               existante.
Produits comparables                           Opentext Document Presentment
Bénéfices, valeur                                   - Complément à l’édition des documents par un système
                                                      d’information
                                                  - Personnalisation de chaque document en fonction du
                                                      contexte métier et de ses spécificités
                                                  - Utilisation de modèles de documents pré existants
Engagements                                    - Assistance à l’intégration (Utilisation de l’interface du
                                               produit)
                                               - Reprise des modèles Word existants (Si souhaité, facturation
                                               spécifique en fonction du volume à reprendre)
```

Visuel de référence (page originale 97, y compris les couleurs et figures) :

![Page 97 — DSI-03.2-1608](assets/DSI-03.2-1608/page-097.png)

## Page 98 / 140

```text
                                              - Maintenance du produit. (Les modèles sont gérés par l’entité
                                              utilisatrice)
Interopérabilité
 Composition                                  N/A
 Produits connexes                            Facultatif(s) :
                                              MUT003 – Gestion Électronique des Documents GED
```

```text
Classification
 RSI Porteur                                   Christophe Berney
 Fonction/Arborescence                         N/A
 fonctionnelle
 Canal d’acquisition                           Contacter la ligne de produits ETN-GDC via le CRP.
```

```text
 Type                                          Générique
 Niveau de gamme                               Haut de gamme
```

```text
Conditions
 Obtention du produit                         N/A
 Mise en œuvre                                Délai de mise à disposition : variable selon le nombre de
                                              modèles nécessaire, habituellement constaté : 1 mois.
 Utilisation (CGUP)                           N/A
 Service                                      - Assistance à l’intégration (Utilisation de l’interface du
                                              produit)
                                              - Reprise des modèles Word existants (Si souhaité, facturation
                                              spécifique en fonction du volume à reprendre)
                                              - Maintenance du produit. (Les modèles sont gérés par l’entité
                                              utilisatrice)
Documentation
 Évolutions à 3 ans
 Plaquette du produit                         Smart Edit - Plaquette du produit.ppt
 Documentation                                Documentation technique d’interfaçage (API client-Smart Edit
                                              et Smart Edit-ESB).
                                              Documentation du fournisseur.
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/cb20d5d1-c762-48a8-b35f-11f6727a32a2
- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/display/PlateformeEditique/API+client-BICE+et+BICE-ESB
- https://portail.etat-de-vaud.ch/ecm/app6/wcservice/api/node/content/workspace/SpacesStore/8516ed12-5ab5-4b45-9723-0727d7d13287/DocxToLOD+documentation+-+fr.pdf

## Page 99 / 140

##### 6.4.15 Produit Tungsten Automation

```text
Caractéristiques
Code
produit
Nom       du Tungsten Automation
produit
Acronyme          Tungsten Automation
du produit
Synonyme(s Kofax
) du nom du
produit
Tags              Numérisation, dématérialisation, Kofax, OCR
Description       Le produit Tungsten Automation, développé par la solution Tungsten Automation, est
                  conçu pour optimiser la gestion et la dématérialisation des documents numérisés ou
                  des PDF importés. Ce produit garantit une intégration fluide et sécurisée des
                  documents au sein des systèmes d'information grâce à une suite de processus
                  automatisés respectant les standards de Tungsten Automation.
                  Fonctionnalités clés de Tungsten Automation :
                  1. Capture et Importation
                     - Numérisation de documents physiques et importation de fichiers PDF.
                     - Utilisation de technologies avancées pour une capture d'image de haute qualité.
                  2. Reconnaissance et Traitement OCR
                       •   Conversion de textes numérisés en données éditables et recherchables grâce
                           à l'OCR (Reconnaissance Optique de Caractères).
                       •   Extraction des informations grâce à des algorithmes avancés de
                           reconnaissance de texte.
```

3. Validation et Indexation
- Validation manuelle ou automatique des données extraites pour garantir leur
exactitude.
- Indexation des documents selon des critères spécifiques afin d’enrichir les
informations du fichier XML accompagnant le PDF en sortie.
4. Export

Visuel de référence (page originale 99, y compris les couleurs et figures) :

![Page 99 — DSI-03.2-1608](assets/DSI-03.2-1608/page-099.png)

## Page 100 / 140

- Association de chaque document PDF à un fichier XML correspondant
comportant les métadonnées spécifiques.
- Dépôt du fichier PDF et XML dans un NAS afin de permettre à l’ESB l’envoie
dans l’application cible.

Le produit Tungsten Automation se caractérise par un processus simple avec ou sans
extraction de données. Il est maintenu par l’entité ETN-GDC de la DGNSI et est
déployé sur un environnement mutualisé.

Produit Tungsten Automation Sans extraction de données

Produit Tungsten Automation avec Extraction de données

```text
                  Le produit Tungsten Automation est donc une solution idéale pour les EB cherchant
                  à rationaliser leurs processus de gestion documentaire tout en assurant une
                  intégration transparente et sécurisée des informations dans leurs systèmes.
Références
Public cible      Entités bénéficiaires
Produits          Si une entité bénéficiaire demande l’un de ces produits :
similaires             • Freemind
                       • Ricoh
                  lui indiquer que :
                       • Cette solution similaire n’est pas dans le catalogue des produits
                       • Les produits Tungsten Automation a le même périmètre fonctionnel. Il a fait
                          l’objet d’une analyse de sécurité, de protection et d’intégration dans le SI
                          ACV. Son obsolescence technologique est anticipée. Dans ce contexte, c’est
                          le produit Tungsten Automation qui a été retenu dans le catalogue des
                          produits.
                  Le produit Tungsten Automation est donc proposé comme réponse à la demande de
                  l’entité bénéficiaire.
```

Visuel de référence (page originale 100, y compris les couleurs et figures) :

![Page 100 — DSI-03.2-1608](assets/DSI-03.2-1608/page-100.png)

## Page 101 / 140

```text
 Produits          N/A
 comparable
 s
 Bénéfices,        Les entités bénéficiaires disposent d’un produit qui propose des fonctionnalités
 valeur            génériques tout en restant configurables selon les spécificités du métier :
                   Métadonnées spécifiques, type de séparation, extraction, indexation, groupes
                   d’utilisateurs, droits d’accès.
                   Conformité et Sécurité : Respect des normes légales et réglementaires en vigueur,
                   garantissant la confidentialité et l'intégrité des données.
                   Automatisation : Réduction significative du temps de traitement des documents
                   grâce à l'automatisation des processus de capture, d'extraction, et de gestion.
                   Le produit Tungsten Automation simplifie la maintenabilité pour les applications
                   métiers consommatrices et pour les changements technologiques.
                   Le produit Tungsten Automation est conçu pour garantir des performances
                   satisfaisantes compte tenu des contraintes technologiques existantes.
 Engagement             •   Mise à disposition d’un environnement avec le produit Tungsten Automation
 s                          configuré selon les besoins métier du service.
                        •   Evolution et maintenance du produit Tungsten Automation d’un point de vue
                            fonctionnel et technique.
                        •   Mise en place d’une roadmap produit Tungsten Automation.
```

```text
Interopérabilité
 Composition                                    N/A
 Produits connexes                              Pour bénéficier du produit Tungsten Automation, l'entité
                                                bénéficiaire doit disposer d'une Gestion Électronique de
                                                Documents (Produit GED) ou d'une application métier capable
                                                de recevoir et de gérer les documents numérisés.
```

```text
Classification
 RSI Porteur                                     Christophe Berney
 Fonction/Arborescence                           N/A
 fonctionnelle
 Canal d’acquisition                             Veuillez contacter votre Gestionnaire de la Relation Métier
                                                 (GRM) ou votre Responsable de Système d’Information (RSI)
                                                 pour une présentation produit pouvant déboucher sur une
                                                 demande d’offre.
 Type                                            Générique
 Niveau de gamme                                 Haut de gamme
```

Conditions

## Page 102 / 140

```text
Obtention du produit                         Selon planification à définir dans la procédure de mise en
                                             œuvre.
Mise en œuvre                                Bien que le produit soit générique, la mise en œuvre est
                                             adaptée à chaque déploiement et est détaillée dans l’offre
                                             spécifique transmise par l’entité PS-ETN / GDC de la DGNSI.
                                             Sont notamment précisés les points suivants :
                                                  •    Rôles et responsabilités
                                                  •    Description et planification des séances nécessaires à
                                                       la collecte des éléments de configuration
                                                  •    Planification de la mise en place, en validation et en
                                                       production
Utilisation (CGUP)                           N/A
Service                                           -    Accompagnement à la mise en œuvre
                                                  -    Support et maintenance
```

```text
Documentation
Évolutions à 3 ans
Plaquette du produit                        N/A
Documentation                               Espace wiki du produit Tungsten Automation :
                                            https://dgnsiwiki.etat-de-
                                            vaud.ch/outils/dgnsiwiki/display/DEMAT/Tungsten
                                            Automation+-+Produits
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/display/DEMAT/Kofax+-+Produits

## Page 103 / 140

##### 6.4.16 TYPO3 CMS

```text
Caractéristiques
 Nom du produit                                      TYPO3 CMS
 Acronyme du produit                                 TYPO3
 Synonyme(s) du nom du produit                       Gestion de contenu web
 Tags                                                CMS, web, open‑source
 Description                                         Système de gestion de contenu open source orienté sites
                                                     institutionnels et multisites.
 Références                                          Toutes les entités bénéficiaires et principalement le BIC.
 Version                                             V7, V8, V9, V10, V11 et V12
 Public cible                                        - Responsable éditorial : supervision de la ligne éditoriale et
                                                     de                       l’image                      publique
                                                     - Éditeur : création et publication du contenu
 Produits similaires                                 Drupal, WordPress, Joomla
 Produits comparables                                Néans. Il n’y a pas d’outils similaire en interne
 Produits connexes                                   SSO IAM
                                                     ESB
                                                     HTML2PDF
                                                     Search (SolR)
 Bénéfices, valeur                                   - Autonomie éditoriale
                                                     - Coûts maîtrisés (open‑source),
                                                     - « Time‑to‑publish » réduit
```

```text
Classification
 RSI Porteur                                     Marie-Pascale Gazeau (marie-pascale.gazeau@vd.ch)
 Fonction/Arborescence                           -     Gestion de contenu avancée : arborescence
 fonctionnelle                                         pages/fichiers, édition riche, blocs/contenus réutilisables,
                                                       prévisualisation, planification de publication
                                                 -     Multisite & multilingue natifs : un seul back-office pour un
                                                       nombre illimité de sites et de langues
```

Visuel de référence (page originale 103, y compris les couleurs et figures) :

![Page 103 — DSI-03.2-1608](assets/DSI-03.2-1608/page-103.png)

## Page 104 / 140

```text
                                             -   Workflows & Workspaces : versionning de contenus,
                                                 brouillons, prévisualisation, publication contrôlée selon
                                                 rôles et permissions
                                             -   SEO intégré : balises méta, titres SEO, sitemaps XML,
                                                 onglets SEO/Social dans les propriétés de page
                                             -   Media & Document Management : gestion centralisée des
                                                 fichiers (images, documents), réutilisation sur plusieurs
                                                 sites
                                             -   Site Management : Scheduler, journalisation,
                                                 configuration par TypoScript
                                             -   Sécurité: gestion fine des permissions utilisateurs/groupes
                                             -   Compatibilité base de données : support MySQL,
                                                 PostgreSQL
                                             •
Canal d’acquisition                          Projet (nouveau site)
```

```text
Type                                         Générique
Niveau de gamme                              Pas applicable
```

```text
Conditions
Obtention du produit                         Pas de Pré-requis
```

```text
Mise en œuvre                                La mise en œuvre de TYPO3 dépend des demandes spécifiques
                                             de chaque projet.
Utilisation (CGUP)                           TYPO3 CMS est l’outil de mise en ouvre d’une solution de site
                                             intranet ou internet de l’Etat de Vaud. Il n’y a à ce jour pas
                                             d’équivalent à l’Etat de Vaud
Service                                      Accompagnement : RSI, BIC
```

```text
Documentation
Plaquette du produit                         N/A
Documentation                                https://intranet.etat-de-
                                             vaud.ch/themes/communication/internet-
                                             intranettypo3/contributrices-et-contributeurs/formation-
                                             initiale/
```

## Page 105 / 140

##### 6.4.17 Wiki Projets ACV

```text
Caractéristiques
Code produit
Nom du produit                              Wiki Projets ACV
Acronyme du produit
Synonyme(s) du nom du produit               Confluence
Tags                                        Wiki, Confluence, collaboration
Description                                 Le produit permet aux Entités Bénéficiaires de disposer d’un
                                            ou plusieurs espaces sécurisés sur le Wiki Projet ACV avec les
                                            fonctionnalités suivantes :
```

- Création d’une arborescence de pages web, ajout et
modification simple du contenu à l’aide de l’éditeur de
texte intégré.
- Ajout simplifié et assisté de liens hypertextes entre les
pages afin de créer un contenu plus dynamique. Les
liens ne sont pas affectés par les déplacements et
renommages de pages.
- Ajout d’images et de fichiers bureautiques avec
affichage possible dans les pages grâce aux
visionneuses des formats bureautiques courants (Word,
Excel, Powerpoint, PDF)
- Macros qui permettent d’automatiser la gestion du
contenu (ex. : sommaires automatiques), d’améliorer
l’affichage (ex. : cadres) ou d’étendre les
fonctionnalités (ex. : rapports).
- Modèles de pages permettant par exemple de saisir des
notes de séance. Possibilité de créer des modèles
spécifiques à l’espace
- Historique de modification des pages permettant de
facilement visualiser ce qui a changé entre deux
versions et permettant un retour arrière si nécessaire
- Export des pages au format Word, PDF ou HTML

Visuel de référence (page originale 105, y compris les couleurs et figures) :

![Page 105 — DSI-03.2-1608](assets/DSI-03.2-1608/page-105.png)

## Page 106 / 140

- Commentaires dans le corps du texte (comme les
révisions Word) ou en bas de la page (comme un forum
de discussion)
- Création d’entrée de Blog (pages classées par date)
- Gestion de tâches
- Calendriers de groupe
- Notifications par courriel
- Accès sécurisé via les plateformes IAM Intranet et
Internet Accès gérés directement par l’entité
bénéficiaire
Ces fonctionnalités offrent plusieurs possibilités d’applications
pratiques, telles que :

```text
                                                    •    Base de connaissances : partager les bonnes pratiques
                                                         et les connaissances d’un service
                                                    •    Procédures : documenter et rendre accessible les
                                                         procédures internes ou qualité
                                                    •    Élaborer à plusieurs le contenu d’un document qui
                                                         sera ensuite finalisé ou pas dans Word
                                                    •    Notes de séances : rédiger, communiquer et suivre les
                                                         actions identifiées en séances
                                                    •    Informations    à    diffuser :      communiquer       des
                                                         informations aux collègues
                                                    •    Pilotage d’un projet : rassembler les informations
                                                         relatives à un projet (documents de travail, séances,
                                                         calendriers, tableaux de bord, etc.)
                                                    •    Foires aux questions : pour décharger les experts du
                                                         temps de réponse aux questions les plus fréquentes
                                                    •Documentation : par exemple pour une application
                                                     informatique.
Références                                     Nombreuses dont DGNSI.
Public cible                                   Entités bénéficiaires.
Produits similaires                            Produits équivalents disponibles sur le marché mais n’étant
                                               pas au catalogue :
                                                   - XWiki
                                                   - Notion
                                                   - Elite
                                               Si une entité bénéficiaire demande l’un de ces produits, lui
                                               indiquer que :
                                                    •    Cette solution similaire n’est pas dans le catalogue
                                                         des produits
```

## Page 107 / 140

```text
                                                   • Le produit Wiki Projets ACV a le même périmètre
                                                     fonctionnel. Il a fait l’objet d’une analyse de sécurité,
                                                     de protection et d’intégration dans le SI ACV. Son
                                                     obsolescence technologique est anticipée. Dans ce
                                                     contexte, c’est le produit Wiki Projets ACV qui a été
                                                     retenu dans le catalogue des produits.
                                              Le produit Wiki Projets ACV est donc proposé comme réponse
                                              à la demande de l’entité bénéficiaire.
 Produits comparables                         N/A
 Bénéfices, valeur
                                                   •    Permet de collaborer entre collègues d’un même
                                                        service ou de services différents, ou avec des
                                                        partenaires hors de l’Etat de Vaud disposant d’un
                                                        compte IAM (communes, polices municipales, autres
                                                        cantons, etc.)
```

- Idéal pour des contenus à consulter à l’écran, ne
nécessitant pas de mise en forme officielle, et
permettant à plusieurs personnes d’interagir.

- Facilité et rapidité d’utilisation permettant une mise à
jour plus régulière et plus fréquente des contenus

- Contenu sécurisé, consultable uniquement par un
ensemble de personnes identifiées nommément.

```text
 Engagements                                  N/A
```

```text
Interopérabilité
 Composition                                  N/A
 Produits connexes                            Facultatif :
                                              Atlassian Jira
```

```text
Classification
 RSI Porteur                                  Christophe Berney
 Fonction/Arborescence                        Collaboration
 fonctionnelle
 Canal d’acquisition                          La demande de l’entité bénéficiaire doit être adressée à son
                                              Chargé d’Affaire DGNSI qui créera un cas JIRA. Les
                                              informations à fournir sont détaillées dans la procédure ci-
                                              dessous :
```

## Page 108 / 140

```text
                                             https://dgnsiwiki.etat-de-
                                             vaud.ch/outils/dgnsiwiki/x/DQCNCg
Type                                         Générique
Niveau de gamme                              Haut de gamme
```

```text
Conditions
Obtention du produit                         Se référer à la procédure mentionnée dans le canal
                                             d’acquisition.
Mise en œuvre                                Mise à disposition du produit dans un délai de 10 jours.
Utilisation (CGUP)                           N/A
Service                                      Lors de la livraison, une séance de prise en main d’une heure
                                             est planifiée avec les Gestionnaires d’Espace du métier
```

```text
Documentation
Évolutions à 3 ans
Plaquette du produit                        N/A
Documentation                               Documentation disponible sur Wiki DGNSI :
                                            https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/zoB1Pg
                                            ainsi que sur le Wiki Projets ACV :
                                            https://www.portail.vd.ch/outils/wiki1/x/EgB7LQ
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/DQCNCg
- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/zoB1Pg
- https://www.portail.vd.ch/outils/wiki1/x/EgB7LQ

## Page 109 / 140

##### 6.4.18 Surveillance de la performance

```text
Famille de produits/solutions                 Produits mutualisés
```

```text
Type de produit/solution                      Produit métier transverse DGNSI
Macro-prestation                              Processus assurer la surveillance (ITIL)
Fiche prestation
Code produit/solution
```

```text
Produit/solution                              AppDynamics
Acronyme du produit/de la                     AppD
solution
Synonyme(s) du nom du produit                 N/A
CI Mega                                       Appdynamics
```

```text
Produit(s)/solution(s)                        Non
comparable(s)
Équivalence du marché                         Plusieurs produit équivalent existe sur le marché :
                                                  • Dynatrace
                                                  • Instana
                                                  • Zabbix
                                                  • Nagios
                                              Si une entité bénéficiaire demande l’un de ces produits, lui
                                              indiquer que :
                                                  • Cette solution similaire n’est pas dans le catalogue
                                                     des produits
                                                  • Le produit AppDynamics a le même périmètre
                                                     fonctionnel. Il a fait l’objet d’une analyse de
                                                     sécurité, de protection et d’intégration dans le SI
                                                     ACV. Son obsolescence technologique est anticipée.
                                                     Dans ce contexte, c’est le produit AppDynamics qui a
                                                     été retenu dans le catalogue des produits.
```

Visuel de référence (page originale 109, y compris les couleurs et figures) :

![Page 109 — DSI-03.2-1608](assets/DSI-03.2-1608/page-109.png)

## Page 110 / 140

Le produit AppDynamics est donc proposé comme réponse à la
demande de l’entité bénéficiaire.

```text
Description                                  Surveillance de la performance des applications
                                             Fonctionnalités principales :
                                             Surveillance
                                                  Mesure la performance des composants
                                                     d’infrastructures et applicative
                                                  Suit et gère les requêtes applicatives (Business
                                                     Transaction)
                                                  Définit les règles de santé en fonction des besoins des
                                                     GA.
                                                  Concentre les événements d’autres systèmes (outils
                                                     tiers) de surveillance
                                             Alertes et actions
                                                  Transfère les événements vers la console Operating
                                                  Gère les consignes operating
                                                  Ouvre des incidents infrastructure ainsi que des
                                                     incidents classiques
                                                  Gère les orages d’incidents (incidents multiples liés à
                                                     la même cause)
                                                  Notifie les équipes (SMS piquet)
                                                  Remédiation automatique (actions automatisées)
                                             Analyse et diagnostique
                                                  Permet le diagnostic de l’expérience utilisateur (ex :
                                                     latence)
                                                  Permet le diagnostic de l’infrastructure
                                                  Permet le diagnostic au niveau du code
                                                  Analyse les transactions à la volée
```

Surveillance applicative : La surveillance de la performance
des applications (APM) est basée sur des règles de santé
définies par les gestionnaires d’applications (GA).

Il fournit aux entités des lignes de produits et services (LPS
MET, TEC, SEC, ETN) de la DGNSI une visibilité sur l'état de la
disponibilité et de la performance de leur application.

L’outil permet de cerner rapidement la cause première du
dysfonctionnent. (Ex : Latence d’une requête sur une base de
données, identification d’une erreur de programmation, …).

AppDynamics prend en charge Java, .NET, PHP, Node.Js, C
++, Python et Go.

Surveillance infrastructure : Le produit permet la
surveillance des couches d’infrastructures du parc de la
DGNSI et remonte aux équipes techniques (PS-TEC) les

## Page 111 / 140

```text
                                                alertes en cas de dysfonctionnement. (Ex : capacités disque,
                                                mémoire, CPU, réseau…).
Composition                                     N/A
Audience                                        Entités des lignes de produits et services de la DGNSI (LPS MET,
                                                TEC, SEC, ETN).
Bénéfices, valeur                               Vision de bout en bout alliant la performance par application
                                                métier, et la disponibilité de l’infrastructure (permet des
                                                analyses ciblées sur les événements passés en vue d’y apporter
                                                des                                            améliorations).
                                                Personnalisation de tableaux de bord.
                                                Debugging : Analyse des dysfonctionnements logiciels ou
                                                matériels (code, requêtes, etc…)
Références                                      DGNSI.
Plaquette      du      produit/de         la N/A
solution
```

```text
Architecture fonctionnelle                      N/A
applicative
                                                Pour les prestataires externes, ces éléments peuvent être
                                                fournis sur simple demande à l’architecte ou lors de
                                                l’élaboration de la solution.
Évolutions prévues à 1-3 ans                    Virtualisation de l’infrastructure.
                                                Réévaluation du produit aux environs de 2027 (L’éditeur Cisco
                                                prévoit de fusionner les produits Splunk et AppD en un seul).
```

```text
CGUP (conditions générales                      Cas d’usage standard :
d’utilisation du produit)
                                                Supervision des infrastructures et des applications hébergées
                                                par la DGNSI.
                                                Les langages pris en compte sont ceux portés officiellement
                                                par le produit.
                                                Hors périmètre d’utilisation :
                                                Solutions hébergées en dehors de la DGNSI.
                                                Conditions d’usage du produit :
                                                L’analyse des services et de leur performance en temps réel
                                                se font par AppD.
                                                L’analyse, via des évènements, se fait par Splunk.
                                                Modalités de vérification :
                                                Installation et configuration de base automatique des agents
                                                machine par défaut.
                                                Limitation du produit vs le produit du marché :
```

## Page 112 / 140

```text
                                               N/A
Prérequis                                      Selon les prérequis définis par l’éditeur pour l’installation de
                                               l’agent App Dynamics.
Prestations et produits liés                   Obligatoire(s) :
                                               N/A
                                               Facultatif(s) :
                                               N/A
Prestations connexes                           N/A
```

```text
Engagements                                    Formation, accompagnent et mise en forme basic.
                                               Lien vers la page wiki d'information
Marche à suivre                                Demande de service EasyVista (Nouvelle demande de
                                               changement, Monitoring et surveillance, APPD: Gestion d'un
                                               regroupement applicatif AppDynamics).
                                               Contacter le GA pour l’accompagnement et la mise en place.
Livraison                                      L’agent machine est disponible dès l’installation du serveur.
                                               L’agent application suit le cycle de la demande EasyVista.
Procédure de mise en œuvre                     N/A
```

```text
Documentation complémentaire                   Lien vers la page wiki d'information
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/CMMON/pages/868319536/Surveillance+de+la+performance+des+applications+AppDynamics

## Page 113 / 140

##### 6.4.19 GITAM (Gestion Industrialisée des Terminaux et Applications

Mobiles)

```text
Famille de                     Environnement de travail numérique
produits/solutions
Type                     de Produit transverses
produit/solution
Macro-prestation               Communication
Fiche prestation
Code produit/solution
```

```text
Produit/solution               GITAM
Acronyme              du Gestion Industrialisée des Terminaux et Applications Mobiles
produit/de la solution
Synonyme(s) du nom du N/A
produit
CI Mega                        GITAM
```

```text
Produit(s)/solution(s)         JAMF pour la gestion de configuration des MacOS.
comparable(s)
Équivalence du marché          InTune (Microsoft), MobileIron (Ivanti), Citrix Endpoint Management, …
```

```text
Description                    GITAM (basée sur WorkspaceOne d’Omnissa) se concentre sur 3 axes
                               principaux :
                                   - Il gère à distance le parc de terminaux (smartphones et tablettes)
                                      de l’ACV et les applications devant y être déployées.
                                   - Il fournit les mécanismes d’accès aux données dans l'intranet de
                                      l’État de Vaud.
                                   - Il sécurise l’information de bout en bout tout en garantissant une
                                      séparation claire entre les données personnelles et
                                      professionnelles.
```

Visuel de référence (page originale 113, y compris les couleurs et figures) :

![Page 113 — DSI-03.2-1608](assets/DSI-03.2-1608/page-113.png)

## Page 114 / 140

```text
                                 Il permet ainsi :
                                     - Le déploiement rapide et de manière contrôlée des nouveaux
                                        terminaux et applications mobiles.
                                     - La mise à disposition de terminaux fiabilisés, sécurisés et à
                                        jour sur lesquels ils peuvent travailler sans contrainte.
                                     - De répondre à ses objectifs de sécurisation et de mutualisation en
                                        supervisant et en gardant la maîtrise des terminaux mobiles.
                                     - La réduction des coûts d’administration et d’exploitation par
                                        terminal.
                                     - Une harmonisation de la gestion des terminaux mobiles aux seins
                                        de l’ACV.
Composition                      GITAM Gateway basé sur UAG (Unified Access Gateway)
Audience                         Toutes les entités de l’État, dont le terminal mobile a été fourni par la
                                 DGNSI et qui souhaitent accéder à de la donnée non-publique.
Bénéfices, valeur                   - Simplification de la mise en service des terminaux pour les
                                        utilisateurs
                                    - Gestions des terminaux à distance
                                    - Distribution des applications à distance
                                    - Séparation entre espace privé et professionnel
                                    - Sécurisation des données professionnelles
                                    - Accès aux applications web sur l’intranet
                                    - Accès pour les clients lourd par micro-vpn aux ressources internes
                                        de l'ACV
                                    - Intégration SSO entre IAM et espace professionnel
                                    - Facilite la gestion des licences
```

```text
Références                       Toutes les entités de l’État, dont le terminal mobile a été fourni par la
                                 DGNSI et qui accèdent à de la donnée non-publique.
                                 Cela représente en 2025, plus de 4700 terminaux
Plaquette du produit/de N/A
la solution
```

```text
Architecture                     MEGA - GITAM
fonctionnelle
applicative
```

Évolutions prévues à 1- Migration vers le cloud d’Omnissa
3 ans

```text
CGUP (conditions                 Cas d’usage standard :
générales d’utilisation
                                 L'ensemble des terminaux iOS acheté par la DGNSI utilise GITAM.
du produit)
                                 Hors périmètre d’utilisation :
                                 Les périphériques mobiles non fourni par la DGNSI.
```

Liens PDF (annotations de la page) :

- https://cartomega.etat-de-vaud.ch/acv/pages/13aa1c7053d12dac.htm

## Page 115 / 140

```text
                                Conditions d’usage du produit :
                                Une chartre de bonne utilisation est à signer lors de la remise du
                                terminal.
                                Modalités de vérification :
                                N/A
Prérequis                       Nécessite un compte IAM et la mise à disposition d’un terminal mobile
Prestations et produits Obligatoire(s) :
liés
                        Commande d’un terminal mobile
                                Facultatif(s) :
                                Aucun
Prestations connexes            N/A
```

```text
Engagements                     Fournir la prestation dans les plus brefs délais dès la réception du
                                terminal.
                                Support en cas de difficulté d’utilisation.
                                Déployer, installer, mettre à jour et retirer des applications.
                                S’assurer que les terminaux mobiles soient à jour et sécurisés quand ces
                                derniers restent connectés.
                                À ce jour, le support aux utilisateurs est uniquement assuré pendant les
                                heures ouvrées des jours ouvrés ; aucun support n’est disponible le week-
                                end.
Marche à suivre                 La demande est à faire via EasyVista
Livraison                       La prestation fait suite à la livraison du terminal mobile.
Procédure de mise en Enrôlement de l’appareil
œuvre
```

```text
Documentation                   https://dgnsiwiki.etat-de-
complémentaire                  vaud.ch/outils/dgnsiwiki/spaces/MOBILITE/pages/177635343/GITAM+-
                                +Gestion+Industrialis%C3%A9e+des+Terminaux+et+Applications+Mobiles
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/MOBILITE/pages/290259061/GITAM+-+Enr%C3%B4lement+d+un+appareil
- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/MOBILITE/pages/177635343/GITAM+-+Gestion+Industrialis%C3%A9e+des+Terminaux+et+Applications+Mobiles

## Page 116 / 140

INTERNE

##### 6.4.20 REFINF

```text
Caractéristiques
Nom du produit                                   Référentiel des infrastructures
```

```text
Acronyme du produit                              REFINF
```

```text
Synonyme(s) du nom du produit                    N/A
```

```text
Tags                                             Référentiel des données géopolitiques, de nomenclatures pour la
                                                 standardisation des termes au sein de l'ACV et d'attribution du
                                                 numéro cantonal pour les tiers.
Description                                      Référentiel des données géopolitiques en Suisse, de nomenclatures
                                                 pour la standardisation des termes au sein de l'ACV et d'attribution
                                                 du numéro cantonal pour les tiers.
                                                 Concernant les États et Territoires, Canton-Districts-Communes,
                                                 Lieux d’origines, les informations proviennent de la Confédération.
                                                 Concernant les localités postales, les informations proviennent de La
                                                 Poste.
                                                 Concernant les rues-adresses-bâtiments-logements, les informations
                                                 Vaudoises proviennent du Registre cantonal des bâtiments (RCBAT)
                                                 et les informations non-vaudoises proviennent du Registre fédéral des
                                                 bâtiments et des logements (RegBL)
Références                                       ACV, communes, partenaires (Ex: CHUV)
```

```text
Versions                                         V2 Contrôle des habitants
                                                 V5 ACV
                                                 V5.1 Cyber GDA-TEP (Amiante)
                                                 V6 RCPers
Public cible                                     Développeurs des applications des SI de l’ACV, des communes ou
                                                 partenaires
Produits similaires                              Master  data Management (TIBCO                 EBX,     Semarchy,
                                                 InfoSphere, ONE) Plateforme CH I14Y
Produits comparables                             Aucun
```

```text
Produits connexes                                ESB, ESGate
```

```text
Bénéfices, valeur                                •     Un seul point d’accès des énumérations de nombreuses données
                                                       normalisées
```

Visuel de référence (page originale 116, y compris les couleurs et figures) :

![Page 116 — DSI-03.2-1608](assets/DSI-03.2-1608/page-116.png)

## Page 117 / 140

- Support du format eCH permettant une harmonisation des
échanges de données
- Accès à des données fiables (mises à jour fréquentes et
contrôlées)

```text
Classification
RSI Porteur                                     Marie-Pascale Gazeau (marie-pascale.gazeau@vd.ch)
```

Fonction/Arborescence
fonctionnelle
Importation de données selon les sources.
Définition des fréquences d'importation et
validation des données selon la source.

Normalisation et Mapping. Donner un ID unique,
Harmoniser clés et attributs, association ou
mapping des codes de la confédération et des
codes du canton

Référentiel hiérarchique. Lier les données de
manière hiérarchique (Canton – District –
Commune – Localité – Adresse - Bâtiment -
Logement)

Historisation. Gestion des versions et état
(valide, expiré) avec les dates de validité métier

Gestion des changements. Valeurs anciennes et
nouvelles, Dates d’effet des changements

Diffusion & interfaces. APIs lecture (REST
services), communication des changements

Recherche et consultation

```text
                                                 Tableau de bord de suivi. Qualité des données,
                                                 retards de mise à jour, problèmes signalés
Canal d’acquisition                             Sur demande via le RSI Métier (RSI métier s’accorde avec le RSI Socle
                                                puis contacte le GA)
Type de produit                                 Transverse
```

```text
Niveau de gamme                                 Enterprise
```

```text
Conditions
Obtention du produit                            Aucun prérequis
```

```text
Mise en œuvre                                   Délai de livraison : 1 semaine
```

## Page 118 / 140

```text
                                              Procédure d’installation : Mise à disposition de la documentation des
                                              APIs et des accès à l’environnement REFINF (configuration accès
                                              ESGate).
Utilisation (CGUP)                            N/A
```

```text
Service                                       Formation possible sur demande.
                                              Support à l’utilisation des APIs fourni.
                                              Engagement : disponibilité du système 7/7 24/24
```

```text
Documentation
Plaquette du produit                          Aucune. Produit B2B
```

```text
Documentation                                 Ref-Inf
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/95dbad2e-7b5a-4193-bfa5-15e186d468bf

## Page 119 / 140

##### 6.4.21 SIF – Système d’Information Finance

```text
Caractéristiques
Nom du produit                                SIF
Acronyme du produit                           SIF – Système d’Information Finance
Synonyme(s) du nom du produit                 SAP, S/4 HANA
Tags                                          Finances, Factures, Paiement, Encaissement, Comptabilité
Description                                   Les finances de l’État sont gérées directement dans le SIF (basé
                                              sur SAP) ou via des interfaces (les applicatifs métiers envoient
                                              leurs données à SAP).
                                              Conjointement au cœur du système, le SIF (via SAP BW) permet
                                              d’établir et de gérer le budget de l’État et de l’ensemble des
                                              services bénéficiaires.
                                              Le SIF offre les API/WebServices standards de la plateforme SAP
                                              comme la recherche de tiers, la mise en paiement, la
                                              génération           de       factures,         …         (voir :
                                              https://api.sap.com/products/SAPS4HANA/apis/packages)
Références                                    Toutes les entités de l’État
Version                                       SAP S4/HANA 2022
Public cible                                  Toutes les entités de l’État
Produits similaires                           Microsoft Dynamics 365, Oracle Cloud ERP
Produits comparables                          N/A
```

```text
Produits connexes                             N/A
Bénéfices, valeur                             La gestion des finances est centralisée dans un même outil
                                              utilisé par l’ensemble des services de l’État.
                                              Cela permet d’harmoniser les pratiques et les besoins légaux
                                              répondant aux normes comptables Suisse.
                                              Plusieurs niveaux de profils utilisateurs sont proposés afin de
                                              limiter les droits d’utilisation et de consultation.
```

Liens PDF (annotations de la page) :

- https://api.sap.com/products/SAPS4HANA/apis/packages

Visuel de référence (page originale 119, y compris les couleurs et figures) :

![Page 119 — DSI-03.2-1608](assets/DSI-03.2-1608/page-119.png)

## Page 120 / 140

```text
Classification
 RSI Porteur                                  Christophe Doguet
 Fonction/Arborescence                        Gérer les finances, la comptabilité de l’État.
 fonctionnelle
```

```text
 Canal d’acquisition                               -   Sur demande (EasyVista)
                                                   -   Projet (Point de contact SAGEFI)
```

```text
 Type                                              -   Sur étagère – toute demande de modification doit être
                                                       revue par les métiers porteurs et financée.
 Niveau de gamme                                   -   Haut de gamme
```

```text
 Conditions
 Obtention du produit                         Demande via EasyVista.
                                              Une demande doit être faite au SAGEFI pour validation des
                                              utilisateurs avec le profil associé (utilisateurs SI Finance, autre
                                              SI, usages particuliers)
                                              https://intranet.etat-de-
                                              vaud.ch/themes/metiers/finances/acces-sap-sif/?key=1-
                                              16&amp;cHash=ffa09a8b751b4749c36244754ad77fa3
 Mise en œuvre                                Le produit nécessite l’installation du SAP GUI permettant
                                              l’accès au client SAP.
 Utilisation (CGUP)                           Tous SI ou applications métier traitant de la finance ou de la
                                              comptabilité de l’État ou ayant une portée sur flux financiers
                                              ou comptables doivent utiliser ou s’interfacer au SIF.
 Service                                          - Accompagnement à la mise en œuvre
                                                  - Support et maintenance
```

```text
 Documentation
 Plaquette du produit                         N/A
 Documentation                                https://intranet.etat-de-
                                              vaud.ch/themes/metiers/finances/directives-dexecution/
                                              https://intranet.etat-de-vaud.ch/themes/metiers/achats-
                                              dal/flux-financiers/?key=1-
                                              15&amp;cHash=b33deda5d2f1ef032fac6093010b6b1d
```

Liens PDF (annotations de la page) :

- https://intranet.etat-de-vaud.ch/themes/metiers/finances/acces-sap-sif/?key=1-16&amp;cHash=ffa09a8b751b4749c36244754ad77fa3
- https://intranet.etat-de-vaud.ch/themes/metiers/finances/directives-dexecution/
- https://intranet.etat-de-vaud.ch/themes/metiers/achats-dal/flux-financiers/?key=1-15&amp;cHash=b33deda5d2f1ef032fac6093010b6b1d

## Page 121 / 140

##### 6.4.22 Produit de Centralisation et gestion des logs

```text
Famille de produits/solutions                 Produits mutualisés
```

```text
Type de produit/solution                      Produit métier transverse DGNSI
Macro-prestation                              Processus assurer la surveillance (ITIL)
Fiche prestation
Code produit/solution
```

```text
Produit/solution                              SPLUNK
Acronyme      du     produit/de         la SPLUNK
solution
Synonyme(s) du nom du produit                 N/A
CI Mega                                       SPLUNK
```

```text
Produit(s)/solution(s)                        Non
comparable(s)
Équivalence du marché                         Plusieurs produit équivalent existe sur le marché :
                                                  • Datadog
                                                  • Elastic Observability
                                                  • Graylog
                                                  • …
                                              Si une entité bénéficiaire demande l’un de ces produits, lui
                                              indiquer que :
                                                  • Cette solution similaire n’est pas dans le catalogue
                                                     des produits
                                                  • Le produit Splunk a le même périmètre fonctionnel. Il
                                                     a fait l’objet d’une analyse de sécurité, de protection
                                                     et d’intégration dans le SI ACV. Son obsolescence
                                                     technologique est anticipée. Dans ce contexte, c’est
                                                     le produit Splunk qui a été retenu dans le catalogue
                                                     des produits.
```

Visuel de référence (page originale 121, y compris les couleurs et figures) :

![Page 121 — DSI-03.2-1608](assets/DSI-03.2-1608/page-121.png)

## Page 122 / 140

Le produit Splunk est donc proposé comme réponse à la
demande de l’entité bénéficiaire.

```text
Description                                     Splunk exploite toutes sortes de données, notamment les
                                                fichiers logs de l'infrastructure des systèmes d’information de
                                                l’ACV. Les données sont indexées et mise en forme permettant
                                                des analyses pointues dans le but d'améliorer la gestion de
                                                l'exploitation informatique de l'ACV.
                                                Gestion des logs :
                                                   • Remontée des fichiers journaux (logs) dans une
                                                       infrastructure centralisée.
                                                   • Analyse des applications, utilisation adéquate des
                                                       ressources machines allouées.
                                                   • Stockage des données avec une rétention de 3 mois par
                                                       défaut.
                                                   • Mise en forme des données améliorant l’exploitation
                                                       de celles-ci.
                                                   • Sécurisation des données.
                                                   Création de rapports métier (vue synthétique sur un
                                                   problème rencontré par l’application), de tableaux de
                                                   bord (mise en évidence des erreurs récurrentes de
                                                   l’application (ex : « Error 500 »))
Composition                                     N/A
Audience                                        Entités des lignes de produits et services de la DGNSI (LPS MET,
                                                TEC, SEC, ETN).
Bénéfices, valeur                               Identifier et gérer les événements liés aux applications et de
                                                l’infrastructure.
                                                Permettre des analyses ciblées sur des événements passés en
                                                vue d’y apporter des améliorations.
                                                Réaliser des analyses de causes racines (root cause analysis).
                                                Personnaliser des tableaux de bord (ex : Votelec)
Références                                      DGNSI
Plaquette      du      produit/de         la N/A
solution
Architecture fonctionnelle                      N/A
applicative
                                                Pour les prestataires externes, ces éléments peuvent être
                                                fournis sur simple demande à l’architecte ou lors de
                                                l’élaboration de la solution.
Évolutions prévues à 1-3 ans                    Réévaluation du produit aux environs de 2027 (L’éditeur Cisco
                                                prévoit de fusionner les produits Splunk et AppD en un seul).
```

## Page 123 / 140

```text
CGUP (conditions générales                     Cas d’usage standard :
d’utilisation du produit)
                                               Centralisation des log serveurs et télécoms.
                                               Monitoring avancé de log.
                                               Hors périmètre d’utilisation :
                                               N/A
                                               Conditions d’usage du produit :
                                               L’analyse des services et de leur performance en temps réel
                                               se font par AppD.
                                               L’analyse, via des évènements, se fait par Splunk.
                                               Modalités de vérification :
                                               N/A
                                               Limitation du produit vs le produit du marché :
                                               N/A
Prérequis                                      Format des logs dans les standards du marché.
                                               Se coordonner avec le GA de ce produit pour « standardiser »
                                               au mieux le format des logs afin de simplifier leur analyse (ex :
                                               préfixer par l’objet suivi, le format de la date de relevé, …).
Prestations et produits liés                   Obligatoire(s) :
                                               N/A
                                               Facultatif(s) :
                                               Splunk Entreprise Security (SIEM)
Prestations connexes                           N/A
```

```text
Engagements                                    Formation, accompagnement et mise en forme basic.
                                               Lien vers la page wiki d'information
Marche à suivre                                Demande de service EasyVista (Nouvelle demande de
                                               changement, Monitoring et surveillance, Splunk : ajout de
                                               logs)
                                               Contacter le GA pour l’accompagnement et la mise en place.
Livraison                                      En général sous 10 jours.
Procédure de mise en œuvre                     Lien vers la page wiki d'information
```

```text
Documentation complémentaire                   Lien vers la page wiki d'information
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/spaces/CMMON/pages/531529756/Gestion+des+logs+SPLUNK

## Page 124 / 140

##### 6.4.23 Cognos

```text
Famille de produits                          Produits mutualisés
```

```text
Type de produit                              Produit transverse
Macro-prestation                             Pilotage
Code produit
Produit                                      Cognos Analytics
                                             (éditeur IBM)
Acronyme du produit
CI Mega                                      Plateforme Cognos
Plaquette du produit                         Présentation Cognos.pdf
Produits comparables                         Tableau – self-service BI, visualisation/exploration de données
                                             SAP BusinessObjects – reporting dans le monde SAP
Produits similaires                          Jasper
                                             Pentaho
                                             Microsoft PowerBI
                                             MicroStrategy
                                             Birt
                                             QlikView
Description                                  Cognos est une solution décisionnelle permettant              la
                                             production de rapports.
                                             La suite des outils Cognos est composée de :
                                             • Cognos Framework, outil de conception des data modèles
                                                 - pour développeurs BI
                                             • Cognos Cube Transformer, outil de conception de
                                                 PowerCubes - pour développeurs BI
                                             • Cognos Report Studio, environnement de développement
                                                 de rapports avancés - pour développeurs BI
                                             • Cognos Workspace Advanced, environnement web de
                                                 conception de rapports simples, pour les utilisateurs
                                                 métier avancés
                                             • Cognos PowerPlay Studio, outil de manipulation de cubes
                                                 multidimensionnels (données pré-calculées), avec de
                                                 grands volumes de données – pour les analystes
```

Liens PDF (annotations de la page) :

- https://www.jaspersoft.com/fr
- https://www.hitachivantara.com/en-us/products/data-management-analytics.html?source=pentaho-redirect
- https://powerbi.microsoft.com/fr-ch/
- https://www.microstrategy.com/fr
- https://eclipse.github.io/birt-website/
- https://www.qlik.com/fr-fr

Visuel de référence (page originale 124, y compris les couleurs et figures) :

![Page 124 — DSI-03.2-1608](assets/DSI-03.2-1608/page-124.png)

## Page 125 / 140

```text
                                              •   Cognos Server : consultation des rapports et tableaux de
                                                  bord sur un serveur web dédié
Audience                                      Entités bénéficiaires
Bénéfices                                     •  Outil décisionnel, permet aux utilisateurs du métier de
                                                 consulter des listes de données, de pilotage et
                                                 opérationnelles, sourcées sur des entrepôts de données
                                              • Listing et rapports sur les données
                                              • Reporting ad hoc
                                              • Analyses multidimensionnelles (cubes)
                                              • Export des données
                                              • Sécurisation de la publication des données
                                              • Publication des listes et cubes sur un portail dédié
Prestations et produits liés                  Obligatoire(s) :
                                              Facultatif(s) :
                                              MUT022 – Pilotage - Aide à la décision
                                              – Tableau
Prestations connexes                          Sources de données applicatives (entrepôts de données)
Engagements                                   Mise à disposition des applications dans les 5 jours (non inclus
                                              les entrepôts de données, listes et cubes)
                                              Formations à l’utilisation
                                              Support et accompagnement pour la prise en main
                                              Maintenance du produit
Marche à suivre                               Contacter l’équipe BI, le GA de Cognos ou via demandes
                                              Easyvista
Livraison                                     Demande Easyvista d’installation des applications
                                              Support et conseil en fonction des besoins, dans le cadre d’un
                                              besoin BI
Procédure de mise en œuvre
Documentation complémentaire                  Présentation Cognos.pdf
                                              IBM Cognos Analytics
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/46658858-e620-4e88-86f1-30a69d15f8cb
- https://www.ibm.com/fr-fr/products/cognos-analytics?utm_content=SRCWW&p1=Search&p4=43700068096995575&p5=p&gclid=CjwKCAiAjoeRBhAJEiwAYY3nDJlQQObvYfWd5QMzmxTOJolNeThIainRugR1AjwehIxtuCdS7qzh9hoCqooQAvD_BwE&gclsrc=aw.ds

## Page 126 / 140

##### 6.4.24 Tableau

```text
Famille de produits                          Produits mutualisés
```

```text
Type de produit                              Produit transverse
Macro-prestation                             Pilotage
Code produit
Produit                                      Tableau
                                             (éditeur Tableau Software, appartenant à SalesForce)
Acronyme du produit
CI Mega                                      Plateforme                                    Tableau :
                                             Tableau Desktop, Tableau Prep, Tableau Reader, Tableau
                                             Server
Plaquette du produit                         Présentation Tableau.pdf
Produits comparables                         IBM Cognos Analytics – reporting/reporting de masse
                                             SAP Lumira Designer – reporting dans le monde SAP
Produits similaires                          Microsoft PowerBI
                                             QlikView
Description                                  Tableau est une solution d’analyse et de visualisation
                                             de données qui permet aux utilisateurs d’explorer et
                                             d’analyser
                                             les données simplement en vue de pilotage
                                             La suite des outils Tableau est composée de :
                                             • Tableau Desktop, outil de création de visualisations
                                                     • Préparation des sources de donnée
                                                     • Exploration et visualisation de données
                                                     • Création d’ analyses
                                                     • Création de tableaux de bord interactifs
                                                     • Création de stories (présentations interactives)
                                                     • Publication des objets sur le portail Tableau Server
```

- Tableau Prep, outil de préparation de données
- Préparation de flux de données
- Combinaison de fichiers source

Liens PDF (annotations de la page) :

- https://powerbi.microsoft.com/fr-ch/
- https://www.qlik.com/fr-fr

Visuel de référence (page originale 126, y compris les couleurs et figures) :

![Page 126 — DSI-03.2-1608](assets/DSI-03.2-1608/page-126.png)

## Page 127 / 140

- Transformation des données
- Nettoyage des données
- Industrialisation des traitements de données

- Tableau Server, portail de publication des données
- Portail web collaboratif
- Partage des analyses et tableaux de bord
- Publication des sources de données
- Sécurisation des données

```text
                                              •   Tableau Reader, client mode offline
                                                      • Ouverture des visualisations créées dans Tableau
                                                         Desktop
                                                     • Permet d’emporter les données et analyses en
                                                         mode offline
Audience                                      Entités bénéficiaires et DGNSI
                                              Analystes de données, statisticiens
Bénéfices                                     • Support au self-service BI, permet aux utilisateurs du
                                                 métier d’effectuer eux-mêmes leurs analyses de données,
                                                 à partir de multiples sources de données interconnectées
                                                 (fichiers, DB, web services, etc)
                                              • Visualisations avancées, tableaux de bord
                                              • Outil      cartographique       intégré  (OpenStreetMap),
                                                 intégration d’autres standards cartographiques (GeoPortail
                                                 VD, ArcGis, etc)
                                              • Intégration de librairies R et Python
                                              • Sécurisation de la publication des données
                                              • Préparation de flux de données et de sources de données
                                                 consolidées et nettoyées
                                              • Partage et communication d’analyses, tableaux de bord
                                                 et stories sur un portail collaboratif
Prestations et produits liés                  Obligatoire(s) :
                                              Facultatif(s) :
                                              MUT022 – Pilotage - Aide à la décision
                                              – Cognos Analytics
Prestations connexes                          Sources de données applicatives (fichiers, DB, etc)
Engagements                                   Mise à disposition des applications dans les 5 jours (non inclus
                                              les sources de données et analyses/tableaux de bord)
                                              Gestion des licences
                                              Formations standards et avancées sur les outils
                                              Support et accompagnement pour la prise en main
                                              Maintenance du produit
```

## Page 128 / 140

```text
Marche à suivre                               Contacter l’équipe BI, le GA de Tableau ou via demandes
                                              Easyvista
Livraison                                     Demande      Easyvista    d’installation   des     applications
                                              Support et conseil en fonction des besoins, dans le cadre d’un
                                              besoin BI
Procédure de mise en œuvre                    Conditions à l’utilisation                des   outils   Tableau dans    la
                                              présentation Tableau.
```

```text
Documentation complémentaire                  Wiki ACV « Tableau »
```

Liens PDF (annotations de la page) :

- https://portail.etat-de-vaud.ch/outils/wiki1/pages/viewpage.action?pageId=889421851

## Page 129 / 140

INTERNE

##### 6.4.25 RCEnt

```text
Caractéristiques
Code produit
Nom du produit                                 Registre Cantonal des Entreprises
Acronyme du produit                            RCEnt
Synonyme(s) du nom du produit                  N/A
Tags                                           Entreprise, Données de référence
Description                                    Le Référentiel Cantonal des Entreprises (RCEnt) a pour but
                                               d’être le registre cantonal civil des entreprises. Il propose ainsi
                                               une source de vérité unique et cohérente concernant toutes
                                               les entreprises en relation avec le canton de Vaud.
                                               Pour se faire la solution s’alimente auprès de différentes
                                               sources de données :
                                                   • Référentiels fédéraux tels que l’IDE, la FOSC, Zefix et
                                                      le REE
                                                   • Référentiels cantonaux externes à l’ACV comme RCVD
                                                   • Référentiels cantonaux internes à l’ACV comme RCPers
                                                      et Ref-Inf
                                               RCEnt n’a pas vocation à modifier les données reçues par les
                                               différentes sources. Ces informations sont collectées sans
                                               modification puis agrégées selon des règles de priorité liées à
                                               la source, pour mettre à jour le registre et proposer une vue
                                               des entreprises tout au long de leur cycle de vie.
                                               Ces informations sont mises à disposition des autres
                                               référentiels et application de l’ACV telles que (liste non
                                               exhaustive) : SiTi, Unireg, ReqDes…
                                               En plus de maintenir le registre à jour, RCEnt donne la
                                               possibilité d’annoncer des changements aux registres fédéraux
                                               grâce à la fonctionnalité des demandes d’annonces.
Références                                     DGF + DGCS + Notariat+ + DGEP
Public cible                                      • Entités bénéficiaires
                                                  • Commune
Produits similaires                            Non ou éventuellement un MDM
```

Visuel de référence (page originale 129, y compris les couleurs et figures) :

![Page 129 — DSI-03.2-1608](assets/DSI-03.2-1608/page-129.png)

## Page 130 / 140

```text
 Produits comparables                         Non
 Bénéfices, valeur                            •  Amélioration de la qualité des données (source unique et
                                                 fiable)
                                                     o Cohérence cantonale
                                                     o Mise à jour centralisée
                                                     o Conformité fédérale
                                              • Gain d'efficacité pour l'Administration
                                                     o Automatisation des processus
                                                     o Facilitation des statistiques
                                              • Gouvernance des données unifiée
 Engagements                                  Accompagnement lors de la mise en œuvre
```

```text
Interopérabilité
 Composition                                  N/A
 Produits connexes                            SiTi
```

```text
Classification
 RSI Porteur                                   Gilles Dubey
 Fonction/Arborescence                            Obtenir le détail d’une entreprise ou d’un établissement
 fonctionnelle
                                                 Obtenir le détail d’une entreprise à la suite d’un
                                               événement
                                                  Obtenir une liste de demandes d’annonces
                                                  Valider et transmettre une demande d’annonce
 Canal d’acquisition                           Sur demande (EasyVista)
 Type                                          Sur étagère
 Niveau de gamme                               Haut de gamme
```

```text
Conditions
 Obtention du produit                        Autorisation et habilitation délivrées par la DGF
 Mise en œuvre                                    -    Délai de livraison : environ 1 mois
                                                  -    Documentation :https://dgnsiwiki.etat-de-
                                                       vaud.ch/outils/dgnsiwiki/x/5IK9Qg
 Utilisation (CGUP)                               -    L'entité tierce doit disposer d'une base légale explicite
                                                       l'autorisant à traiter et à obtenir les données de RCEnt
                                                       pour la finalité précise de son mandat public.
                                                  -    Les données obtenues ne peuvent être stockées ou
                                                       utilisées par l'entité appelante que pour la finalité
                                                       initialement prévue et légalement autorisée. Leur
                                                       réutilisation pour un autre but est interdite sans
                                                       nouvelle base légale.
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/5IK9Qg

## Page 131 / 140

```text
                                                 -    L’habilitation et l’acceptation de la DGF doivent être
                                                      obtenues pour l’accès aux données de RCEnt.
                                                 -    L'entité utilisatrice des données de RCEnt est
                                                      responsable de la sécurité de son propre système
                                                      d'information pour empêcher tout accès non autorisé
                                                      aux données récupérées de RCEnt.
                                                 -    Il est strictement interdit de diffuser, vendre ou rendre
                                                      publiques les données de RCEnt obtenues, sauf si une
                                                      disposition légale l'autorise expressément.
                                                 -    L'accès aux données de RCEnt est conditionné à
                                                      l'utilisation d'un compte technique unique (ou « user
                                                      technique ») qui est strictement lié à une seule et
                                                      unique application métier
Service                                          -    Accompagnement à la mise en œuvre
                                                 -    Support et maintenance
```

```text
Documentation
Évolutions à 3 ans                           Réflexions en cours sur l’évolution de RCEnt (RCEnt 2.0)
Plaquette du produit                         N/A
Documentation                                https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/5IK9Qg
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/5IK9Qg

## Page 132 / 140

INTERNE

##### 6.4.26 RCPers

```text
Caractéristiques
Code produit
Nom du produit                                 Registre Cantonal des Personnes
Acronyme du produit                            RCPers
Synonyme(s) du nom du produit                  N/A
Tags                                           Personne physique, PP, Données de référence
Description                                    Le référentiel RCPers (Registre cantonal des personnes) est
                                               une agrégation des registres des contrôles des habitants
                                               vaudois et contient la totalité de la population vaudoise (toute
                                               personne domiciliée dans le canton de Vaud, qu'il s'agisse d'une
                                               résidence principale ou secondaire). L'accès au RCPers et à ses
                                               données est régi par les lois suivantes :
                                                   • Loi sur le contrôle des habitants (LCH 201)
                                                   • Loi sur l'harmonisation des registres (LHR 431.02)
                                                   • Loi vaudoise d'application sur l'harmonisation des
                                                      registres (LVLHR 201)
                                               L'accès aux données des personnes dans le RCPers est soumis
                                               à une autorisation préalablement délivrée par la Direction
                                               Générale de la Fiscalité (DGF)
Références                                     La quasi-totalité des services de l’État + CHUV + SERAFE +
                                               Communes + OFS + etc.
Public cible                                      • Entités bénéficiaires
                                                  • Commune
Produits similaires                            Non ou éventuellement un MDM
Produits comparables                           Non
Bénéfices, valeur                              •    Amélioration de la qualité des données (source unique et
                                                    fiable)
                                                        o Cohérence cantonale
                                                        o Mise à jour centralisée
                                                        o Conformité fédérale
                                               •    Gain d'efficacité pour l'Administration
                                                        o Automatisation des processus
                                                        o Facilitation des statistiques
```

Visuel de référence (page originale 132, y compris les couleurs et figures) :

![Page 132 — DSI-03.2-1608](assets/DSI-03.2-1608/page-132.png)

## Page 133 / 140

- Gouvernance des données unifiée

```text
 Engagements                                  Accompagnement lors de la mise en œuvre
```

```text
Interopérabilité
 Composition                                  N/A
 Produits connexes                            SiTi
```

```text
Classification
 RSI Porteur                                   Gilles Dubey
 Fonction/Arborescence                         Recherche de personne
 fonctionnelle
                                               Consultation des données de bases
                                               Consultation des données étendues
                                               Abonnement aux annonces de mises à jour
 Canal d’acquisition                           Sur demande (EasyVista)
 Type                                          Sur étagère
 Niveau de gamme                               Haut de gamme
```

```text
Conditions
 Obtention du produit                        Autorisation et habilitation préalablement délivrées par la DGF
 Mise en œuvre                                    -    Délai de livraison : environ 1 mois
                                                  -    Documentation :https://dgnsiwiki.etat-de-
                                                       vaud.ch/outils/dgnsiwiki/x/5IK9Qg
 Utilisation (CGUP)                               -    L'entité tierce doit disposer d'une base légale explicite
                                                       l'autorisant à traiter et à obtenir les données pour la
                                                       finalité précise de son mandat public.
                                                  -    Les données obtenues ne peuvent être stockées ou
                                                       utilisées par l'entité appelante que pour la finalité
                                                       initialement prévue et légalement autorisée. Leur
                                                       réutilisation pour un autre but est interdite sans
                                                       nouvelle base légale.
                                                  -    L’habilitation et l’acceptation de la DGF doivent être
                                                       obtenues pour l’accès aux données de RCPers.
                                                  -    L'entité utilisatrice des données RCPers est responsable
                                                       de la sécurité de son propre système d'information pour
                                                       empêcher tout accès non autorisé aux données
                                                       récupérées de RCPers.
                                                  -    Il est strictement interdit de diffuser, vendre ou rendre
                                                       publiques les données du RCPers, sauf si une disposition
                                                       légale l'autorise expressément.
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/5IK9Qg

## Page 134 / 140

```text
                                                 -    L'accès aux données de RCPers est conditionné à
                                                      l'utilisation d'un compte technique unique (ou « user
                                                      technique ») qui est strictement lié à une seule et
                                                      unique application métier
Service                                          -    Accompagnement à la mise en œuvre
                                                 -    Support et maintenance
```

```text
Documentation
Évolutions à 3 ans                           Réflexions en cours sur l’évolution de RCPers (RCPers 2.0)
Plaquette du produit                         N/A
Documentation                                https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/5IK9Qg
```

Liens PDF (annotations de la page) :

- https://dgnsiwiki.etat-de-vaud.ch/outils/dgnsiwiki/x/5IK9Qg

## Page 135 / 140

INTERNE

##### 6.4.27 REFINF

```text
Caractéristiques
Nom du produit                                   Référentiel des infrastructures
```

```text
Acronyme du produit                              REFINF
```

```text
Synonyme(s) du nom du produit                    N/A
```

```text
Tags                                             Référentiel des données géopolitiques, de nomenclatures pour la
                                                 standardisation des termes au sein de l'ACV et d'attribution du
                                                 numéro cantonal pour les tiers.
Description                                      Référentiel des données géopolitiques en Suisse, de nomenclatures
                                                 pour la standardisation des termes au sein de l'ACV et d'attribution
                                                 du numéro cantonal pour les tiers.
                                                 Concernant les États et Territoires, Canton-Districts-Communes,
                                                 Lieux d’origines, les informations proviennent de la Confédération.
                                                 Concernant les localités postales, les informations proviennent de La
                                                 Poste.
                                                 Concernant les rues-adresses-bâtiments-logements, les informations
                                                 Vaudoises proviennent du Registre cantonal des bâtiments (RCBAT)
                                                 et les informations non-vaudoises proviennent du Registre fédéral des
                                                 bâtiments et des logements (RegBL)
Références                                       ACV, communes, partenaires (Ex: CHUV)
```

```text
Versions                                         V2 Contrôle des habitants
                                                 V5 ACV
                                                 V5.1 Cyber GDA-TEP (Amiante)
                                                 V6 RCPers
Public cible                                     Développeurs des applications des SI de l’ACV, des communes ou
                                                 partenaires
Produits similaires                              Master  data Management (TIBCO                 EBX,     Semarchy,
                                                 InfoSphere, ONE) Plateforme CH I14Y
Produits comparables                             Aucun
```

```text
Produits connexes                                ESB, ESGate
```

```text
Bénéfices, valeur                                •     Un seul point d’accès des énumérations de nombreuses données
                                                       normalisées
```

Visuel de référence (page originale 135, y compris les couleurs et figures) :

![Page 135 — DSI-03.2-1608](assets/DSI-03.2-1608/page-135.png)

## Page 136 / 140

- Support du format eCH permettant une harmonisation des
échanges de données
- Accès à des données fiables (mises à jour fréquentes et
contrôlées)

```text
Classification
RSI Porteur                                     Marie-Pascale Gazeau (marie-pascale.gazeau@vd.ch)
```

Fonction/Arborescence
fonctionnelle
Importation de données selon les sources.
Définition des fréquences d'importation et
validation des données selon la source.

Normalisation et Mapping. Donner un ID unique,
Harmoniser clés et attributs, association ou
mapping des codes de la confédération et des
codes du canton

Référentiel hiérarchique. Lier les données de
manière hiérarchique (Canton – District –
Commune – Localité – Adresse - Bâtiment -
Logement)

Historisation. Gestion des versions et état
(valide, expiré) avec les dates de validité métier

Gestion des changements. Valeurs anciennes et
nouvelles, Dates d’effet des changements

Diffusion & interfaces. APIs lecture (REST
services), communication des changements

Recherche et consultation

```text
                                                 Tableau de bord de suivi. Qualité des données,
                                                 retards de mise à jour, problèmes signalés
Canal d’acquisition                             Sur demande via le RSI Métier (RSI métier s’accorde avec le RSI Socle
                                                puis contacte le GA)
Type de produit                                 Transverse
```

```text
Niveau de gamme                                 Enterprise
```

```text
Conditions
Obtention du produit                            Aucun prérequis
```

## Page 137 / 140

```text
Mise en œuvre                                 Délai de livraison : 1 semaine
                                              Procédure d’installation : Mise à disposition de la documentation des
                                              APIs et des accès à l’environnement REFINF (configuration accès
                                              ESGate).
Utilisation (CGUP)                            N/A
```

```text
Service                                       Formation possible sur demande.
                                              Support à l’utilisation des APIs fourni.
                                              Engagement : disponibilité du système 7/7 24/24
```

```text
Documentation
Plaquette du produit                          Aucune. Produit B2B
```

```text
Documentation                                 Ref-Inf
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/95dbad2e-7b5a-4193-bfa5-15e186d468bf

## Page 138 / 140

INTERNE

##### 6.4.28 SITI

```text
Caractéristiques
Nom du produit                                   Système d’identification des tiers
```

```text
Acronyme du produit                              SITI
```

```text
Synonyme(s) du nom du produit                    N/A
```

```text
Tags                                             Référentiel des tiers ; personnes morales et physiques, RCPers. RCEnt
```

```text
Description                                      SiTi (Système d'identification des tiers) est le point d'accès vers les
                                                 registres cantonaux de données RCPers (personnes physiques) et le
                                                 RCEnt (personnes morales). L’accès est offert via un portail
                                                 comportant un moteur de recherche ou via des Interfaces de type
                                                 Web services. Il est également possible de réaliser des demandes
                                                 d'annonces à destination du registre IDE ou REE (registre des
                                                 entreprises et établissements fédéral) via RCEnt.
Références                                       ACV, communes, partenaires (Ex: CHUV)
```

```text
Version                                          V1
```

```text
Public cible                                     Portail : Collaborateurs autorisés de l’ACV et des communes
                                                 Web services : Développeurs des applications des SI de l’ACV, des
                                                 communes ou partenaires
Produits similaires                              Master data Management (TIBCO EBX, Semarchy, InfoSphere, ONE)
```

```text
Produits comparables                             Aucun
```

```text
Produits connexes                                ESB, ESGate
```

```text
Bénéfices, valeur                                •      Un seul point d’accès des tiers vaudois
                                                 •      Accès à des données fiables (mises à jour fréquentes et
                                                        contrôlées)
```

Classification

```text
RSI Porteur                                      Marie-Pascale Gazeau (marie-pascale.gazeau@vd.ch)
```

Visuel de référence (page originale 138, y compris les couleurs et figures) :

![Page 138 — DSI-03.2-1608](assets/DSI-03.2-1608/page-138.png)

## Page 139 / 140

```text
Fonction/Arborescence                          Importation de données selon les sources.
fonctionnelle                                  Définition des fréquences d'importation et
                                               validation des données selon la source.
                                               Normalisation et Mapping. Donner un ID unique,
                                               Harmoniser clés et attributs, association ou
                                               mapping des codes de la confédération et des
                                               codes du canton
                                               Référentiel hiérarchique. Lier les données de
                                               manière hiérarchique (Personne morale –
                                               Personnes physiques)
                                               Historisation. Gestion des versions et état
                                               (valide, expiré) avec les dates de validité métier
                                               Gestion des changements. Valeurs anciennes et
                                               nouvelles, Dates d’effet des changements
                                               Diffusion & interfaces. APIs lecture (REST
                                               services), communication des changements.
                                               Recherche et consultation
                                               Via web services ou portail web.
                                               Tableau de bord de suivi. Qualité des données,
                                               retards de mise à jour, problèmes signalés
Canal d’acquisition                           Sur demande via EasyVista pour l’accès au Portail
                                              Demande au RSI puis au GA pour l’accès aux web services
Type de produit                               Transverse
```

```text
Niveau de gamme                               Enterprise
```

Conditions

```text
Obtention du produit                          L'accès à SiTi est soumis à une autorisation préalablement délivrée
                                              par la Direction Générale de la Fiscalité (DGF). Cette autorisation est
                                              conjointe à une autorisation au RCPers et/ou au RCEnt
Mise en œuvre                                 Web services
                                              Délai de livraison : 1 semaine
                                              Procédure d’installation : Mise à disposition de la documentation des
                                              APIs et des accès à l’environnement SITI (configuration accès
                                              ESGate).
Utilisation (CGUP)                            N/A
```

```text
Service                                       Formation possible sur demande.
                                              Support à l’utilisation des APIs fourni.
                                              Engagement : disponibilité du système 7/7 24/24
```

Documentation

## Page 140 / 140

```text
Plaquette du produit                        Aucune. Produit B2B
```

```text
Documentation                               SiTi
```

Liens PDF (annotations de la page) :

- fred://930d2fd4-4be5-4f70-9dec-5d1e8ba13851/browse/id/workspace/SpacesStore/ec09788f-3e30-4342-9526-c1f4c0b7f36d
