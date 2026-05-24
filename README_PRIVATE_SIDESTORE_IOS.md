# Privater iOS-Build fur SideStore

## Ziel

Dieser Branch halt OpenNutriTracker so nah wie moglich am Upstream-Projekt und macht es gleichzeitig praktikabel, eine private iOS-App zur Installation uber SideStore zu bauen.

App-Code, UI und Produktverhalten bleiben bewusst unverandert. Die einzige iOS-Projektanderung ist ein privater Bundle Identifier fur das Runner-Target sowie das Entfernen eines fest eingetragenen Development-Team-Werts, damit Signing lokal in deiner Mac-/Xcode-Umgebung bleibt.

## Aktuelle iOS-Einstellungen

- App-Anzeigename: `BodybuildingDietTracker`
- Bundle Identifier: `de.davidmuehlberg.bodybuildingdiettracker.private`
- iOS Deployment Target: `15.5` fur das Runner-Target und CocoaPods
- Xcode Signing Style: Automatic
- Development Team: in Git bewusst leer; wahle deine eigene Apple-ID bzw. dein Team lokal in Xcode

In diesem Projekt ist keine eigene iOS-Entitlements-Datei vorhanden. Es gibt keine committed App Groups, Push Notifications, Associated Domains, Sign in with Apple oder HealthKit-Entitlements, die fur SideStore bzw. kostenloses Signing entfernt werden mussten.

## Voraussetzungen auf dem Mac

- Flutter uber FVM, mit der Version aus `.fvmrc`
- Xcode mit installiertem iOS SDK
- CocoaPods, falls Flutter/Xcode die Pod-Installation verlangt
- Eine in Xcode hinzugefugte Apple-ID
- SideStore auf deinem iPhone, installiert und eingerichtet

## Setup nach dem Klonen

Nutze FVM, wenn es verfugbar ist:

```sh
fvm install
fvm flutter pub get
```

Falls du FVM nicht verwendest, nutze die Flutter-Version aus `.fvmrc` und fuhre aus:

```sh
flutter pub get
```

Dieses Projekt nutzt `envied` fur generierte Environment-Konstanten. Nachdem du lokal eine `.env` erstellt hast, generiere die ignorierte Datei `env.g.dart` neu:

```sh
fvm dart run build_runner build --delete-conflicting-outputs
```

oder ohne FVM:

```sh
dart run build_runner build --delete-conflicting-outputs
```

Committe keine lokalen Secret-Anderungen an `.env`, `lib/core/utils/env.g.dart`, lokale Xcode-Benutzerdaten, Provisioning Profiles, Zertifikate oder Apple-Team-/Account-IDs. Falls dein Clone eine Platzhalter-`.env` trackt, halte echte Werte aus Commits heraus.

## Build-Checks

Empfohlene Checks vor dem Erstellen eines iOS-Builds:

```sh
fvm flutter analyze
fvm flutter test
```

Ohne FVM:

```sh
flutter analyze
flutter test
```

## iOS-Build ohne Codesigning vorbereiten

Fur ein sauberes Flutter-/Xcode-Build-Produkt:

```sh
fvm flutter build ios --release --no-codesign
```

Ohne FVM:

```sh
flutter build ios --release --no-codesign
```

Damit validierst du den iOS-Build, ohne eine personliche Signing-Identitat ins Repository einzubetten.

## Lokales Xcode-Signing

Offne den Workspace, nicht die Projektdatei:

```sh
open ios/Runner.xcworkspace
```

In Xcode:

1. Wahle das Target `Runner`.
2. Offne `Signing & Capabilities`.
3. Aktiviere automatisches Signing.
4. Wahle deine personliche Apple-ID bzw. dein Team.
5. Behalte den Bundle Identifier `de.davidmuehlberg.bodybuildingdiettracker.private` bei, oder andere ihn lokal, falls Apple meldet, dass er nicht verfugbar ist.

Falls Xcode deine personliche Team-ID in `ios/Runner.xcodeproj/project.pbxproj` schreibt, vermeide es, diese Anderung zu committen, ausser du willst sie bewusst in deinem privaten Fork behalten.

