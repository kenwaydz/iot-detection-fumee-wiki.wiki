# Bilan du projet et traçabilité Wiki

> **Catégorie :** `Tests et validations` | **Retour :** [[Accueil|Home]] | **Validation :** [Page de discussion](../issues/1)

## 1. Bilan technique
La documentation collaborative du système d'alerte IoT a permis d'unifier l'architecture matérielle (MQ-2 / ESP32), réseau (MQTT) et logicielle (SQLite et notifications) autour d'un modèle unique (`Template-Module`) garantissant l'homogénéité des fiches techniques.

* **Points forts :** structuration modulaire, schémas Mermaid versionnés en texte, séparation claire entre acquisition, transport et interface.
* **Pistes d'amélioration :** chiffrement MQTT TLS, support multi-pièces et alimentation de secours sur batterie LiPo.

## 2. Analyse de l'historique des contributions (Exigence 6)
L'onglet **Revisions** de GitHub Wiki a permis de suivre précisément l'évolution de chaque page et d'attribuer les modifications par contributeur.

| Page analysée | Révisions | Contributeurs | Évolution majeure identifiée via *Compare Revisions* |
| :--- | :--- | :--- | :--- |
| [[Home]] | 3 | Belkhir Mohamed, Benachenhou Abdelkarim | Ajout de l'Infobox, du schéma Mermaid et mise à jour de l'équipe |
| [[Module-1-Capteur-Acquisition]] | 3 | Benachenhou Abdelkarim, Mohamed | Ajout du pont diviseur 5V/3,3V et précision du seuil à 300 ppm suite à la revue |
| [[Module-2-Communication-IoT]] | 2 | @[Membre3], Mohamed | Passage du topic d'alerte en `QoS 1` et ajout du diagramme de séquence |
| [[Tests-et-Validations]] | 2 | @[Membre4], @[Membre3] | Complétion des résultats mesurés (`TC-01` à `TC-04`) |

## 3. Processus de validation collaborative (Exigence 5)
Toutes les modifications critiques ont fait l'objet d'une revue asynchrone dans l'issue dédiée : [Validation Wiki (#1)](../issues/1), permettant de tracer les demandes de correction avant de passer le statut des modules à `🟢 Validé`.

---
*Navigation : [[Accueil|Home]] · [[Carte de navigation|Carte-de-Navigation]]*
