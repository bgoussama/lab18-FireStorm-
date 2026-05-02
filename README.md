#  Lab 18 - FireStorm

##  Auteur
- Nom : Oussama Bagy  
- Domaine : Cybersecurity / Reverse Engineering / Mobile Security  

---

##  Objectif du Lab

L’objectif de ce lab est d’analyser une application Android afin de :
- Extraire un mot de passe caché
- Exploiter l’application avec Frida
- Récupérer un FLAG final

---

## 🛠️ Outils utilisés

- Jadx-GUI (analyse statique)
- Frida (dynamic analysis)
- Python (automation)
- Android Emulator (API 30)

---

##  Étapes

---

### 🔹 Étape 1 : Préparation de l’environnement

- Lancement de l’émulateur Android
- Installation et ouverture de l’application FireStorm

📸 **Preuve :**

<img width="427" height="782" alt="image" src="https://github.com/user-attachments/assets/417d435f-377b-437e-96a8-62a82d60a85e" />


---

### 🔹 Étape 2 : Analyse statique avec Jadx

- Ouverture de l’APK dans Jadx-GUI
- Analyse du fichier `MainActivity`
- Identification de la méthode `Password()`
- Exploration de `strings.xml`

📸 **Preuve :**

<img width="790" height="341" alt="image" src="https://github.com/user-attachments/assets/364071d5-029e-4975-a0ba-903170124207" />


---

### 🔹 Étape 3 : Analyse dynamique avec Frida

- Écriture d’un script Frida pour hook la méthode `Password()`
- Exécution du script sur l’émulateur


📸 **Preuve :**

<img width="887" height="467" alt="image" src="https://github.com/user-attachments/assets/6ad6fb51-9d00-486b-a438-2e282e4adc37" />


---

### 🔹 Étape 4 : Analyse Firebase

- Récupération des données Firebase depuis `strings.xml`
- Analyse des clés et endpoints

---

### 🔹 Étape 5 : Script Python + récupération du FLAG

- Utilisation des informations récupérées
- Création d’un script Python pour interagir avec Firebase

📸 **Résultat :**

<img width="1017" height="703" alt="image" src="https://github.com/user-attachments/assets/fc96ba4f-b8d0-4536-ac99-a8a3edbd354a" />

<img width="1057" height="296" alt="image" src="https://github.com/user-attachments/assets/5ace43c7-5d65-4e36-ab84-27fc7a5a789e" />