## IPA erstellen

Flutter kann versuchen, eine unsigned oder lokal signierte IPA zu erzeugen:

```sh
fvm flutter build ipa --release
```

Fur viele private SideStore-Workflows ist dieser Weg am zuverlassigsten:

1. Baue oder archiviere die App in Xcode mit deinem lokalen Signing-Team.
2. Exportiere das Archiv als iOS App Store- oder Development-`.ipa`, je nachdem, was dein Signing-Account erlaubt.
3. Installiere die `.ipa` mit SideStore.

Mit einem kostenlosen Apple Account konnen Xcode-/SideStore-Signing-Einschrankungen dazu fuhren, dass du SideStores eigenen Signing-Flow nutzen musst, statt einen vollstandig distributierbaren Xcode-Export zu verwenden.

## Installation mit SideStore

1. Ubertrage die erzeugte `.ipa` auf dein iPhone oder mache sie uber Dateien verfugbar.
2. Offne SideStore.
3. Importiere/installiere die `.ipa`.
4. Vertraue bzw. bestatige die App, falls iOS danach fragt.
5. Refreshe die App in SideStore, bevor der Signing-Zeitraum ablauft.

Kostenlose Apple Accounts haben in der Regel einen Signing-Zeitraum von 7 Tagen. Refreshe die App regelmassig in SideStore, damit sie startbar bleibt.

## Updates aus Upstream

Fuge das Original-Repository als `upstream` hinzu, falls es noch nicht konfiguriert ist:

```sh
git remote add upstream <original-open-nutritracker-repo-url>
```

Aktualisiere diesen Branch dann per Merge oder Rebase:

```sh
git fetch upstream
git merge upstream/main
```

oder:

```sh
git fetch upstream
git rebase upstream/main
```

Da dieser Branch nur iOS-Bundle-/Signing-Metadaten und diese README andert, sollten spatere Upstream-Merges konfliktarm bleiben.

## Troubleshooting

### Bundle-ID-Konflikt

Falls Apple meldet, dass der Bundle Identifier nicht verfugbar ist, wahle in Xcode einen anderen privaten Reverse-DNS-Identifier, zum Beispiel `de.yourname.bodybuildingdiettracker.private`. Behalte diese Anderung lokal, ausser du willst den Branch bewusst auf den neuen Identifier standardisieren.

### Signing-Team fehlt

Fuge deine Apple-ID in Xcode unter `Settings > Accounts` hinzu und wahle sie anschliessend im Tab `Signing & Capabilities` des Runner-Targets aus.

### CocoaPods-Fehler

Fuhre aus:

```sh
fvm flutter pub get
cd ios
pod install
```

Falls Pods veraltet oder kaputt sind, versuche:

```sh
cd ios
pod deintegrate
pod install
```

Committe Pod- oder Projektanderungen nur, wenn es beabsichtigte Projektanderungen sind, nicht lokale Reparaturausgabe.

### Build-Runner-Fehler

Stelle sicher, dass `.env` lokal existiert und die in `CLAUDE.md` beschriebenen Werte enthalt, und fuhre dann aus:

```sh
fvm dart run build_runner build --delete-conflicting-outputs
```

`lib/core/utils/env.g.dart` wird generiert und von Git ignoriert.

### SideStore-Refresh lauft ab

Offne SideStore und refreshe die App, bevor das 7-Tage-Signing-Fenster eines kostenlosen Accounts ablauft. Falls es bereits abgelaufen ist, installiere oder refreshe die IPA erneut uber SideStore.

### Capabilities oder Entitlements sind nicht verfugbar

Dieser Branch fugt keine iOS-Entitlements hinzu. Falls Upstream spater Capabilities wie App Groups, Push Notifications, Associated Domains, Sign in with Apple oder HealthKit hinzufugt, prufe, ob dein Apple Account sie unterstutzt. Deaktiviere oder vermeide solche Capabilities lokal nur dann, wenn sie deinen privaten Build blockieren.
