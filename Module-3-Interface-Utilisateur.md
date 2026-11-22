# Module 3 : Interface utilisateur et persistance

> **Catégorie :** `Modules techniques` ([[Catégorie : Modules|Categorie-Modules]]) | **Retour :** [[Accueil|Home]] | **Validation :** [Page de discussion](../issues/1)

## 1. Métadonnées
| Champ | Valeur |
| :--- | :--- |
| **Identifiant** | `MOD-03` |
| **Responsable** | @[Membre4] |
| **Version** | `v1.0` |
| **Statut** | 🟢 Validé |
| **Dépendances** | Consomme [[Module 2 : Communication IoT|Module-2-Communication-IoT]] |

## 2. Rôle et périmètre
Ce module souscrit aux topics MQTT, enregistre chaque événement dans une base de données relationnelle (**SQLite** / **PostgreSQL**), affiche l'état des capteurs sur un tableau de bord web et envoie les notifications d'urgence par e-mail ou notification push.

## 3. Spécifications techniques
* **Entrées :** Messages JSON reçus via souscription MQTT sur `iot/fumee/#`.
* **Code associé :** [`src/mqtt_listener.py`](../blob/main/src/mqtt_listener.py)
* **Stockage (Base de données) :** Table `events` structurée comme suit :

| Colonne | Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER PK` | Identifiant unique de l'événement |
| `device_id` | `TEXT` | Identifiant du capteur ESP32 |
| `smoke_ppm` | `INTEGER` | Concentration mesurée en ppm |
| `is_alert` | `BOOLEAN` | Indique si le seuil d'alerte a été franchi |
| `created_at` | `DATETIME` | Horodatage UTC de réception |

* **Sorties :**
  * Tableau de bord web temps réel (jauge ppm, indicateur Vert/Rouge, historique des 50 dernières alertes).
  * Envoi d'un e-mail d'alerte via SMTP avec délai anti-spam (1 e-mail max toutes les 5 minutes tant que l'alerte reste active).

## 4. Tests associés
* Voir le scénario `TC-04` dans [[Tests et validations|Tests-et-Validations]].

---
*Navigation : [[Module 2|Module-2-Communication-IoT]] · [[Tests et validations|Tests-et-Validations]] · [[Carte de navigation|Carte-de-Navigation]]*
