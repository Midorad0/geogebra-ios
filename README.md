# GeoGebra – iOS-Teil und Rechner-Suite als Website

## Website

`index.html` zeigt die **Rechner-Suite von GeoGebra im Vollbild**. Auf dem iPad kann man die Seite
in Safari öffnen und mit „Teilen → Zum Home-Bildschirm“ wie eine App starten.

Wichtig:
- Der Rechner wird über GeoGebras offizielle Einbett-Schnittstelle direkt von **geogebra.org**
  geladen (`https://www.geogebra.org/apps/deployggb.js`, `appName: "suite"`, `app: true`).
  Das ist GeoGebras eigene Web-Version, **keine Kopie und nicht die native iOS-App**.
- Die native iPad-App lässt sich nicht als Website betreiben, und ihr Code ist nicht öffentlich
  (siehe unten).
- Nutzung nur nicht-kommerziell, siehe https://www.geogebra.org/license

Woher die Einbett-Parameter stammen (Primärquelle: GeoGebra-Code, Commit `b43b6247`):
- Export-Vorlage von GeoGebra: `source/shared/common/src/main/java/org/geogebra/common/main/HTML5Export.java`
- App-Code `"suite"`: `source/shared/common/src/main/java/org/geogebra/common/GeoGebraConstants.java:151`
- Parameter `app` (App-Modus, füllt den Bildschirm): `source/web/web-common/src/main/java/org/geogebra/web/html5/util/AppletParameters.java:447-451`
- Konstruktor `GGBApplet(parameter, true)`: `source/web/web/src/main/resources/org/geogebra/web/resources/js/deployggb-template.js:27-70`

## Ordner `ios/`: der iOS-Teil des GeoGebra-Codes

Quelle: https://github.com/geogebra/geogebra, Commit `b43b6247c5cae189c77c71aa350741d1c1c26aa2` (7.12.2026).
Daraus ist hier nur das übernommen, was zu iOS gehört. Desktop (PC) und Web sind aussortiert.

**Die native iPad-App ist nicht im GeoGebra-Repo.** Es gibt dort keine Swift-, Objective-C- oder
Xcode-Dateien. Für iOS enthält das Repo nur:

| Ordner | Inhalt |
|---|---|
| `ios/source/shared/` | Plattformübergreifender Kern, den die iOS-App per [J2ObjC](https://developers.google.com/j2objc) übernimmt: common, editor-base, renderer-base, canvas-base, ggbjdk, keyboard-base, keyboard-scientific, xr-base |
| `ios/webview-einstieg/` | iOS-WebView-Einstieg (`Platform.IOS_WEBVIEW`). Allein nicht baubar, braucht den Web-Teil. |
| `ios/source/build-logic`, `ios/source/openrewrite`, `ios/gradle*` | Build-Werkzeuge |

Bauen (JDK 17, freier Netzzugang zu `repo.geogebra.net`): `cd ios && ./gradlew -p source/shared :common:compileJava`

## Belege für die Zuordnung

Alle Pfade beziehen sich auf den oben genannten Commit.

- **Plattform IOS existiert im Kern:** `GeoGebraConstants.Platform` enthält `IOS("i")` und
  `IOS_WEBVIEW("iw")`. `isMobile()` gilt für ANDROID und IOS.
  `source/shared/common/src/main/java/org/geogebra/common/GeoGebraConstants.java:84-140`
- **iOS-eigenes Verhalten im Kern:** `DefaultDrawerMenuFactory` baut für IOS ein anderes Menü.
  `source/shared/common/src/main/java/org/geogebra/common/gui/menu/impl/DefaultDrawerMenuFactory.java:204`
- **J2ObjC:** `common`, `editor-base`, `renderer-base` und `ggbjdk` hängen von
  `j2objc-annotations` ab, je in ihrer `build.gradle.kts`. 127 Dateien nutzen `@Weak` oder
  `@WeakOuter`, die nur für J2ObjC (iOS-Speicherverwaltung) eine Bedeutung haben.
- **Kommentare im Code:** zum Beispiel „Used in Android and iOS“ (`AlgebraController.java:154`),
  „needed for iOS“ (`GeoFunction.java:151`) und „AR for iOS and Android“
  (`source/shared/xr-base/src/main/java/org/geogebra/ar/ARUtil.java:21`).
- **`common-jre` ist nicht iOS:** `CASgiacJre` ist laut Kommentar „Giac for Desktop and Android“.
  `source/shared/common-jre/src/main/java/org/geogebra/common/jre/cas/giac/CASgiacJre.java:28`.
  `giac-jni` ist eine Java-JNI-Anbindung, und sein Build greift auf `project(":desktop")` zu.
- **WebView-Einstieg:** `TabletLookAndFeel.getPlatform()` liefert `Platform.IOS_WEBVIEW`
  (`source/web/web/src/main/java/org/geogebra/web/tablet/TabletLookAndFeel.java:69`).
  `Tablet3D.gwt.xml` setzt `user.agent=safari`.
- **Nicht der iOS-App zugeordnet:** Etwa 18 Stellen im Web-Code fragen `NavigatorUtil.isiOS()` ab
  (`source/web/gwtutil/src/main/java/org/geogebra/gwtutil/NavigatorUtil.java:62`). Das ist die
  Web-Version im Safari-Browser auf dem iPad, nicht die App.

## Lizenz

Der Code in `ios/` stammt von der GeoGebra GmbH und steht laut Dateikopf unter der
[EUPL 1.2](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12).
Ausnahme ist die eingebundene Bibliothek JLaTeXMath, siehe `ios/source/shared/renderer-base/LICENSE`.
Die Lizenzköpfe sind unverändert. Das GeoGebra-Gesamtpaket ist nur für nicht-kommerzielle Zwecke
frei, und Name und Logo sind geschützt. Details: https://www.geogebra.org/license
