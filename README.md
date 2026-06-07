# LAB12 — SÉCURITÉ MOBILE
## Contournement de la Détection Root sur Android
### Outillage : Medusa & Frida — Cible : InsecureBankv2

> **Avertissement éthique** : l'ensemble des manipulations décrites ici sont effectuées exclusivement sur une application intentionnellement vulnérable (InsecureBankv2), dans un cadre de test isolé via Android Studio AVD. Aucune application réelle ou production n'est visée.

---

## Configuration de l'environnement de travail

| Élément | Détail |
|---|---|
| Système d'exploitation | Windows 10 |
| Émulateur Android | Android Studio AVD — `emulator-5556` |
| Architecture processeur | x86_64 |
| Version Android | API Level 30 |
| Application analysée | InsecureBankv2 (`com.android.insecurebankv2`) |
| Version Frida | 17.9.1 |
| Version Medusa | Branche dev (`github.com/Ch0pin/medusa`) |

---

## Étape 1 — Mise en place des outils de base

### Installation de Frida et vérification ADB

```bash
pip install frida-tools
frida --version
adb devices
```

**Résultats attendus :**
- La commande `frida --version` retourne `17.9.1`
- La commande `adb devices` liste `emulator-5556  device`

> 📸 *Screenshot : sortie de `frida --version` (17.9.1) et `adb devices` (emulator-5556 device)*

---

## Étape 2 — Installation de frida-server sur l'émulateur

### 2.1 — Récupération du binaire adapté

Se rendre sur la page de release GitHub de Frida :
`https://github.com/frida/frida/releases/tag/17.9.1`

Télécharger le fichier : `frida-server-17.9.1-android-x86_64.xz`, puis le décompresser localement.

> 📸 *Screenshot : fichier extrait visible dans le dossier de téléchargement*

### 2.2 — Transfert et lancement du serveur

```bash
# Passer adb en mode administrateur
adb -s emulator-5556 root

# Copier le binaire sur l'émulateur
adb -s emulator-5556 push frida-server-17.9.1-android-x86_64 /data/local/tmp/frida-server

# Attribuer les droits d'exécution
adb -s emulator-5556 shell chmod 755 /data/local/tmp/frida-server

# Démarrer frida-server (dans un terminal dédié)
adb -s emulator-5556 shell "/data/local/tmp/frida-server"
```

> 📸 *Screenshot : transfert du binaire et démarrage de frida-server dans le terminal*

### 2.3 — Confirmation de la connexion Frida

Depuis un second terminal :

```bash
frida-ps -D emulator-5556 -ai
```

> 📸 *Screenshot : liste des processus actifs incluant `com.android.insecurebankv2`*

---

## Étape 3 — Clonage et configuration de Medusa

```bash
git clone https://github.com/Ch0pin/medusa
cd medusa
pip install -r requirements.txt
python medusa.py
```

> 📸 *Screenshot : clonage Git et installation des dépendances terminés avec succès*

---

## Étape 4 — Connexion de Medusa à l'émulateur

Au démarrage, Medusa présente automatiquement la liste des appareils détectés :

```
0) Device(id="local", ...)
1) Device(id="socket", ...)
2) Device(id="barebone", ...)
3) Device(id="emulator-5556", name="Android Emulator 5556", type='usb')

Enter the index of the device to use: 3
```

Une fois connecté, Medusa affiche les propriétés système de l'appareil, notamment :

```
ro.build.tags: [test-keys]   ← signature indiquant un appareil rooté
```

> 📸 *Screenshot : Medusa connecté à `emulator-5556`, propriété `ro.build.tags: test-keys` visible*

---

## Étape 5 — Sélection du module de contournement root

### 5.1 — Recherche des modules disponibles

Dans l'invite Medusa :

```
search root
```

Modules retournés :

```
root_detection/universal_root_detection_bypass
root_detection/rootbeer_detection_bypass
root_detection/rootbeer_detection_bypass_no_obfuscation
root_detection/jailMonkey_react_native
```

### 5.2 — Chargement du module universel

```
use root_detection/universal_root_detection_bypass
```

> 📸 *Screenshot : liste des modules root affichée, module universal sélectionné*

