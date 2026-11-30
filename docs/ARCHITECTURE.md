# Architektur

Die aktuelle Version ist eine eigenständige HTML-Anwendung ohne externe Laufzeitabhängigkeiten. Die Schichten liegen in einer Datei, sind aber über Klassen logisch getrennt.

| Klasse | Verantwortung |
| --- | --- |
| PortalDomain | Parameter, Kontaktzeit, numerische Stützstellen, Zustandsinterpolation und Phasen |
| LoadDomain | Lokale Belastungsgrößen, Farbskalen und Radiusprofil |
| CanvasSurface | Canvas-Größe, Pixeldichte und Zeichenkontext |
| VortexRenderer | Perspektivische 3D-Projektion, Oberflächen-Heatmap, Partikel und Kamera |
| GraphRenderer | Darstellung zeitlicher Modellverläufe |
| Simulation | Zeitsteuerung und Simulationszustand |
| DrawerController | Drawer-Navigation |
| App | UI-Bindung und Animationsschleife |

## Datenfluss

UI-Parameter → PortalDomain → vorberechnete Zustandsreihe → interpolierter Zustand → Renderer und Live-Anzeige.

Die Phasentexte werden über eine zentrale PHASES-Konfiguration ausgewählt. Heatmap-Modi sind in LoadDomain konfiguriert. Die Animation verwendet requestAnimationFrame und Canvas 2D mit räumlicher Projektion; kein WebGL erforderlich.

## UI

Hauptansicht mit Simulation, Messwerten, aktueller Phase und Transportsteuerung. Sim Core enthält Parameter und Graphen; die zweite Drawer-Ansicht ist eine zusammenhängende scrollbar lesbare Abhandlung. CSS-Media-Queries passen die Ansicht an Desktop und Querformat an.

## Mögliche Weiterentwicklung

Bei wachsendem Umfang können Domain, Application, Presentation und Tests in eigene ES-Module aufgeteilt werden. Aktuell existieren keine separaten Build-Module, keine API und keine Datenbank. Die Modellkonstanten sind im Quellcode definiert; die Dokumentation ist keine zusätzliche zur Laufzeit geladene Konfiguration.

## Lesbarkeitskonventionen

Vier Leerzeichen pro Einrückungsebene, aussagekräftige englische Variablennamen, separate Anweisungen pro Zeile, Kommentare zur Modellmotivation und den Verantwortlichkeiten. MODEL bündelt die wesentlichen Modellkonstanten. App trennt Heatmap, Messwerte und Formeln in eigene Methoden; VortexRenderer trennt Projektion, Kamera und Linienzeichnung. HTML und CSS sind strukturiert formatiert. Die Anwendung bleibt absichtlich eine einzige offline lauffähige HTML-Datei.
