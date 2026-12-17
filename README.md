DocBase AI 0.22
Verbesserte Textblock-Zuordnung, doppelte Titel, farbige Originalfelder (heuristisch), Wischgesten auf Text innerhalb eines Kapitels, Kapitelmerkliste im Backup. Original-Fallback bleibt. Keine PDFs enthalten. Vor Update Backup erstellen.

## 0.17
Regionale Textprüfung mit begrenzter Pixeltoleranz, native Schrift, Hervorhebung fetter Zeilen, grössere Zuschnittabstände, nicht fixierter Lesekopf. Unsichere Regionen bleiben Originalausschnitte; vollständige Originalseite bleibt verfügbar. Keine Änderung der Datenbank. iPhone-Test erforderlich.

## 0.22
Bildoperatoren schützen Bildbereiche vor horizontaler Teilung; Textzuordnung wird auf Eindeutigkeit geprüft. Angepasste Pixeltoleranz für native Textblöcke; zusammenhängende fette Zeilen bleiben zusammen. Heuristisch, kein Nachweis vollständiger Layouttreue. Originalansicht und Datenbank unverändert.

0.22: gewichtete Kapitel und Synonyme, kürzere Fundstellen, Gruppierung. Keine Embedding-Suche.

## Wischgesten
Links/rechts blättert in allen Lesemodi, an Kapitelgrenzen zum Nachbarkapitel. Originalseiten ebenfalls. Vertikales Scrollen und Bilddialog bleiben separat. Semantische Suche unverändert.


## 0.23
Optionale lokale mehrsprachige Bedeutungssuche (Beta), WASM, Hybrid-Ranking. Erstdownload erforderlich; Index nur im RAM. Bestehende Stichwortsuche und Datenbank unverändert. iOS-Kompatibilität und Offlinebetrieb nicht geprüft.

## 0.23.2
Separate IndexedDB für Float32-Suchvektoren; Speicherung je Batch, Wiederaufnahme, Inhaltsfingerabdruck, Indexverwaltung im Setup. Automatische Indexierung nach Aktivierung beim PDF-Import. Index nicht im PDF-Backup; kann neu aufgebaut werden.

Tactical UI: dezente Navigation, Suchzugriff, optionaler Vollbildmodus, kompakte Pfeile, Tag-/Nachtmodus. PDF-Import im Setup. Auf iOS praktisch testen.

## 0.23.3
Kompakte Bibliothek mit Dokumentkarten und Verwaltungsmenü, separate Anzeigenamen, kompakter Kapitelkopf, einmalige Seitenzahl, dezente Lesemodus-Auswahl. Bestehende Datenbanken unverändert.

## 0.23.5.1
Gruppierte Einstellungen, Schalter, Index-Soll/Ist-Anzeige, einheitliche Version. Index zurücksetzen löscht nur Vektoren; erneuter Aufbau separat.

Hotfix 0.23.5.1: Schalterabmessungen gegen globale Checkbox-Regeln abgesichert.

## 0.23.5.1 Beta
Automatik: einfache native PDF-Pfade als SVG für geeignete Bildausschnitte; strenger Pixelvergleich gegen PDF.js, sonst unveränderte Rasterdarstellung. Keine OCR oder allgemeine Raster-Vektorisierung. SVG wird beim Lesen erzeugt, nicht dauerhaft gespeichert. Randgeste links: Vollbild verlassen, Kapitelübersicht oder Bibliothek bzw. zurück zur Leseposition. iOS kann Randgesten selbst übernehmen. Beide Funktionen im Setup abschaltbar. Vor Einsatz auf dem Gerät prüfen.


Interactive edge swipe: finger tracking, cancellation, reduced motion setting, PDF icon. Preview uses last available view snapshot or a destination label. iOS testing required.

## 0.23.5.12
Randgeste mit Pointer Capture und touch-action:none in einer 16 px breiten Zone ab 8 px vom linken Rand. Direkte Transformation ohne Transition beim Ziehen; Animation erst beim Loslassen. iOS-Systemrand bleibt reserviert. Gerätetest erforderlich.

### 0.23.5.12
Kapiteltitel klappen Unterkapitel auf und zu. Rechtes Buchsymbol öffnet die Seite. Kapitelbearbeitung unter Dokument verwalten.

### 0.23.5.12
Doppeltipp-Zoom für Originalseiten und Grafiken, 250 %, animierte Rückkehr und Verschieben im Zoom.

### Kapitelhierarchie
Hauptkapiteltitel in der themeabhängigen Akzentfarbe, Unterkapitel in normaler Textfarbe.

## 0.23.5.12
Kapitel ohne Neuaufbau umschalten, kurze Compositor-Animation, keine DOM-Kopie bei Navigation, reduzierte Observer-Arbeit und kein Vollbild-Blur.
