# InterroSafe — Outils, bibliothèques et imports

## 1. Présentation du projet

InterroSafe est une application d'interrogation sans papier composée de trois parties :

- **Application Android** : utilisée par l'étudiant pour passer une épreuve.
- **Serveur et console web** : utilisés par le professeur pour créer les épreuves, suivre les étudiants, corriger et exporter les résultats.
- **Boîtier USB-C** : détecte la présence prolongée d'un objet devant l'écran et déclenche une alarme.

Le développement est principalement réalisé en **Python 3.12**. Le programme du microcontrôleur est écrit en **C++ avec Arduino**.

## 2. Outils de développement

| Outil | Utilisation |
|---|---|
| Python 3.12 | Langage principal de l'application et du serveur |
| Visual Studio Code | Écriture et organisation du code |
| Kivy | Création de l'application Android |
| KivyMD | Composants d'interface pour Kivy |
| Buildozer | Génération du fichier APK |
| Django | Développement du serveur et de la console professeur |
| Django REST Framework (DRF) | Création de l'API entre l'application et le serveur |
| SQLite | Base de données utilisée en salle |
| PostgreSQL | Base de données prévue pour le déploiement en ligne |
| Arduino IDE | Programmation de la carte ESP32-C3 |
| Git et GitHub | Gestion des versions et sauvegarde du code |
| ADB | Installation et débogage de l'application sur Android |

## 3. Bibliothèques Python

### 3.1 Application Android

| Bibliothèque | Rôle |
|---|---|
| `kivy` | Fenêtres, écrans, boutons, événements et navigation |
| `kivymd` | Composants graphiques Material Design |
| `usb4a` | Accès USB sur Android |
| `usbserial4a` | Communication série avec le capteur USB |
| `pyjnius` | Accès à certaines fonctions natives d'Android depuis Python |
| `requests` | Envoi des requêtes HTTP vers l'API Django |
| `sqlite3` | Stockage local des réponses et des données à synchroniser |

### 3.2 Serveur et API

| Bibliothèque | Rôle |
|---|---|
| `django` | Serveur web, comptes, administration et pages professeur |
| `djangorestframework` | API REST et échanges de données au format JSON |
| `sqlite3` / moteur SQLite de Django | Base locale pour le fonctionnement en salle |
| `psycopg` ou `psycopg2` | Connexion PostgreSQL lors du déploiement en ligne |

### 3.3 Exports et fonctions complémentaires

| Bibliothèque | Rôle |
|---|---|
| `openpyxl` | Création des fichiers Excel |
| `reportlab` | Création des fichiers PDF |
| `opencv-python` (`cv2`) | Détection de visages côté serveur pour le mode maison, si cette option est réalisée |

> OpenCV et le mode maison sont des éléments optionnels. Ils ne sont pas nécessaires pour commencer la version principale en salle.

## 4. Imports Python de départ

Les imports ci-dessous constituent une base de travail. Ils seront ajoutés dans les fichiers qui en ont réellement besoin, et non tous dans un seul fichier.

### 4.1 Application Kivy

```python
from kivy.app import App
from kivy.uix.screenmanager import ScreenManager, Screen
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.button import Button
from kivy.uix.label import Label
from kivy.clock import Clock
from kivy.properties import StringProperty, BooleanProperty
```

### 4.2 Interface KivyMD

```python
from kivymd.app import MDApp
from kivymd.uix.button import MDButton
from kivymd.uix.label import MDLabel
```

Les composants exacts de KivyMD dépendront de la version installée. Il faudra vérifier leur nom dans la documentation de cette version.

### 4.3 Requêtes vers le serveur

```python
import requests
import json
```

`requests` permet d'envoyer les réponses de l'étudiant au serveur. `json` sert à lire ou préparer des données JSON lorsque cela est nécessaire.

### 4.4 Stockage local et synchronisation

```python
import sqlite3
import os
import time
```

- `sqlite3` : enregistrement local des réponses.
- `os` : gestion des chemins et fichiers.
- `time` : gestion de certains délais et horodatages.

### 4.5 Communication avec le capteur

Les bibliothèques USB prévues dans le projet sont `usb4a` et `usbserial4a`. Leur API exacte devra être vérifiée au moment de l'intégration Android.

```python
# Bibliothèques prévues pour l'accès USB Android
import usb4a
import usbserial4a
```

Pour les fonctions Android :

```python
from jnius import autoclass
```

### 4.6 Serveur Django

Dans les fichiers du serveur, les imports de base pourront ressembler à ceci :

```python
from django.db import models
from django.contrib import admin
from django.urls import path, include
from django.http import JsonResponse
from rest_framework import serializers, viewsets
from rest_framework.decorators import api_view
from rest_framework.response import Response
```

Ces imports seront répartis entre les modèles, vues, sérialiseurs, routes et fichiers d'administration.

### 4.7 Export Excel et PDF

```python
from openpyxl import Workbook
from reportlab.lib.pagesizes import A4
from reportlab.pdfgen import canvas
```

### 4.8 Détection de visages — optionnelle

```python
import cv2
```

Cet import ne sera utilisé que si le mode maison avec traitement d'images est développé.

## 5. Firmware du boîtier — Arduino C++

Le firmware fonctionne sur une carte **Seeed Studio XIAO ESP32-C3**. Le capteur de distance principal est le **VL53L0X**.

### Imports C++

```cpp
#include <Wire.h>
#include <Adafruit_VL53L0X.h>
```

- `Wire.h` : communication I2C entre la carte et le capteur.
- `Adafruit_VL53L0X.h` : lecture des mesures du capteur VL53L0X.

Le buzzer est commandé par une sortie numérique de la carte, avec un transistor NPN 2N2222 et une résistance de 1 kΩ.

### Communication série

