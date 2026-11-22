# Carte de Navigation du Wiki

> **Retour :** [[Accueil|Home]] | **Validation :** [Page de discussion](../issues/1)

## Vue d'ensemble des relations entre pages

```mermaid
graph TD
    Home[Accueil du Projet] --> Mod[Catégorie : Modules techniques]
    Home --> Doc[Catégorie : Documentation]
    Home --> QA[Catégorie : Tests et validations]
    Home --> Bilan[Bilan du projet]

    Mod --> M1[Module 1 : Capteur et acquisition]
    Mod --> M2[Module 2 : Communication IoT]
    Mod --> M3[Module 3 : Interface utilisateur]
    Mod --> Tpl[Modèle : Template-Module]

    Doc --> CDC[Cahier des charges et schémas]
    Doc --> Code[Code source GitHub]

    QA --> Scen[Scénarios de test]
    QA --> Res[Résultats et captures]

    M1 -.-> M2
    M2 -.-> M3
    M3 -.-> Scen
```

## Index complet par catégories
* **Catégorie : Modules techniques** ([[Categorie-Modules]])
  * [[Module 1 : Capteur et acquisition|Module-1-Capteur-Acquisition]]
  * [[Module 2 : Communication IoT|Module-2-Communication-IoT]]
  * [[Module 3 : Interface utilisateur|Module-3-Interface-Utilisateur]]
  * [[Modèle de page Module|Template-Module]]
* **Catégorie : Documentation**
  * [[Cahier des charges et schémas électriques|Documentation-Cahier-des-charges]]
* **Catégorie : Tests et validations**
  * [[Tests et validations|Tests-et-Validations]]
  * [[Bilan du projet et traçabilité|Bilan-du-Projet]]
