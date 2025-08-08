# Mes Points Bonnes Actions

Application Flutter pour gérer les punitions et bonnes actions des enfants.
- Mode Parent (PIN 1234)
- Enfants avec avatars colorés
- Punitions avec points à atteindre
- Bonnes actions personnalisables (points libres)
- Progression animée + écran "Félicitations" (confettis)
- Son intégré (Base64 placeholder)

## Build automatique APK (GitHub Actions)
1. Crée un dépôt GitHub vide (public).
2. Upload **tous** les fichiers de ce dossier (y compris `.github/workflows/build-apk.yml`).
3. Onglet **Actions** → **Build APK** → le workflow se lance et génère `app-release.apk` en *artifact*.

## Lancement local (optionnel)
```bash
flutter pub get
flutter run
```

## Générer un APK en local (optionnel)
```bash
flutter build apk --release
```
Le fichier final sera dans `build/app/outputs/flutter-apk/app-release.apk`
