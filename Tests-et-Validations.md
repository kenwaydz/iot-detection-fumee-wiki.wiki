# Tests et validations

> **Catégorie :** `Tests et validations` | **Retour :** [[Accueil|Home]] | **Validation :** [Page de discussion](../issues/1)

## 1. Scénarios de test
| ID | Module ciblé | Scénario | Résultat attendu | Résultat observé | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-01` | [[Module 1|Module-1-Capteur-Acquisition]] | Air ambiant normal (sans fumée) | Mesure stable sous 100 ppm, aucune alerte | 68 ppm en moyenne, statut Normal | ✅ Réussi |
| `TC-02` | [[Module 1|Module-1-Capteur-Acquisition]] | Exposition à une source de fumée | Dépassement du seuil 300 ppm et activation buzzer | Pic à 490 ppm, buzzer actif en 2,1 s | ✅ Réussi |
| `TC-03` | [[Module 2|Module-2-Communication-IoT]] | Publication MQTT lors de l'alerte | Payload JSON reçu sur `iot/fumee/salle1/alertes` | Message reçu sur le broker en 0,4 s | ✅ Réussi |
| `TC-04` | [[Module 3|Module-3-Interface-Utilisateur]] | Réception alerte + journalisation | Ligne insérée en BDD + e-mail d'alerte envoyé | Enregistré en SQLite + mail reçu en 3,2 s | ✅ Réussi |

## 2. Résultats et captures de validation
* **Temps de réponse moyen bout-en-bout :** `3,6 secondes` (conforme à la contrainte `BF-02` fixée sous 5 s).
* **Captures d'écran :** *(Pour ajouter une capture dans GitHub Wiki, glissez-déposez votre image dans un commentaire de l'[Issue #1](../issues/1) afin d'obtenir son URL GitHub, puis collez la balise Markdown `![Capture](URL)` ici).*

---
*Navigation : [[Accueil|Home]] · [[Bilan du projet|Bilan-du-Projet]] · [[Carte de navigation|Carte-de-Navigation]]*