```cpp
Serial.begin(115200);
```

La carte envoie notamment :

| Message | Signification |
|---|---|
| `R:READY,v1` | Capteur prêt |
| `D:215` | Distance mesurée en millimètres |
| `H` | Signal de vie |
| `E:ALERT,212` | Intrusion détectée |
| `E:CLEAR` | Zone redevenue libre |
| `E:OBSTRUCTED` | Capteur recouvert |

L'application peut envoyer les commandes `CAL`, `ARM`, `DISARM`, `SET`, `BUZ:1` et `BUZ:0`.

## 6. Matériel prévu

| Composant | Fonction |
|---|---|
| Seeed Studio XIAO ESP32-C3 | Microcontrôleur avec port USB-C |
| VL53L0X | Mesure de distance par infrarouge |
| VL53L5CX | Capteur multi-zones envisagé en option |
| Buzzer actif 3,3 V | Alarme sonore locale |
| Transistor NPN 2N2222 | Commande du buzzer |
| Résistance 1 kΩ | Protection et commande du transistor |
| Câble USB-C court | Liaison entre le boîtier et le téléphone |
| Fils et connecteurs | Assemblage du circuit |

## 7. Installation des dépendances

Il est préférable de séparer l'environnement du serveur et celui de l'application.

### 7.1 Environnement Python

```bash
python -m venv .venv
```

Activation sous Windows :

```bash
.venv\Scripts\activate
```

Mise à jour de pip :

```bash
python -m pip install --upgrade pip
```

### 7.2 Dépendances du serveur

```bash
pip install django djangorestframework psycopg[binary] openpyxl reportlab
```

Pour utiliser PostgreSQL, le pilote `psycopg` sera installé dans l'environnement concerné. En salle, SQLite est géré directement par Django et Python.

### 7.3 Dépendances de l'application

```bash
pip install kivy kivymd requests
```

Les modules `usb4a`, `usbserial4a` et `pyjnius` sont liés à l'intégration Android. Leur installation et leur configuration devront être faites selon les instructions de leurs projets et de Buildozer.

### 7.4 Outils Android

Buildozer et python-for-android servent à construire l'APK. Buildozer nécessite un environnement Linux ; sous Windows, le plan prévoit l'utilisation d'Ubuntu ou de WSL2.

ADB sert à installer l'APK et à consulter les journaux du téléphone.

## 8. Organisation des fichiers

```text
interrosafe/
│
├── server/
│   ├── accounts/
│   ├── exams/
│   ├── attempts/
│   ├── incidents/
│   ├── grading/
│   ├── exports/
│   └── templates/
│
├── student_app/
│   ├── main.py
│   ├── screens/
│   ├── services/
│   │   ├── api.py
│   │   ├── store.py
│   │   ├── sync.py
│   │   ├── sensor.py
│   │   └── guard.py
│   └── buildozer.spec
│
├── firmware/
│   └── interrosafe_sensor.ino
│
├── tools/
│   ├── sensor_sim.py
│   └── mesures.py
│
└── docs/
```

## 9. Fonctionnement général

1. Le professeur crée une épreuve depuis la console web.
2. L'application Android récupère la liste des épreuves depuis le serveur.
3. L'étudiant ouvre son épreuve et répond aux questions.
4. Les réponses sont enregistrées localement à chaque modification.
5. L'application communique avec le capteur USB-C.
6. Si un objet reste dans la zone de détection pendant le délai défini, le boîtier déclenche son buzzer et envoie une alerte.
7. L'application masque les questions et enregistre l'incident.
8. Les réponses sont synchronisées avec le serveur lorsque le réseau est disponible.
9. Le professeur suit les incidents, corrige les réponses écrites et exporte les résultats en Excel ou PDF.

## 10. Points techniques à vérifier en priorité

- Tester la lecture USB de l'ESP32-C3 depuis un véritable téléphone Android.
- Vérifier la compatibilité de l'USB OTG sur plusieurs téléphones.
- Tester l'épinglage d'écran et la détection de sortie de l'application.
- Mesurer la zone réelle de détection du VL53L0X avant de fixer son orientation.
- Vérifier la sauvegarde locale et la synchronisation après une coupure Wi-Fi.
- Tester les exports Excel et PDF avec des noms et caractères accentués.
- Ne pas considérer une alerte du capteur comme une preuve automatique de fraude : les incidents doivent être examinés par un enseignant.

## 11. Éléments optionnels ou reportés

- Mode maison avec instantanés de la caméra et analyse côté serveur.
- Détection de visages avec OpenCV.
- Capteur VL53L5CX pour une zone de détection plus large.
- Console temps réel avec WebSocket si le rafraîchissement périodique ne suffit pas.
- Client iPhone ou application iPhone native.

Ces éléments ne doivent pas retarder la réalisation de la version principale destinée aux salles d'examen.

## 12. Références techniques du projet

- Kivy : https://kivy.org/doc/
- KivyMD : https://kivymd.readthedocs.io/
- Buildozer : https://buildozer.readthedocs.io/
- python-for-android : https://python-for-android.readthedocs.io/
- pyjnius : https://pyjnius.readthedocs.io/
- Django : https://docs.djangoproject.com/
- Django REST Framework : https://www.django-rest-framework.org/
- OpenCV : https://docs.opencv.org/
- Git : https://git-scm.com/book/fr/
- Seeed Studio : https://wiki.seeedstudio.com/
- Adafruit VL53L0X : https://learn.adafruit.com/

---

**Note de rédaction :** ce document reprend les choix techniques du plan InterroSafe. Les blocs d'import sont des exemples de départ à adapter aux versions des bibliothèques et à l'organisation réelle du code. Le plan de projet ne fournit pas encore un fichier complet de dépendances ni tous les imports définitifs.
