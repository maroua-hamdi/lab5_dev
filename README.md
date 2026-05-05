# README — Lab Android Java : Application Converter avec Fragments et Onglets

## 1. Présentation du lab

Ce lab consiste à réaliser une application Android en Java appelée **Converter**.

L’application permet d’effectuer deux types de conversions à travers une interface composée de deux onglets :

- Un onglet **Température** pour convertir les températures entre Celsius et Fahrenheit.
- Un onglet **Distance** pour convertir les distances entre kilomètres et miles.

L’application contient aussi un bouton **Quitter** dans la barre supérieure. Lorsque l’utilisateur clique sur ce bouton, une boîte de dialogue de confirmation apparaît avant la fermeture de l’application.

---

## 2. Objectif général

L’objectif de ce lab est de créer une application Android structurée en utilisant les composants modernes de développement Android.

L’application doit permettre de :

- Créer une interface principale avec deux onglets.
- Utiliser des fragments pour séparer les fonctionnalités.
- Convertir une température de Celsius vers Fahrenheit.
- Convertir une température de Fahrenheit vers Celsius.
- Convertir une distance de kilomètres vers miles.
- Convertir une distance de miles vers kilomètres.
- Ajouter un menu supérieur avec le bouton **Quitter**.
- Afficher une boîte de dialogue de confirmation avant de fermer l’application.

---

## 3. Technologies utilisées

Les technologies utilisées dans ce lab sont :

- Android Studio
- Java
- XML
- Gradle Kotlin DSL
- Android SDK API 35
- AppCompat
- Material Components
- ViewPager2

---

## 4. Dépendances utilisées

Dans le fichier `build.gradle.kts (Module : app)`, les dépendances suivantes ont été ajoutées :

    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("com.google.android.material:material:1.12.0")
    implementation("androidx.viewpager2:viewpager2:1.1.0")

La dépendance `appcompat` permet d’utiliser `AppCompatActivity` et `AlertDialog`.

La dépendance `material` permet d’utiliser le composant `TabLayout`.

La dépendance `viewpager2` permet d’afficher les fragments et de passer d’un onglet à l’autre.

---

## 5. Structure du projet

La structure principale du projet est la suivante :

    app
     └── src
         └── main
             ├── java
             │   └── com.example.test
             │       ├── MainActivity.java
             │       ├── ViewPagerAdapter.java
             │       ├── TempFragment.java
             │       └── DistanceFragment.java
             │
             ├── res
             │   ├── layout
             │   │   ├── activity_main.xml
             │   │   ├── fragment_temp.xml
             │   │   └── fragment_distance.xml
             │   │
             │   ├── menu
             │   │   └── main_menu.xml
             │   │
             │   └── values
             │       ├── colors.xml
             │       ├── strings.xml
             │       └── themes.xml
             │
             └── AndroidManifest.xml

L’image suivante montre la structure du projet Android Studio avec les fichiers Java, les layouts XML, le menu et le fichier Manifest.

<img width="1907" height="980" alt="c01" src="https://github.com/user-attachments/assets/9b4a2f50-e238-4ccb-bff9-8edec6b25cb8" />


---

## 6. Description des fichiers du projet

### 6.1. Fichier MainActivity.java

Le fichier `MainActivity.java` représente la classe principale de l’application.

Il permet de charger l’interface principale, d’initialiser les onglets, d’associer le `TabLayout` avec le `ViewPager2`, d’afficher les fragments et de gérer le bouton **Quitter**.

Ce fichier contient aussi la méthode qui affiche la boîte de dialogue de confirmation avant la fermeture de l’application.

---

### 6.2. Fichier ViewPagerAdapter.java

Le fichier `ViewPagerAdapter.java` est l’adaptateur qui permet de gérer les fragments affichés dans les onglets.

Il contient deux fragments :

- `TempFragment` pour l’onglet température.
- `DistanceFragment` pour l’onglet distance.

Lorsque l’utilisateur clique sur l’onglet **Température**, l’application affiche le fragment de conversion de température.

Lorsque l’utilisateur clique sur l’onglet **Distance**, l’application affiche le fragment de conversion de distance.

