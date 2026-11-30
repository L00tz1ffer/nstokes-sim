# Validierung und Prüfstatus

## Aktueller Stand

Für Version 4.0 wurde zuvor eine erfolgreiche JavaScript-Syntaxprüfung berichtet. Ein praktischer Browsertest konnte in der damaligen Umgebung nicht abgeschlossen werden. Die hier dokumentierten manuellen Tests sind noch keine ausgeführten Testprotokolle. Die GitHub-Verlinkung wurde danach ergänzt; ein erneuter Browsertest ist nicht bestätigt.

## Reproduzierbare manuelle Prüffälle

| Test | Vorgehen | Erwartung |
| --- | --- | --- |
| Offline-Start | Autorisierte lokale Kopie von index.html öffnen | Oberfläche lädt ohne externe Bibliotheken |
| Zeitsteuerung | Start, Pause, Neustart und Zeitregler bedienen | Reproduzierbarer Zustand zum jeweiligen Zeitpunkt |
| Standardkontakt | Konstantes Tempo 1 einstellen | Kontakt bei t = 4 |
| Verzögerung | Standardwerte, Zeit bis 6 einstellen | Keine Passage vor Ablauf der Mindestwartezeit |
| Hypothese aus | Phasenübergang deaktivieren | Ende an der Nullgrenze, kein Tunnel |
| Keine Kopplung | g = 0 bei aktivem Übergang | Keine Portalöffnung |
| Keine Rotation | L = 0 | Belastungsgrößen der Heatmap sind null |
| Kamera | Wirbel per Maus oder Touch drehen | Geometrie bleibt erhalten |
| Responsive UI | 360×640, 390×844, 844×390 und 1366×768 testen | Bedienelemente zugänglich; Theorie scrollbar |
| Navigation | Drawer und externe Links prüfen | Öffnen/Schließen und korrekte Zieladressen |

Zusätzlich die Browserkonsole auf Laufzeitfehler kontrollieren. Bildwiederholrate, Touch-Bedienung und Layout auf realen Mobilgeräten messen.

## Physikalische Validierung

Nicht durchgeführt. Das Modell enthält keine experimentellen Messdaten, keine vollständige Navier-Stokes-Lösung und keine Higgs-Feld- oder Raumzeitberechnung. Numerische Konvergenz, Energieerhaltung des gekoppelten Systems und physikalische Tragfähigkeit der Öffnungsregel sind offen.

Ergebnisse künftiger Tests sollten mit Commit-SHA, Browser/Version, Betriebssystem, Bildschirmgröße, Parametern, Soll-/Ist-Verhalten und gegebenenfalls Messdaten dokumentiert werden.

## Regression des Lesbarkeitsrefactorings

Vergleich der JavaScript-Domain vor und nach Commit e514c685ec38c9efa2ff43fa9277a33fc7af5024: 486 Kombinationen aus Anfangstempo (0.5, 1, 2), Beschleunigung (0, 0.3, 0.8), Kopplung (0, 0.4, 1), Öffnungszeitkonstante (0.3, 1.5, 3), aktiviertem/deaktiviertem Übergang und Drehimpuls (0, 1, 3). Je 101 gleichmäßig verteilte Zeitpunkte, insgesamt 49.086 Zustände. Verglichen wurden Weg, Radius, Öffnungsanteil, Geschwindigkeit, Abstand, vorzeichenbehafteter Abstand, Druckantrieb, Druckdosis sowie alle drei Heatmap-Größen und Farben. Maximale absolute numerische Abweichung: 2.7000623958883807e-12; keine Phasen- oder Farbabweichungen. Alle 437 HTML-Tags stimmen in Reihenfolge und Inhalt überein. Das ist ein Domain-Regressionsvergleich, kein visueller Browser- oder Mobilgerätetest.
