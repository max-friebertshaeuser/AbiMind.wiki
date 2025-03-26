## AbiMind
- Flutter Frontend
- Firebase Auth & Realtime DB 
- Login-stuff, Auswahl an Aufgaben 
- Zeichenquatsch - Zeichnen / Aufgaben lösen inApp
- Modus auf Zeit vs einzelne Aufgaben 
- Übersicht Fortschritt 
- Korrektur / Erklärungsansicht

## Backend 
- Python Backend 
- S3 Storage - Files und so, Firebase? oder Custom
- GPT Dev / API Access 
- Korrekturprompt zusammenbasteln
	- Evtl einzelne Aufgaben splitten statt volles Abi
	- Standardprompt schreiben
	- Überlegung: Handschrift in Latex umschreiben? 
	- Überlegung: Pdf-Lösungen einlesen oder einfach gpt hinklatschen? 
	- Testen: Wie funktionieren Folgefehler und sowas? 
	- Zeichnungen 

## Tasks 
- Schrifterkennung testen
- Korrektur testen (Lösungen vs Übung als LateX/Schrift)
- Flutter App Setup (inkl. Icons, Theme, etc) 
- Backend Setup


## Flutter-Seite
- Login / Registration Flow
- Main Menü (*Gamemode - einzelne Aufgaben/volles Abi durchrechnen* )
	- Status / Progress Screen
- Aufgabenauswahl
- Zeichenview (evtl. Splitscreen)
- Abschlusssubpage (alles sehen was du abgibst)
- Korrekturscreen
	- Korrekturen
	- Erklärungen
	- Fehler melden
- History speichern  (in Firebase als Strings / LateX)

### Flutter Sachen
- latex package? 
- zeichen package
- Material Design Themes & Icons 
- Figma vordesign

## Backend 
- Datenbank
- handwriting OCR
- Python Backend (Django)
	- Authentication - Login / Registration
	- Datenendpoints (History / Stats, Aufgaben, Erklärungen, Zeichenkram, Korrektur)
	- Post Korrektur
          - Umwandlung Schrift => LateX(?)
          - GPT Anfrage      

## Ideen
- Mathefußball
- *Lernsession* 