---

## Étape 6 — Injection du bypass sur InsecureBankv2

```
run -f com.android.insecurebankv2
```

Répondre `Y` lorsque Medusa demande la recompilation du script.

**Journaux Medusa observés :**

```
Script is compiled
[INFO] Spawned package : com.android.insecurebankv2 on pid 5903
---------- LOADING ANTI-ROOT / ANTI-DEBUG SCRIPT ----------
[!] Build.TAGS -> release-keys          ← BYPASS ACTIF ✅
[x] RootBeer hook failed (...)          ← Normal, lib absente de l'app
---------- ANTI-ROOT / ANTI-DEBUG SCRIPT LOADED ----------
```

> 📸 *Screenshot : logs Medusa avec `Build.TAGS -> release-keys` confirmant le bypass*

---

## Étape 7 — Vérification du résultat

| État | Comportement de l'application |
|---|---|
| **Avant le bypass** | InsecureBankv2 affiche une alerte "Rooted device detected" au démarrage |
| **Après le bypass** | L'application s'ouvre directement sur l'écran de connexion, sans aucune alerte |

> 📸 *Screenshot : émulateur affichant l'écran de login d'InsecureBankv2 sans avertissement root*

---

## Analyse technique : mécanisme d'action

| Vérification Android | Valeur système réelle | Valeur perçue par l'app après bypass |
|---|---|---|
| `ro.build.tags` | `test-keys` | `release-keys` ✅ |
| `Build.TAGS` (API Java) | `test-keys` | `release-keys` ✅ |
| Alerte root à l'écran | Présente | Absente ✅ |

**Fonctionnement du bypass :**

Frida, orchestré via Medusa, injecte dynamiquement un script JavaScript dans le processus de l'application au moment de son démarrage (mode *spawn*). Ce script intercepte et substitue à la volée les valeurs renvoyées par les API Android utilisées pour identifier un environnement rooté. L'APK original n'est à aucun moment modifié.

---

## Checklist de validation

- [ ] Python 3.8+ et pip disponibles sur le poste
- [ ] ADB opérationnel (`adb devices` → appareil listé)
- [ ] `frida-tools` installé (`frida --version` → 17.9.1)
- [ ] `frida-server` copié dans `/data/local/tmp/` sur l'émulateur
- [ ] `frida-server` démarré en mode root sur l'émulateur
- [ ] `frida-ps -D emulator-5556 -ai` liste les applications (dont InsecureBankv2)
- [ ] Medusa cloné et dépendances installées
- [ ] Medusa connecté à `emulator-5556` (index 3)
- [ ] Module `root_detection/universal_root_detection_bypass` activé
- [ ] `run -f com.android.insecurebankv2` → log `Build.TAGS -> release-keys` affiché
- [ ] InsecureBankv2 démarre sans aucune alerte de détection root

---

## Pour aller plus loin

- Tester `root_detection/rootbeer_detection_bypass` sur des applications intégrant la bibliothèque RootBeer
- Étudier les modules SSL de Medusa pour intercepter les communications HTTPS de l'application
- Utiliser `frida-trace` pour détecter des vérifications root au niveau natif :

```bash
frida-trace -D emulator-5556 -i open -i access -i stat -f com.android.insecurebankv2
```

---

## Résolution des problèmes courants

| Symptôme | Correction recommandée |
|---|---|
| `emulator-5556 offline` | Relancer l'AVD et réexécuter `adb devices` |
| `frida-ps: unrecognized arguments: -s` | Remplacer `-s` par `-D` dans la commande |
| `Permission denied` au lancement de frida-server | Exécuter `adb root` avant le push |
| L'application plante lors du spawn | Utiliser le mode `--attach` à la place de `run -f` |
| Medusa ne détecte pas l'émulateur | Vérifier que frida-server est actif : `adb shell ps \| grep frida` |

---

## Note sur l'avertissement SELinux

Le message `Unable to load SELinux policy from the kernel` peut apparaître au démarrage de frida-server. Il s'agit d'un comportement attendu sur les émulateurs Android Studio ; il n'affecte pas le fonctionnement de frida-server.
