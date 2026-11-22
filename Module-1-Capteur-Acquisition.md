# Module 1 : Capteur et acquisition

> **Catégorie :** `Modules techniques` ([[Catégorie : Modules|Categorie-Modules]]) | **Retour :** [[Accueil|Home]] | **Validation :** [Page de discussion](../issues/1)

## 1. Métadonnées
| Champ | Valeur |
| :--- | :--- |
| **Identifiant** | `MOD-01` |
| **Responsable** | karim |
| **Version** | `v1.2` |
| **Statut** | 🟢 Validé |
| **Dépendances** | Alimente Module 2 : Communication IoT|Module-2-Communication-IoT |

## 2. Rôle et périmètre
Ce module assure l'acquisition continue de la concentration de fumée et de gaz inflammables dans la pièce via un capteur **MQ-2** relié à un microcontrôleur **ESP32**. Il filtre le signal brut, évalue le franchissement du seuil critique et active l'alarme locale (buzzer + LED).

## 3. Spécifications techniques
* **Composants :** ESP32 DevKit v1, capteur MQ-2 (sortie analogique `AO`), LED rouge + résistance 220 Ω, buzzer piézoélectrique 5V.
* * **Entrées :** Tension analogique sur la broche `GPIO34` via un pont diviseur 5V vers 3,3V (résistances 1 kΩ / 2 kΩ pour protéger l'ADC 12 bits, plage `0` à `4095`).
* **Traitements :**
  * Préchauffage du capteur (20 à 30 secondes au démarrage).
  * Échantillonnage toutes les **2 secondes** avec moyenne glissante sur 5 lectures pour éviter les faux positifs.
  * Seuil d'alerte fixé à **300 ppm** (valeur ADC calibrée).
* **Sorties :** Structure de mesure transmise au module réseau (`smoke_ppm`, `alert`, `timestamp`) et signal local sur `GPIO25` / `GPIO26`.

## 4. Logique d'acquisition et code source
* **Code associé :** [`src/esp32_mq2_mqtt.ino`](../blob/main/src/esp32_mq2_mqtt.ino)

```cpp
const int MQ2_PIN = 34;
const int THRESHOLD_PPM = 300;

int readSmokeLevel() {
  int sum = 0;
  for (int i = 0; i < 5; i++) {
    sum += analogRead(MQ2_PIN);
    delay(200);
  }
  return map(sum / 5, 0, 4095, 0, 1000);
}
```

## 5. Tests associés
* Voir les scénarios `TC-01` et `TC-02` dans [[Tests et validations|Tests-et-Validations]].

---
*Navigation : [[Accueil|Home]] · [[Module 2 : Communication IoT|Module-2-Communication-IoT]] · [[Carte de navigation|Carte-de-Navigation]]*
