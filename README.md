<div align="center">

<img src="assets/images/qiblah.png" width="110" alt="QalamSalat"/>

# 🕌 QalamSalat

**Une application mobile gratuite pour prier à l'heure.**
Horaires de prière, direction de la Qibla, Coran et calendrier hégirien, au même endroit.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white)
![Licence](https://img.shields.io/badge/Licence-BSD_3--Clause-blue?style=flat-square)

</div>

## ✨ Fonctionnalités

- **Horaires de prière** calculés selon ta position, avec l'heure en temps réel
- **Notifications d'adhan** à chaque prière, avec plusieurs voix au choix (La Mecque, Médine, Al-Aqsa, Abdoul Bassit Abdussamad)
- **Boussole de la Qibla** pour trouver la direction de la Mecque
- **Coran** avec lecture audio et choix du récitateur
- **Calendrier hégirien** et horaires du mois
- **Recherche de ville** pour régler sa localisation manuellement
- **Onboarding** au premier lancement et interface multilingue (anglais, espagnol)

## 🛠️ Stack

| | |
|---|---|
| **Framework** | Flutter / Dart |
| **État** | Riverpod, Provider |
| **Navigation** | auto_route |
| **Localisation** | geolocator, geocoding, flutter_qiblah |
| **Audio** | just_audio, audioplayers |
| **Données** | [Aladhan API](https://aladhan.com/prayer-times-api) (horaires), [Nominatim / OpenStreetMap](https://nominatim.org/) (recherche de ville), package `quran` |

## 🚀 Lancer le projet

Prérequis : Flutter SDK (Dart 2.18 ou plus récent) et un émulateur ou un appareil connecté.

```bash
git clone https://github.com/Waayne78/QalamSalat.git
cd QalamSalat
flutter pub get
flutter run
```

L'application demande l'accès à la localisation au démarrage pour calculer les horaires.

## 📁 Structure

```
lib/
  main.dart                point d'entrée
  onboarding_screen.dart   écrans d'accueil
  services/                calcul et récupération des horaires
  providers/               cache et lecteur audio
  ui/app/                  thème, routes, composants communs
  ui/views/                accueil, Qibla, Coran, calendrier, réglages
  l10n/                    traductions
```

## 🔒 Confidentialité

La position sert uniquement à calculer les horaires et la direction de la Qibla. Voir la [politique de confidentialité](privacypolicy).

## 📄 Licence

Distribué sous licence BSD 3-Clause. Voir [LICENSE](LICENSE).
