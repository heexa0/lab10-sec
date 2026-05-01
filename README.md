# lab10-sec
# Lab Frida — Guide Complet d'Analyse de Sécurité Mobile

> **Objectifs du lab :**
> - Installer et vérifier Frida (client, Python et CLI) sur Windows, macOS et Linux
> - Déployer et lancer `frida-server` sur un appareil Android
> - Établir une connexion et injecter un script minimal pour valider l'environnement
> - Observer les bibliothèques de chiffrement, le stockage local et les appels réseau
> - Hooker des méthodes Java sensibles (SharedPreferences, SQLite, Debug)
> - Diagnostiquer les problèmes courants d'installation

## Étape 1 — Installation du client Frida

### 1.1 Installer frida et frida-tools

pip install --upgrade frida frida-tools

**Vérifications CLI :**
```bash
frida --version
frida-ps --help
python -c "import frida, sys; print('frida', frida.__version__)"
```
<img width="786" height="243" alt="image" src="https://github.com/user-attachments/assets/a3a0a0e1-9693-400b-bbbc-6e9f4e619466" />


## Étape 2 — Installation des outils Android (ADB)

### 2.1 Vérifier ADB

```bash
adb version
```

<img width="789" height="115" alt="image" src="https://github.com/user-attachments/assets/a3582953-815a-44fd-a0ba-c7b8db91b1c0" />

### 2.4 Connecter et vérifier l'appareil

```bash
adb devices
```

<img width="522" height="76" alt="image" src="https://github.com/user-attachments/assets/430309bb-10b3-4dd4-8b3e-dc04d8c1ba19" />


## Étape 3 — Déployer frida-server sur Android

### 3.1 Identifier l'architecture CPU de l'appareil

```bash
adb shell getprop ro.product.cpu.abi
```
<img width="750" height="60" alt="image" src="https://github.com/user-attachments/assets/76c5ac2d-90a4-4bc7-9771-340d6b9b10e1" />

### 3.4 Copier frida-server vers l'appareil Android

```bash
adb push frida-server /data/local/tmp/
```
<img width="765" height="58" alt="image" src="https://github.com/user-attachments/assets/0126f77d-a6af-41db-93ac-adeab3daa56a" />

### 3.5 Rendre le fichier exécutable

```bash
adb shell chmod 755 /data/local/tmp/frida-server
```
<img width="860" height="293" alt="image" src="https://github.com/user-attachments/assets/342f14a3-e025-4247-bb8b-0f22bdbb3296" />

---

### 3.6 Lancer frida-server

**Option 1 — Lancement au premier plan (pour voir les logs) :**
```bash
adb shell /data/local/tmp/frida-server -l 0.0.0.0
```
<img width="856" height="81" alt="image" src="https://github.com/user-attachments/assets/384b8353-642a-4dff-94b1-62a39cdefe7c" />

**Option 2 — Lancement en arrière-plan :**
```bash
adb shell "nohup /data/local/tmp/frida-server -l 0.0.0.0 >/dev/null 2>&1 &"
```

**Option 3 — Via shell interactif :**
```bash
adb shell
cd /data/local/tmp
./frida-server >/dev/null 2>&1 &
exit
```
<img width="887" height="279" alt="image" src="https://github.com/user-attachments/assets/8f1fffdf-3c82-4cb3-b510-59c1d1ae5e21" />


### 3.7 Vérifier que frida-server est actif

<img width="1406" height="231" alt="image" src="https://github.com/user-attachments/assets/62e0382f-0c21-484f-824d-8b14e0f2a9e4" />


### 3.8 Configurer la redirection de ports ADB

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

<img width="872" height="220" alt="image" src="https://github.com/user-attachments/assets/aed149eb-a20b-4e27-b7f2-b27150d539ad" />

## Étape 4 — Test de connexion depuis le PC

```bash
#les processus via USB
frida-ps -U

#les applications installées (avec infos package)
frida-ps -Uai
```
<img width="895" height="213" alt="image" src="https://github.com/user-attachments/assets/09772594-5c2c-4a12-92f4-322b3a496c26" />

## Étape 5 — Injection minimale pour valider

### 5.1 Test avec l'API Java

<img width="1067" height="354" alt="image" src="https://github.com/user-attachments/assets/3214b5cd-c76a-4a24-a10f-8ef442a6e780" />


### 5.2 Test avec un hook natif

<img width="1139" height="562" alt="image" src="https://github.com/user-attachments/assets/41796819-f1a4-432f-9c8e-6fdd7e6f4dbc" />

---

#### 6.1 Vérifier l'architecture du processus
<img width="647" height="52" alt="image" src="https://github.com/user-attachments/assets/1e6eebf0-8cfd-4b36-ba91-35d0639fcaf5" />

#### 6.2 Identifier le module principal
<img width="745" height="196" alt="image" src="https://github.com/user-attachments/assets/7d8f7854-043a-4aff-bc1e-596c1b11bd3d" />

#### 6.3 Inspecter libc.so
<img width="860" height="185" alt="image" src="https://github.com/user-attachments/assets/f8b78ad0-48cf-457b-bc51-12a3e5ed7002" />


## Étape 7 — Observer les bibliothèques et les appels réseau

### 7.1 Repérer les bibliothèques de chiffrement

<img width="667" height="628" alt="image" src="https://github.com/user-attachments/assets/339df5fa-9746-4981-b7d0-c1726f46157e" />

e pédagogique d'analyse de sécurité mobile. L'utilisation de Frida doit toujours être réalisée sur des appareils et applications dont vous avez l'autorisation explicite de tester.*
