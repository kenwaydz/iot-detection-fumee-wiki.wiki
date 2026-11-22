# Module 2 : Communication IoT

> **Catégorie :** `Modules techniques` ([[Catégorie : Modules|Categorie-Modules]]) | **Retour :** [[Accueil|Home]] | **Validation :** [Page de discussion](../issues/1)

## 1. Métadonnées
| Champ | Valeur |
| :--- | :--- |
| **Identifiant** | `MOD-02` |
| **Responsable** | @[Membre3] |
| **Version** | `v1.0` |
| **Statut** | 🟢 Validé |
| **Dépendances** | Reçoit de [[Module 1|Module-1-Capteur-Acquisition]] · Alimente [[Module 3|Module-3-Interface-Utilisateur]] |

## 2. Rôle et périmètre
Ce module gère la connexion réseau Wi-Fi de l'ESP32 (avec reconnexion automatique en cas de coupure) ainsi que la publication fiable des mesures et des alertes vers un **Broker MQTT** (Mosquitto / HiveMQ).

## 3. Spécifications techniques
* **Protocole :** MQTT v3.1.1 sur TCP (port `1883`, ou `8883` avec TLS).
* **Qualité de service (QoS) :**
  * `QoS 0` pour les relevés périodiques normaux (toutes les 10 s).
  * `QoS 1` pour les messages d'alerte critique (garantie de livraison au moins une fois).
* **Topics MQTT :**
  * `iot/fumee/salle1/mesures` : flux continu des niveaux en ppm.
  * `iot/fumee/salle1/alertes` : déclenchement immédiat lors d'un dépassement de seuil.
* **Format du payload (JSON) :**

```json
{
  "device_id": "esp32-salle-01",
  "smoke_ppm": 465,
  "alert": true,
  "timestamp": "2025-11-01T14:32:10Z"
}
```

## 4. Flux de communication
```mermaid
sequenceDiagram
    participant ESP as ESP32 (MOD-01/02)
    participant Broker as Broker MQTT
    participant App as Serveur & Interface (MOD-03)
    ESP->>Broker: PUBLISH iot/fumee/salle1/mesures (QoS 0)
    Note over ESP: Seuil 300 ppm dépassé
    ESP->>Broker: PUBLISH iot/fumee/salle1/alertes (QoS 1)
    Broker->>App: Forward Alerte JSON
    App-->>Broker: PUBACK
```

## 5. Ressources et tests associés
* **Code associé :** [`src/esp32_mq2_mqtt.ino`](../blob/main/src/esp32_mq2_mqtt.ino)
* Voir le scénario `TC-03` dans [[Tests et validations|Tests-et-Validations]].

---
*Navigation : [[Module 1|Module-1-Capteur-Acquisition]] · [[Module 3|Module-3-Interface-Utilisateur]] · [[Carte de navigation|Carte-de-Navigation]]*
