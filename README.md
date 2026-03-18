# LAB 2 Android – Calcul des Impôts Locaux

Application qui calcule les impôts locaux selon la surface, le nombre de pièces et la présence d'une piscine.

## Fonctionnalités
- Saisie de la **surface** en m²
- Saisie du **nombre de pièces**
- **CheckBox** piscine (oui/non)
- Bouton **"Calculer"** → affiche l'impôt total

## Formule de calcul
- Impôt de base = surface × 2
- Impôt supplémentaire = (nombre de pièces × 50) + (piscine ? 100 : 0)
- Impôt total = impôt de base + impôt supplémentaire

## Captures d'écran

### 1. Saisie des données

<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/2b59d56a-a054-4205-b1f7-8a595e5917e4" />


### 2. Résultat avec piscine cochée (72m², 2 pièces → 344 DH)

<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/558fbc05-1077-429b-9c31-0d7f29524671" />


### 3. Résultat sans piscine (320m², 3 pièces → 790 DH)

<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/60f7721f-886b-4c32-bf14-39f4f89c4957" />


## Structure du projet
```
habitationAndroid/
 └── app/
      └── src/
           └── main/
                ├── java/com/example/habitationandroid/
                │    └── MainActivity.java   → logique Java
                └── res/
                     └── layout/
                          └── activity_main.xml  → interface XML


## Technologies utilisées
- Android Studio
- Java
- XML (interface)
- API minimum : 24 (Android 7.0)
