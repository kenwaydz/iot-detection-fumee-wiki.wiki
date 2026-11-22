# Documentation : Cahier des charges et schémas

> **Catégorie :** `Documentation` | **Retour :** [[Accueil|Home]] | **Validation :** [Page de discussion](../issues/1)

## 1. Besoins fonctionnels
* **BF-01 :** Mesurer en continu la concentration de fumée dans une pièce fermée.
* **BF-02 :** Déclencher une alarme locale (buzzer/LED) et distante (notification/e-mail) en moins de 5 secondes après dépassement du seuil.
* **BF-03 :** Permettre la consultation de l'historique des alertes depuis un navigateur web.

## 2. Contraintes techniques (non fonctionnelles)
* **Latence bout-en-bout :** inférieure à 5 secondes sur réseau Wi-Fi local.
* **Résilience :** reconnexion automatique de l'ESP32 en cas de coupure Wi-Fi ou broker MQTT.
* **Sécurité électrique :** adaptation du signal 5V du MQ-2 vers 3,3V pour protéger l'ADC de l'ESP32.
* **Coût matériel :** inférieur à 25 € par nœud de détection.

## 3. Schéma de câblage électrique (ESP32 + MQ-2)
| Broche MQ-2 / Composant | Broche ESP32 | Rôle |
| :--- | :--- | :--- |
| `MQ-2 VCC` | `5V (VIN)` | Alimentation résistance chauffante |
| `MQ-2 GND` | `GND` | Masse commune |
| `MQ-2 A0` | `GPIO34` (via pont diviseur 5V → 3,3V) | Lecture analogique sécurisée |
| `Buzzer (+)` | `GPIO25` | Signal sonore d'alerte |
| `LED Rouge (+)` | `GPIO26` (via résistance 220 Ω) | Voyant d'alerte locale |

```mermaid
graph LR
    MQ2[Capteur MQ-2] -- A0 + Pont diviseur --> GPIO34[ESP32 GPIO34]
    ESP_OUT[ESP32 GPIO25 / 26] --> BUZ[Buzzer + LED Rouge]
    ESP_WIFI[ESP32 Wi-Fi] --> MQTT[Broker MQTT]
```

## 4. Accès au code source
* Dépôt principal : [Accéder au dossier `src/` sur GitHub](../tree/main/src)

---
*Navigation : [[Accueil|Home]] · [[Tests et validations|Tests-et-Validations]] · [[Carte de navigation|Carte-de-Navigation]]*
