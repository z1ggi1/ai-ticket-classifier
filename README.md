Arbeitsdokumentation: Automatisierte Ticket-Klassifizierung mittels KI
1. Hintergrund & Zielsetzung
Im IT-Support (User Helpdesk) gehen täglich unzählige Anfragen unstrukturiert per E-Mail oder Formular ein. Die manuelle Vorsortierung und Priorisierung dieser Tickets kostet wertvolle Zeit und bindet Ressourcen.
Das Ziel dieses Projekts: Ein Prototyp, der eingehende Support-Tickets vollautomatisch analysiert, den Inhalt versteht und sie ohne menschliches Zutun in die passenden Fachkategorien einsortiert.
2. Systemvoraussetzungen & Einrichtung
Um das Skript auszuführen, wird eine funktionierende Python-Umgebung benötigt. In diesem Projekt wurden Visual Studio Code (VS Code) und Jupyter Notebooks verwendet.

Benötigte Software-Bibliotheken:
Vor dem ersten Start müssen die folgenden Programmpakete über die Kommandozeile (Terminal) installiert werden:
transformers: Die Schnittstelle zu modernen KI-Modellen.
torch: Das mathematische Fundament im Hintergrund (PyTorch).
pandas: Ein Werkzeug, um Daten in Tabellenform zu strukturieren.


Befehl zur Installation:
Bash
pip install transformers torch pandas


3. Funktionsweise des KI-Modells
Wir nutzen ein sogenanntes Zero-Shot-Klassifikationsmodell (Modellname: facebook/bart-large-mnli).
Der Vorteil: Dieses Modell wurde bereits von Experten mit riesigen Textmengen trainiert und versteht die deutsche (und englische) Sprache sinngemäß.
Die Funktionsweise: Wir müssen der KI keine Trainingsbeispiele füttern. Wir geben ihr lediglich den Ticket-Text und eine Liste von Kategorien vor. Die KI berechnet dann für jede Kategorie eine Wahrscheinlichkeit, wie gut der Text dazu passt.
4. Ablauf des Programms (Schritt-für-Schritt)
Das Programm ist in fünf logische Abschnitte unterteilt:
Schritt 1: Laden des Modells
Das Programm startet die KI-Pipeline. Beim allerersten Start lädt Python das KI-Modell (ca. 1,6 GB) sicher aus dem Internet herunter und speichert es lokal auf dem PC. Bei jedem weiteren Start wird es direkt geladen.
Schritt 2: Dateneingabe (Die Tickets)
Es wird eine Liste mit typischen Praxisbeispielen aus dem Helpdesk-Alltag definiert. Diese Texte simulieren die eingehenden Kundenanfragen (z.B. Serverausfälle, Outlook-Fragen oder Hardware-Defekte).
Schritt 3: Definition der Ziel-Kategorien
Wir legen fest, welche "Körbe" für die Sortierung bereitstehen. In unserem Fall:
Hardware Defekt
Software & Berechtigungen
Kritischer Systemausfall
Anwenderfrage / Beratung
Gebäudemanagement
Schritt 4: Die KI-Analyse (Die Schleife)
Das Programm geht nun Ticket für Ticket durch. Die KI liest den Text, vergleicht ihn mit den fünf Kategorien und ermittelt den Spitzenreiter sowie die prozentuale Sicherheit der Zuordnung.
Schritt 5: Strukturierte Ausgabe
Die Ergebnisse werden gesammelt und mithilfe der pandas-Bibliothek in einer übersichtlichen Tabelle ausgegeben.
5. Ergebnis & Auswertung
Das Modell glänzt durch sein "Textverständnis".
Beispiel: Das Ticket "Unser Haupt-Fileserver reagiert nicht mehr" enthält nicht das Wort "Ausfall". Dennoch erkennt die KI den Sinnkontext und ordnet es mit über 90% Sicherheit der Kategorie Kritischer Systemausfall zu.
Vorteil für den Betrieb: Kritische Tickets können sofort alarmiert werden, während einfache Anwenderfragen automatisch in eine Warteschlange mit niedrigerer Priorität wandern.
6. Fazit und nächste Schritte
Der Prototyp beweist, dass moderne Open-Source-KI ohne tiefgreifendes Vortraining komplexe Textaufgaben im IT-Betrieb automatisieren kann.
Mögliche Erweiterungen für den Produktiveinsatz:
Anbindung an eine Datenbank: Direktes Auslesen der Tickets aus einem echten Support-System (z.B. Jira, Matrix42 oder ServiceNow).
Automatische Antwort: Wenn die KI eine "Anwenderfrage" mit über 95% Sicherheit erkennt, könnte automatisch ein passender Link aus der Wissensdatenbank an den User geschickt werden (Self-Service).
