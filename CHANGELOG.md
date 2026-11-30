# Änderungsverlauf

## 4.0 – Aktueller importierter Stand

- Kontinuierliches Radius-Reaktionsmodell mit Diffusion, axialer Streckung und hypothetischer Objektkopplung.
- Verzögerte, belastungsabhängige Öffnung, die bei geringer Kopplung ausbleiben kann.
- Responsive Simulationsoberfläche, Heatmap, Live-Formeln und bebilderte Theorie.
- Wasseranalogie als zentrale Voraussetzung der Higgs-Feld-Hypothese.
- Import in das private Repository und Integration der proprietären PSPC-1.0-Lizenz.
- Verlinkung von Repository, Profil und Lizenz in der Anwendung.
- Erweiterte Projekt-, Modell-, Architektur- und Validierungsdokumentation.

## Frühere Entwicklungsstände (Zusammenfassung, keine separaten Git-Tags)

- 3.0: verzögerter Phasenübergang, zusammenhängende Abhandlung.
- 2.0: dynamische Belastungs-Heatmap und responsive App-Struktur.
- 1.x: ursprüngliche Wirbelvisualisierung; anschließend Umstellung auf ein einziges Ausgangssystem mit erst entstehender Passage.

Die früheren Stände sind hier als Entwicklungsübersicht beschrieben, nicht als separate Releases oder rekonstruierte Git-Historie.

## 4.0 – Lesbarkeitsrefactoring

- HTML und CSS strukturiert formatiert; JavaScript mit aussagekräftigen Namen, zentralen Modellkonstanten, dokumentierten Verantwortlichkeiten und kleineren UI-Methoden neu organisiert.
- Eigenständige HTML-Datei und bestehende Modellregeln erhalten; Fokusnavigation berücksichtigt jetzt auch Links im Theorie-Drawer.
- Regression: 486 Parameterkombinationen mit je 101 Zeitpunkten (49.086 Zustände), unveränderte Phasen und Heatmap-Farben; maximale absolute Abweichung der verglichenen numerischen Werte ca. 2,7 × 10⁻¹². Kein neuer Browser-Laufzeittest.
