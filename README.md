# nstokes-sim · Portal Lab 4.0

Interaktives, responsives Forschungsmodell zur hypothetischen Entstehung eines Raumzeitportals an einer kritischen Nullgrenze.

[Repository](https://github.com/L00tz1ffer/nstokes-sim) · [Projektinhaber](https://github.com/L00tz1ffer) · [Lizenz](LICENSE.md) · [Modelldokumentation](docs/MODEL.md)

## Portalhypothese

Was wäre, wenn das Higgs-Feld unter bestimmten Bedingungen kollektive Strömungseigenschaften ähnlich denen von Wasser entwickeln könnte? Ein Wasserwirbel dient als anschauliches Analogmodell. Ein Objekt bewegt sich durch einen einzelnen trichterförmigen Wirbel auf eine kritische Grenze zu. Nahe dieser Grenze nimmt die angenommene Wechselwirkung zu, der innere Hals weitet sich auf und könnte nach dem Nullkontakt verzögert in einen zylinderartigen Durchgang übergehen.

Ein zweiter Wirbel oder ein bereits vorhandener Ausgang wird nicht vorausgesetzt. Wohin ein solcher Durchgang räumlich oder zeitlich führen würde, bleibt offen.

Das wasserähnliche Verhalten des Higgs-Feldes, die Objektkopplung und die Portalöffnung sind Arbeitshypothesen. Die Navier-Stokes-Gleichungen liefern hydrodynamische Anknüpfungspunkte, beweisen aber weder diese Feldkopplung noch die Existenz eines Portals.

## Start

Bei entsprechend autorisiertem Zugriff [index.html](index.html) lokal speichern und in einem modernen Browser mit aktiviertem JavaScript öffnen. Keine externen Bibliotheken, Installation, Server oder Build-Schritte erforderlich. Das Repository bleibt privat; GitHub Pages wurde nicht eingerichtet.

## Funktionsumfang

| Funktion | Beschreibung |
| --- | --- |
| 3D-Visualisierung | Drehbare perspektivische Canvas-Darstellung |
| Heatmap | Radialbeschleunigung, Rotationstempo oder Schergefälle auf fester logarithmischer Farbskala |
| Sim Core | Parameter für Bewegung, Aufweitung, Öffnungsdauer und Drehimpuls |
| Zeitsteuerung | Start, Pause, Neustart, Zeitregler und Sprung zum Nullkontakt |
| Live-Formeln | Aktuelle Werte für Abstand, Geschwindigkeit, Radius und modellierten Druckantrieb |
| Graphen | Zeitlicher Verlauf der Modellgrößen |
| Erklärung | Zusammenhängende bebilderte Abhandlung und kontextabhängige Phasentexte |
| Responsive UI | Mobile-First-Oberfläche mit Desktop-Anpassung und separaten Drawern |

## Simulationsablauf

1. Annäherung eines Objekts an den einzigen Wirbel.
2. Zunehmende innere Aufweitung in Grenznähe.
3. Nullkontakt ohne sichtbaren Tunnel.
4. Verzögerte Öffnung bei ausreichender modellierter Belastung.
5. Zylinderartige Passage mit unbekanntem Ziel.

Bei deaktiviertem Phasenübergang endet das Modell an der Nullgrenze. Bei zu geringer Kopplung kann die Öffnung auch bei aktivierter Hypothese ausbleiben.

## Repository-Struktur

| Datei | Inhalt |
| --- | --- |
| index.html | Vollständige Anwendung, CSS, JavaScript und Abhandlung |
| README.md | Einstieg, Bedienung und Projektübersicht |
| docs/MODEL.md | Gleichungen, Parameter, Annahmen und Forschungsgrenzen |
| docs/ARCHITECTURE.md | Klassen und technische Verantwortlichkeiten |
| docs/VALIDATION.md | Prüfstatus und reproduzierbare Testfälle |
| CHANGELOG.md | Dokumentierte Entwicklungsschritte |
| LICENSE.md | Proprietäre PSPC-1.0-Lizenz |
| license.lock.json | Herkunft und Versionsbindung der Lizenz |

## Status

Experimentelles parametrisches Analogmodell, keine vollständige numerische Navier-Stokes- oder Higgs-Feld-Simulation. Die visualisierte Portalbildung ist keine experimentelle Bestätigung. Siehe [Prüfstatus](docs/VALIDATION.md).

## Lizenz und Kontakt

Copyright © 2026 L00tz1ffer. Alle Rechte vorbehalten. Proprietäre [PSPC-1.0-Lizenz](LICENSE.md), keine allgemeine Nutzungserlaubnis. Lizenzanfragen und Kooperation über [das GitHub-Profil](https://github.com/L00tz1ffer).