---

### 6.3. Fichier TempFragment.java

Le fichier `TempFragment.java` contient la logique de conversion de température.

Il permet de convertir :

- Celsius vers Fahrenheit.
- Fahrenheit vers Celsius.

Les formules utilisées sont :

    Celsius vers Fahrenheit :
    F = 1.8 × C + 32

    Fahrenheit vers Celsius :
    C = (F - 32) / 1.8

---

### 6.4. Fichier DistanceFragment.java

Le fichier `DistanceFragment.java` contient la logique de conversion de distance.

Il permet de convertir :

- Kilomètres vers miles.
- Miles vers kilomètres.

Les formules utilisées sont :

    Kilomètres vers miles :
    Miles = Km × 0.6214

    Miles vers kilomètres :
    Km = Miles / 0.6214

---

### 6.5. Fichier activity_main.xml

Le fichier `activity_main.xml` représente l’interface principale de l’application.

Il contient principalement deux composants :

- `TabLayout` : permet d’afficher les onglets.
- `ViewPager2` : permet d’afficher le contenu des fragments.

Grâce à cette organisation, l’utilisateur peut passer facilement d’un onglet à l’autre.

---

### 6.6. Fichier fragment_temp.xml

Le fichier `fragment_temp.xml` contient l’interface graphique de l’onglet température.

Il contient :

- Un titre : Conversion Celsius ↔ Fahrenheit
- Deux boutons radio pour choisir le sens de conversion
- Une zone de saisie
- Un bouton Calculer
- Une zone d’affichage du résultat

---

### 6.7. Fichier fragment_distance.xml

Le fichier `fragment_distance.xml` contient l’interface graphique de l’onglet distance.

Il contient :

- Un titre : Conversion Km ↔ Miles
- Deux boutons radio pour choisir le sens de conversion
- Une zone de saisie
- Un bouton Calculer
- Une zone d’affichage du résultat

---

### 6.8. Fichier main_menu.xml

Le fichier `main_menu.xml` contient le menu supérieur de l’application.

Il contient un seul bouton :

    Quitter

Ce bouton permet d’ouvrir une boîte de dialogue demandant à l’utilisateur s’il veut vraiment quitter l’application.

---

### 6.9. Fichier themes.xml

Le fichier `themes.xml` définit le thème graphique de l’application.

Le thème utilisé contient une `ActionBar`, ce qui permet d’afficher la barre supérieure avec le titre **Converter** et le bouton **Quitter**.

---

### 6.10. Fichier AndroidManifest.xml

Le fichier `AndroidManifest.xml` déclare l’activité principale de l’application.

Il définit aussi :

- Le nom de l’application.
- L’icône de l’application.
- Le thème utilisé.
- L’activité lancée au démarrage.

---

## 7. Fonctionnement de l’application

Lorsque l’application est lancée, l’écran principal affiche une barre supérieure contenant le titre **Converter** et le bouton **Quitter**.

Sous cette barre, deux onglets sont affichés :

- TEMPÉRATURE
- DISTANCE

L’utilisateur choisit un onglet, saisit une valeur, sélectionne le sens de conversion, puis clique sur le bouton **CALCULER**.

Le résultat est ensuite affiché directement sous le bouton.

---

## 8. Test de la conversion température

Pour tester la conversion de température, les étapes suivantes ont été réalisées :

1. Ouvrir l’onglet **TEMPÉRATURE**.
2. Choisir l’option **C → F**.
3. Saisir la valeur **25**.
4. Cliquer sur le bouton **CALCULER**.

Résultat obtenu :

    Résultat : 77.00

Ce résultat montre que la conversion de Celsius vers Fahrenheit fonctionne correctement.

<img width="417" height="721" alt="c1" src="https://github.com/user-attachments/assets/851639d4-2acf-4304-90d3-2002d631718c" />


---

## 9. Test de la conversion distance

Pour tester la conversion de distance, les étapes suivantes ont été réalisées :

1. Ouvrir l’onglet **DISTANCE**.
2. Choisir l’option **KM → Miles**.
3. Saisir la valeur **10**.
4. Cliquer sur le bouton **CALCULER**.

