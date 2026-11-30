# Modell und Forschungsannahmen

## Ausgangspunkt

Die hydrodynamische Analogie setzt hypothetisch voraus, dass das Higgs-Feld kollektive, wasserähnliche Strömungseigenschaften entwickeln kann. Im Standardmodell ist es ein skalares Quantenfeld. Eine entsprechende Flüssigkeitsdynamik, eine Kopplung an ein eintretendes Objekt und eine Raumzeitpassage sind hier zusätzliche, nicht bestätigte Modellannahmen.

Die Nullgrenze bezeichnet den Ort des modellierten Kontakts, nicht einen nachgewiesenen Ereignishorizont. Abstand und Halsradius sind verschiedene Größen. Der Abstand kann null werden, während der Halsradius endlich bleibt.

## Bewegung

Normierte Startdistanz: 4. Mit Anfangstempo v₀ und Beschleunigung a:

- d(t) = 4 − v₀t − ½at²
- v(t) = v₀ + at
- Kontaktzeit bei a = 0: t_c = 4/v₀
- Kontaktzeit bei a > 0: t_c = 8/(v₀ + √(v₀² + 8a))

## Radiusentwicklung

B = R²; d₊ = max(0,d); P* = g v²/(1+(d₊/0.32)⁴).

dB/dt = 4ν − S B + 0.4 P*

Die Diffusion des quadrierten Kernradius ist durch viskose Wirbelmodelle (Lamb-Oseen) motiviert. Die lineare Streckung und der zusätzliche Druckantrieb bilden ein vereinfachtes Reaktionsmodell; P* ist kein gemessener Druck. B wird pro Zeitschritt bei eingefrorenem Antrieb exponentiell aktualisiert und auf [0.0001, 1.55²] begrenzt. Die Zustände werden zwischen den Stützstellen interpoliert.

## Parameter

| Parameter | Standard | Bereich |
| --- | ---: | --- |
| Anfangstempo v₀ | 1 | 0.5–2 |
| Beschleunigung a | 0 (konstantes Tempo) | 0–0.8 im Beschleunigungsmodus |
| Objektkopplung g | 0.8 | 0–1 |
| Öffnungszeitkonstante | 1.5 | 0.3–3 |
| Spezifischer Drehimpuls L | 1 | 0–3 |
| Anfangsradius | 0.055 | fest |
| Diffusion ν | 0.008 | fest |
| Streckungsrate S | 0.35 | fest |
| Zeitschritt | 0.005 | fest |
| Mindestwartezeit nach Kontakt | 2 | fest |

Alle Werte sind normiert, keine SI-Messdaten.

## Öffnung

Erst ab t_c + 2 wird die Druckdosis integriert. Eine geglättete Schwellenfunktion der Dosis (Beginn bei 0.25, Übergangsbreite 0.5) aktiviert die Öffnung. Der Öffnungszustand wächst mit der verbleibenden Differenz zu 1 und der einstellbaren Zeitkonstante. Ohne Kopplung bleibt die Dosis null. Die Geometrie interpoliert zwischen Trichter und Zylinder; eine zusätzliche Passage wird nur bei positiver Öffnung gezeichnet.

Diese Regel ist bewusst hypothetisch und keine Konsequenz der Navier-Stokes-Gleichungen.

## Belastungsgrößen

Bei idealisiertem konstantem spezifischem Drehimpuls L gelten u = L/R, aᵣ = L²/R³, |du/dR| = L/R². Die logarithmischen Farbskalen sind pro Messgröße fest (100, 100000 bzw. 1000 als Obergrenzen). Die Radialbeschleunigung ist Kraft pro Masse, nicht Materialspannung; der Geschwindigkeitsgradient ist keine berechnete Schubspannung.

## Weiterführende Prüfung

Zunächst wären die Feldgleichungen, Randbedingungen, Energie- und Impulserhaltung und eine physikalisch begründete Objektkopplung herzuleiten. Danach wären numerische Konvergenz, Stabilität, unabhängige Messungen und gegebenenfalls eine Raumzeitmetrik zu prüfen. Ein geometrisch dargestellter Durchgang belegt weder Materietransport noch Zeitreise.

Theoretische Orientierung: Navier-Stokes-Strömungsmechanik, Lamb-Oseen-Wirbel, Higgs-Mechanismus und analoge Gravitation. Es werden keine experimentellen Rohdaten oder nachgewiesenen Higgs-Portalparameter behauptet.
