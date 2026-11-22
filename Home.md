# Système d’Alerte IoT – Détection de Fumée

> **Discussion & validation :** [Accéder à la page de discussion](../issues/1) | **Navigation :** [[Carte de navigation|Carte-de-Navigation]]

<!-- INFOBOX (Exigence 8) -->
<table align="right" width="310">
  <tr><th colspan="2">📋 Fiche Technique du Projet</th></tr>
  <tr><td><b>Projet</b></td><td>Alerte IoT Fumée</td></tr>
  <tr><td><b>Groupe</b></td><td>Groupe 3 – IMSI</td></tr>
  <tr><td><b>Matériel</b></td><td>ESP32, Capteur MQ-2</td></tr>
  <tr><td><b>Protocole</b></td><td>Wi-Fi / MQTT</td></tr>
  <tr><td><b>Stockage</b></td><td>SQLite / PostgreSQL</td></tr>
  <tr><td><b>Statut</b></td><td>🟢 En cours de validation</td></tr>
  <tr><td><b>Catégorie</b></td><td>[[Catégorie : Accueil|Carte-de-Navigation]]</td></tr>
</table>

## Sommaire
1. [Présentation générale](#présentation-générale)
2. [Objectifs du projet](#objectifs-du-projet)
3. [Architecture du système](#architecture-du-système)
4. [Équipe projet](#équipe-projet)
5. [Accès rapide aux pages](#accès-rapide-aux-pages)

---

## Présentation générale
Ce projet vise à concevoir un système IoT capable de détecter en temps réel la présence de fumée ou de gaz inflammables dans une pièce et de déclencher une alerte locale (buzzer/LED) et distante (notification web/mobile ou e-mail) tout en journalisant chaque événement dans une base de données.

## Objectifs du projet
* Détecter un dépassement de seuil critique (**300 ppm**) via un capteur **MQ-2**.
* Transmettre les mesures de façon fiable via **MQTT** sur réseau Wi-Fi.
* Afficher l'état en temps réel sur un tableau de bord et historiser les alertes en base de données.
* Maintenir une documentation technique structurée, modulaire et traçable via GitHub Wiki.

## Architecture du système
```mermaid
flowchart LR
    A[Capteur MQ-2] --> B[ESP32 DevKit v1]
    B -->|Wi-Fi / MQTT| C[Broker MQTT]
    C --> D[(Base de données)]
    C --> E[Interface Web / Mobile]
    E --> F[Alerte Notification / E-mail]
```

## Équipe projet
| Membre | Rôle | Pages assignées |
| :--- | :--- | :--- |
| **Mohamed** | Chef de projet / Intégration | [[Accueil|Home]], [[Template-Module]], [[Carte-de-Navigation]], Validation |
| **[mohamed]** | Responsable Matériel | [[Module 1 : Capteur|Module-1-Capteur-Acquisition]], Schémas électriques |
| **[benachenhou]** | Responsable Réseau IoT | [[Module 2 : Communication IoT|Module-2-Communication-IoT]], Code source |
| **[Membre aissa]** | Responsable Interface & QA | [[Module 3 : Interface|Module-3-Interface-Utilisateur]], [[Tests-et-Validations]] |

## Accès rapide aux pages
* **Modules techniques :** [[Module 1|Module-1-Capteur-Acquisition]] · [[Module 2|Module-2-Communication-IoT]] · [[Module 3|Module-3-Interface-Utilisateur]] · [[Catégorie Modules|Categorie-Modules]]
* **Documentation :** [[Cahier des charges & Schémas|Documentation-Cahier-des-charges]] · [[Modèle de module|Template-Module]]
* **Qualité & Suivi :** [[Tests et validations|Tests-et-Validations]] · [[Bilan du projet|Bilan-du-Projet]] · [[Carte de navigation|Carte-de-Navigation]]