Résultat obtenu :

    Résultat : 6.21

Ce résultat montre que la conversion de kilomètres vers miles fonctionne correctement.

<img width="420" height="721" alt="c2" src="https://github.com/user-attachments/assets/d89e8dbd-1bb2-42db-ba37-0a25427b00d7" />


---

## 10. Test du bouton Quitter

Lorsque l’utilisateur clique sur le bouton **Quitter**, une boîte de dialogue s’affiche.

Le message affiché est :

    Voulez-vous vraiment quitter l'application ?

Deux boutons sont proposés :

- NON
- OUI

Si l’utilisateur clique sur **NON**, l’application reste ouverte.

Si l’utilisateur clique sur **OUI**, l’application se ferme.

L’image suivante montre le test du bouton **Quitter** avec l’application lancée dans Android Studio.

<img width="1920" height="971" alt="c02" src="https://github.com/user-attachments/assets/00de5350-6575-41c3-9791-78610a794f85" />


L’image suivante montre la boîte de dialogue de confirmation affichée dans l’application.

<img width="430" height="728" alt="c3" src="https://github.com/user-attachments/assets/ac3f50e4-dc64-4854-a581-4cce9c191f2b" />


---

## 11. Résultats obtenus

Après l’exécution et les tests, l’application fonctionne correctement.

Les résultats validés sont :

- L’application se lance correctement sur l’émulateur Android.
- Les deux onglets sont affichés correctement.
- L’onglet Température fonctionne.
- L’onglet Distance fonctionne.
- La conversion Celsius vers Fahrenheit donne le bon résultat.
- La conversion kilomètres vers miles donne le bon résultat.
- Le bouton **Quitter** est affiché dans la barre supérieure.
- La boîte de dialogue de confirmation fonctionne correctement.
- Le bouton **NON** annule la fermeture.
- Le bouton **OUI** ferme l’application.

---

## 12. Difficultés rencontrées

Pendant la réalisation du lab, plusieurs difficultés ont été rencontrées.

La première difficulté concernait le fichier `build.gradle.kts`. Le projet utilisait au début `compileSdk = 36`, ce qui a provoqué une erreur Gradle liée au SDK Android 36.

La correction appliquée a été d’utiliser :

    compileSdk = 35
    targetSdk = 35

La deuxième difficulté concernait le thème de l’application. Le thème initial utilisait `NoActionBar`, ce qui empêchait l’affichage du bouton **Quitter** dans la barre supérieure.

La correction appliquée a été d’utiliser un thème avec `DarkActionBar`.

La troisième difficulté concernait l’emplacement des fichiers Java. Les fichiers `TempFragment.java`, `DistanceFragment.java` et `ViewPagerAdapter.java` devaient être créés dans le package principal :

    com.example.test

---

## 13. Corrections appliquées

Les principales corrections réalisées sont :

- Installation du SDK Android API 35.
- Modification de `compileSdk` vers 35.
- Modification de `targetSdk` vers 35.
- Ajout des dépendances AppCompat, Material et ViewPager2.
- Création du dossier `res/menu`.
- Création du fichier `main_menu.xml`.
- Création du fichier `ViewPagerAdapter.java`.
- Création du fichier `TempFragment.java`.
- Création du fichier `DistanceFragment.java`.
- Modification du thème dans `themes.xml`.
- Vérification du thème utilisé dans `AndroidManifest.xml`.
- Test complet de l’application sur l’émulateur Pixel 5 API 30.

---

## 14. Conclusion

Ce lab a permis de réaliser une application Android complète en Java, organisée avec une activité principale, des fragments et des onglets.

L’utilisation de `TabLayout` et `ViewPager2` a permis de créer une navigation simple entre les deux fonctionnalités principales de l’application.

L’utilisation des fragments a permis de séparer clairement la logique de conversion de température et la logique de conversion de distance.

L’ajout du bouton **Quitter** et de la boîte de dialogue de confirmation rend l’application plus complète et plus professionnelle.

L’application finale répond donc correctement aux objectifs demandés dans le lab.
