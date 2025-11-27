### Reihenfolge für das Protokoll: MP, FH, MF

**Treffen am 28.11.2025 (Protokoll MF)**
1. Aktuelles
- Evaluation FH Dortmund nicht erreichbar
 
2. Übersicht der Bausteine
- Reihenfolge: alphabetisch, thematisch (nach Hochschule), ?
- Spalte Build-Status: Relevanz (auch für Externe)?
- Spalte ECTS: hinzugefügt, ergänzen = Begleitmaterial (?!)

3. Sachstandsbericht
- Vorlage von MP - was ist noch zu ergänzen?
  - Beobachtungen der anderen Hochschulen zum Lernerfolg der Studenten ergänzen
  - Status Videos in Bochumer Bausteinen ergänzen
  - Begleitmaterial BO: Welche Bausteine gibt es, nach welchem Konzept sind sie strukturiert und wie werden Lernpfade erstellt
  - Beschreibung für das Skript zum Erstellen der Lernpfade aus Pythonbausteinen (MF)
  - BUW Zeitschätzung für Übersetzung der Bausteine ergänzen (MF / LA)

4. TIB AV
- Bochumer Bausteinvideos hochladen

5. Übersichtsrepo der Bausteine anlegen "einmal alles bitte"
- für R entbehrlich, da es bereits Bausteinsammlungen gibt (?!)
- für Python

**Treffen am 10.10.2025 (Protokoll: MP)**
1. Aktuelles

2. Fehlersuche https://bausteine-der-datenanalyse.github.io/m-sensordatenanalyse/output/book/
  - eine Div mit 4 Doppelpunkten eingeleitet
  - bestes Vorgehen für Aktualisierung der SciPy-Version --> einfach lokal bauen

3. m-datenfitting baut kein book https://github.com/bausteine-der-datenanalyse/m-datenfitting-und-optimierung
  - MF stellt die Action ein

4. Dies und das

  - m-datenfitting: zeit[1:] oder zeit[:-1] ? --> eine Frage mit Tiefe, die Expertise aus dem Bereich der numerischen Modellierung erfordert
  - Terminfenster Videodreh --> Videolabor angefragt
  - Fahrplan jocse --> Fokus auf Bausteine und Prozesse für Python
  - engl. Bausteine pushen --> A. wird noch mal erinnert

**Treffen am tbd (Protokoll: FH)**
1. Aktuelles

2. Autorschaft Bausteine
  - MF fehlt in w-python, w-python-minimal, w-pandas
  - FH in allen Bausteinen ergänzen
  - Ggf. in jedem Baustein Autorschaft ergänzen.
  - Beispiel:

::: {.border #Lizenz}

:::: {layout="[20, 80]"}
![](skript/00-bilder/CC-BY.svg){fig-alt="Symbol des Lizenzhinweises Creative Commons BY"}

Bausteine Computergestützter Datenanalyse von Lukas Arnold, Simone Arnold, Florian Bagemihl, Matthias Baitsch, Marc Fehr, Franca Hollmann, Maik Poetzsch und Sebastian Seipel. Methodenbaustein Datenfitting und Datenoptimierung von Maik Poetzsch und Simone Arnold ist lizensiert unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Das Werk ist abrufbar auf [GitHub](https://github.com/bausteine-der-datenanalyse/m-datenfitting-und-optimierung). Ausgenommen von der Lizenz sind alle Logos Dritter und anders gekennzeichneten Inhalte. 2025

::::

Zitiervorschlag

Arnold, Lukas, Simone Arnold, Florian Bagemihl, Matthias Baitsch, Marc Fehr, Franca Hollmann, Maik Poetzsch, und Sebastian Seipel. 2025. „Bausteine Computergestützter Datenanalyse. Methodenbaustein Datenfitting und Datenoptimierung. <https://github.com/bausteine-der-datenanalyse/m-datenfitting-und-optimierunge>.

BibTeX-Vorlage

```
@misc{BCD-m-datenfittung-und-optimierung-2025,
 title={Bausteine Computergestützter Datenanalyse.  Methodenbaustein Datenfitting und Datenoptimierung.},
 author={Arnold, Lukas and Arnold, Simone and Bagemihl, Florian and Baitsch, Matthias and Fehr, Marc and Hollmann, Franca and Poetzsch, Maik and Seipel, Sebastian},
 year={2025},
 url={https://github.com/bausteine-der-datenanalyse/m-datenfitting-und-optimierung}} 
```

:::


**Treffen am 05.09.2025 10 Uhr (Protokoll: MP)**
1. Aktuelles

2. Status w-python, w-pandas
  - fertig, kann Marc S. sich die Bausteine angucken? 
  - w-pandas und w-python kann er sich angucken, w-python-minimal hat keine Priorität (wenn Zeit ist)

3. Link m-einlesen-strukturierter-datensaetze
  - die Repos vereinheitlichen (output, Unterstrich)?!
    - a-energiedatenanalyse/output/book/
    - m-einlesen-strukturierter-datensaetze/_book/

  - GitHub pages hat ein Problem mit den Unterstrichen am Anfang eines Ordnernamens
    - der Unterstrich zeigt an, dass es keine eigenständige Datei ist, sondern, dass die Datei irgendwo eingelesen wird

  - Marc passt die action an, dass die ReadMe bearbeitet werden kann, ohne dass der Baustein gerendert wird.


**Treffen am 06.08.2025 13 Uhr (Protokoll: fällt aus :-) )**

1. Rückblick aufs Projekt

**Treffen am 30.07.2025 10 Uhr (Protokoll: MF)**
1. Aktuelles
- 

2. Übersicht Bausteine
  - Wir brauchen eine Seite, auf der Interessierte sich die verfügbaren Bausteine anschauen können
  - Namen auf Kanban-Board, Repositorien, Übersicht der Bausteine vereinheitlichen & ggf. aufräumen
  - Stichpunkte:
    - a-auswertung_fds_daten (Unterstriche ersetzen, == a-brandanalyse?!)
    - a-Datenanalyse mit ChatGPT (Leerzeichen in URL ersetzen, klein schreiben)
    - Bausteine mit Präfix bcd- & Suffix BO anpassen (korrekte Präfixe, Suffix streichen, Leerzeichen entfernen)
    - w-python-minimal (Unterschied zu w-python - behalten, eigener Baustein?!)
    - w-matplotlib-uni-dortmund (?!)
  - Fürs Protokoll: Keine PDF-Inhalte mehr
  - Übersicht werden wir auch als Material für Interessierte benötigen.

* Aktualisieren de Übersichts Seite in Github (bis 08.08.25) https://github.com/bausteine-der-datenanalyse/bcd-dokumentation/wiki/%C3%9Cbersicht-der-Bausteine
* Wie Englische Bausteine benennen in Übersicht
* Aufräumen der Repositories
    * Bausteine die irgendwie privater Natur sind werde aus dem Repo genommen (Matplotlib, Bausteine montieren, book builder)
* Florian füllt Abschlussbericht aus

3. Übersetzung der Bausteine
  - Projekttreffen 24.09.2024 Wuppertal: Übersetzung fertiger (Werkzeug- und Methoden-)Bausteine im selben Repository
  - Übersetzung aller Bausteine für Veröffentlichung in jocse erforderlich und praktikabel?!

* Eigentlich sollten zumindest ein paar Anwendungsbausteine übersetzt werden sollen. Werden das nochmal im Projekttreffen erarbeiten
* Bepsrechung im nächsten Projekttreffen

4. TIB AV
  - Videos sind verfügbar - Untertitel wurden automatisch erstellt (Deutsch + Englisch)
  - Lizenzvereinbarung für CC BY 3.0 / 4.0 von allen Personen im Video benötigt
  - Einbetten klappt nicht
    - {{< video https://av.tib.eu/media/70436 >}}
    - {{< video https://av.tib.eu/player/70436 >}}
    - <iframe width="560" src="https://av.tib.eu/player/70436" allow="fullscreen" style="aspect-ratio: 16 / 9;"></iframe>
    - Download-Link abgreifen (ähnlich zu: https://www.hsbi.de/elearning/goto.php?target=fold_1227966)
* Iframe Variante nicht in Preview sichtbar aber in HTML selber dann nutzbar

  - DOI der Serie: https://doi.org/10.5446/s_1954
  - a-energiedatenanalyse
    - Bausteinvideos BCD.nrw (2) https://doi.org/10.5446/70437
    - Bausteinvideos BCD.nrw (1) https://doi.org/10.5446/70436


**Treffen am 02.07.2025 10 Uhr (Protokoll: FB)**
1. Aktuelles

  - Mittelweiterleitung
  - Präsenztreffen: Anreise und Agenda

2. Veröffentlichung im Journal of Computational Science Education https://jocse.org/
  
- Repräsentation der verschiedenen Bausteine (Python vs. R; enzyklopädische vs. zugängliche Werke; thematischer Schwerpunkt - idealerweise Lernpfad aus w-, m- und a-Bausteinen)
  - Evaluation, Erfahrungsberichte ?!
  - Wer schreibt (mit)? Wer hat Zeit?

3. (digitale) Konferenz mit den LOI-Hochschulen / Landeshochschulen

  - Planung: Termin, Inhalt, Zuständigkeit - was ist überhaupt realistisch?


**Treffen am 04.06.2025 10 Uhr (Protokoll: MP)**
1. Ursachensuche merge conflict m-Sensordatenanalyse

**Treffen am 07.05.2025 10 Uhr (Protokoll: MP)**
1. Marc stellt Bausteinübersicht vor
  - Wenn es eine action gibt, prüft die Funktion, ob die letzte Ausführung erfolgreich war.
  - Frage: Sollen die Bochumer Bausteine online gebaut werden? --> Im nächsten Projekttreffen am 12. Mai klären.
  - Praktisch: Die Übersicht besteht aus den Links auf das Repository

2. Projektabschlussplanung (MP)
  - Stand der Anträge auf Weiterbeschäftigung
    - MP: Rückmeldung zur Übergabe an die Gremien idealerweise am Freitag
    - FB: Keine offizielle Rückmeldung von Personalabteilung, 2 Jahre Laufzeit wären bis Mitte November 2025 + ggf. unverausgabte Mittel für SHK
    - MF: ab Oktober eine Promotionsstelle bei Lukas (3/4 Stelle)
    --> klären, ob und wie Beschäftigung in BCD möglich und falls ja, mit welchem Umfang
    --> MP stößt trilateralen Austausch der Finanz- und Personalabteilungen an, um zu schauen welche Mittel noch verfügbar sind und umverteilt werden können (Hinweis auf Promotionsstelle, Hinweis auf Elternzeit)
  - Status Videodrehs
    - MF: Dreht die Videos vermutlich alleine wg. Terminproblemen LA (mit Videolabor in Dortmund)
    - FB: SS und MB wollen ein anderes Format: Screencasts

3. ILIAS-/Moodle-Backup-Dateien für ORCA.nrw
  - MF hat Funktionalität getestet, FB müsste einen Testkurs beantragen, MP hat noch keine Rückmeldung vom ILIAS-Team erhalten.
  - MF testet noch einmal mit Baustein-HTML und ganzem Repo

4. merge m-sensordatenanalyse (MP, MF)

**Treffen am 17.04.2025 11 Uhr (Protokoll: MF)**
1. Florian fehlt im Zitiervorschlag in allen Bausteinen
2. Sicherheitsanalyse rendert seltsam. Branch wird neu aufgesetzt.
3. Numpy Fitting scheint in der neuen Verion im Output ncht os trivial zu sein. Einfachheit in der Bedienung wie bei R ist nicht gegeben.

**Treffen am 09.04.2025 13 Uhr (Protokoll: FB)**
1. Aktuelles

Evaluation in Dortmund hat nun 5 Teilnehmer erreicht.

2. Abgabemodalitäten ORCA.nrw oder wie kriegen wir BCD in ein ILIAS-/Moodle-Format?

Eine Abgabedatei (entweder ILIAS oder Moodle, vermutlich Moodle). 
Lösungsideen:
  * Wir speichern stupide alles
  * Wir erstellen Kurse mit Links

3. Geplottete Elemente für ein Book irgendwie als Action erzeugen und nicht in einem figure-html Ordner hochladen?

Erwartungen aufschreiben für weitere Besprechung mit MF.

4. Ordnerstruktur und Aufteilung in der Dateien in Skript und Aufgaben

* Punkt für die Agenda des nächsten Onlinetreffens.
* Momentane Vorlage ist das umgearbeitete Repository für Energiedatenanalyse von MF

  - MP: Kann ich ein neues Repo anlegen oder muss ich etwas beachten?
    * QMDs in Unterordner, Index.qmd im Hauptordner

**Treffen am 12.03.2025 11 Uhr (Protokoll: MP)**
1. Aktuelles

2. Brainstorming zu Matthias' Musterlösungswünschen (Erläuterung durch Florian)
  - MB stellt in den Moodle-Kursen Links zu den Übungsblättern bereit. Die Links werden per GitHub-Action aus .qmds erstellt. 
  - MB möchte, dass wenn die Studis eine Lösung einreichen, die Musterlösung verfügbar ist.
  - Die Musterlösung wird auch aus .qmds erstellt und der Link ist "verschlüsselt" (dass man ihn nicht erraten kann).
  - Im Repository sieht man die Musterlösung trotzdem

Mögliche Lösungen
  - private / extra Repos für die Musterlösungen (können aber nicht so leicht bearbeitet werden)
    - GitHub pages funktioniert nicht mit privaten Unterrepos

3. Umgang mit Daten/Datenquellen, die wir nicht hochladen dürfen, aber essentiell für Inhalt der Bausteine sind (Erläuterung durch Florian)

  - bspw. Verkehrsdaten
  - Dummy-Daten erstellen mit runif (sd = Originaldaten, mean = Originaldaten)
  - Daten im Skript runterladen und die Auswertung lokal machen
  - einfach mal fragen, ob man für das Lehrprojekt die Daten nutzen und im Repo zur Verfügung stellen kann

4. HTML mit Mermaid rendern

  - Das Problem ist, dass Marmaid eine Chromium-Instanz aufruft, um die Grafiken zu rendern und das stürzt zufällig ab. Dafür gibt es bereits Quarto Issues.
  - Beim Rendern auf GitHub kommen Warnungen
  - --> Als Bilder einbinden

5. Videoskript w-python

  - MP sendet das Skript MF zu

**Treffen am 08.01.2025 (Protokoll: MF)**
1. Aktuelles
2. BCD Logo

  - Tablogo: im YAML-Header funktioniert favicon nur für Quarto Books (und Websites), in HTML geht es so:
```
## Logo im Browsertab
### Logo in Quarto Books
favicon: "skript/00-bilder/favicon_bcd_new.svg"

### Logo in HTML
include-in-header:
  text: |
    <link rel="shortcut icon" href="skript/00-bilder/favicon_bcd_new.svg" />
    <link rel="icon" type="image/x-icon" href="logo.ico">
```

  - Logo über dem toc (MF hat es im w-NumPy über der sidebar). Optionen:
```
## Inhaltsverzeichnis / table of contents
toc: true
toc-title:  |
  Leitfaden zur Erstellung von Bausteinen  

  ![](skript/00-bilder/logo_bcd_new.svg)
```

  - die Logo Einstellungen müssen unter format: html: eingetragen werden (sonst stürzt bei mir das Erstellen der PDF ab)
  - wie man das Logo in die PDF kriegt, habe ich nicht getestet

```
## Formatoption / formating options
format:
  html:
    ## Logo im Browsertab
    ### Logo in Quarto Books
    favicon: "skript/00-bilder/favicon_bcd_new.svg"
    
    ### Logo in HTML
    include-in-header:
      text: |
        <link rel="shortcut icon" href="skript/00-bilder/favicon_bcd_new.svg" />
        <link rel="icon" type="image/x-icon" href="logo.ico">
    
    default-image-extension: svg
    code-copy: true # hover is default
  pdf:
    cite-method: biblatex
    biblio-title: Quellen
    default-image-extension: pdf # Vektorgrafiken werden als PDF eingebunden / vector grafics are embedded as PDF

```
 - MF: schickt neues Logo per Mail
 - Logo in der der PDF Datei nicht so schön  

3. Styleguide

  - language: de oder language: de-DE (w-NumPy)? (MF?!)
  * Einstellung ist egal, MF ändert zu de
  - Lizenzhinweis aktualisiert: "Ausgenommen von der Lizenz sind alle Logos *Dritter* und anders gekennzeichneten Inhalte."

  To Do:

  - Ergänzen: bausteinübergreifende Quellenverwaltung. Marc: Wenn man ein Quarto Projekt anlegt, kann man global den Pfad setzen.
  -> MF schreibt script
  - Ergänzen: Anleitung Quarto Book ?!
  -> Verweis auf Quarto Web Anleitung
  - Im Styleguide steht noch eine Passage: #### Verwendungsvorschlag Callout Blocks in den Bausteinen {#sec-Verwendungsvorschlag}  
    - ergänzen der Bochumer-Elemente (?!)
  -> Verschieben auf nächste Woche

4. w-Python
  - MP hat bereits über grundliegende Datentypen und Operatoren geschrieben. Es folgen Containertypen und typische Operationen (Loops, Funktionen schreiben)

**Treffen am 17.12.2024 (Protokoll: FB)**
1. Aktuelles
2. Nachlese Projekttreffen

**Treffen am 13.11.2024 (Protokoll: MP)**
1. Aktuelles


**Treffen am 09.10.2024 (Protrokoll: MF)**
1. Aktuelles
2. Barrierefreiheit

  - fig-alt fehlt für das Lizenzsymbol: `![](skript/00-bilder/CC-BY.svg){fig-alt="Symbol des Lizenzhinweises Creative Commons BY"}`

3. BCD Logo im Styleguide: Wo, wie groß?
![LogoBCD](https://github.com/user-attachments/assets/fc1e3d5b-f1dc-40c5-93df-306c5e5fcee8)
  - Marc probiert mal ein bischen rum
4. Konfigurationsdatei oder Frageliste der Evaluation aus Dortmund zur Verwendung der Evaluation in Bochum.

  - finaler Fragebogen sollte heute Nachmittag online sein (sollten wir noch einmal sichten)

  - Fragebogen geht an MP und kann an HSBO/BUWU weitergeleitet werden - Umfrage in Eigenregie oder über System der FHDO möglich

5. Hollywood goes Dortmund: Erster Videodreh am 30.10.

6. Verschwindende Bilder auf GitHub (w-Pseudocode, Grafik unter 3. Was ist Pseudocode?)

  - Ersatzrepository für Pseudocode-HTML
  - Marc richtet sich an Github und fragt mal nach 
 
**Treffen am 04.09.2024 (Protokoll: FB)**
1. Aktuelles

2. Zitiervorschlag in den Bausteinen. Eindeutige Zuordenbarkeit der Autorschaft (GWP).

    - Beispiel a-Energiedatenanalyse: https://bausteine-der-datenanalyse.github.io/a-energiedatenanalyse/energiedatenanalyse.html
  * MP schlägt vor Hinweis für Zuordenbarkeit zu erstellen, wer genauer Autor des Bausteins ist. FB und MF finden den Beispielvorschlag akzeptabel.

3. w-Pandas: Wer (MP?) und Was?

    - Struktur pd.DataFrame und pd.Series
    - Umgang mit Dictionaries
    - Zeitreihen in Pandas (datetime Funktionen)
    - Pandas plot Funktion (Unterschiede zu matplotlib)
    - Pandas random Funktion (Unterschiede zu random.random) [keine Ahnung?!]
  * Wer (MP!) und seltene Zusätze von MF und FB

4. Zusätze für w-NumPy

    - Übung mit mehrdimensionalen Datensätzen?
    - Multiplikation von Matrizen

  * Vorschau BCD-Treffen
	3 Videos:	Teaservideos (in 2 Versionen: 90 Sekunden und 5 Minuten) 
			Das Wichtigste
			Lehrstuhlvideos
	Nur Methodenbausteine zweisprachig
	Drehtage für Videos?

**Treffen am 24.07.2024 (Protokoll: MP)**
1. Aktuelles

  - 3 Bausteine vorläufig fertig: Pilotbaustein Numpy, a-Energiedatenanalyse, w-pseudocode

  - nächster Baustein MP: Einlesen strukturierter Datensätze 

    - Idee: Zweisprachig für Python und R schreiben. Mögliches Problem: Grafiken werden doppelt erzeugt

2. Verzeichnisstruktur für englische Bausteine - eigenes Repo?

  - Kommt auf die Agenda für BCD-Projekttreffen

3. Lokalisierung von Querverweisen: Lösung oder Quarto issue  
(war bereits Thema am 15.05.2024, Quarto issue ist offen unter https://github.com/quarto-dev/quarto-cli/issues/8281)

  - nte-title, nte-prefix usw. gehen für HTML, nicht für PDF (in der Div muss eine ID vergeben werden: {#imp-ID .callout-important}

```
lang: de
language:
  de:
    crossref-imp-title: "Definition"
    crossref-imp-prefix: "Definition"
    crossref-lst-title: "Code-Block"
    crossref-lst-prefix: "Code-Block"
    crossref-nte-title: "Beispiel"
    crossref-nte-prefix: "Beispiel"
    crossref-tip-title: "Tipp"
    crossref-tip-prefix: "Tipp"
    crossref-wrn-title: "Hinweis"
    crossref-wrn-prefix: "Hinweis"

```

  - To Do MP: Styleguide aktualisieren

4. Direktlinks auf die Baustein-HTML in der README wie in <https://github.com/bausteine-der-datenanalyse/w-python-numpy-grundlagen>

  - im Repo: settings - Pages (linke Leiste) - Link unter "Your site is live at" kopieren und Dateiname der HTML anfügen



**Treffen am 26.06.2024 (Protokoll: MF)**
1. Aktuelles
  * NumPy Baustein ist gut angekommen.
  * Marc stellt Fragebogen rein, damit Maik da mal reinschauen kann
  * Maik kontaktiert Umfragen-Beauftragte
2. Vorgehensweise bei zu großen Rohdaten für Github?
  * Florian hat große Datensätze (>300 Mb)
  * MP: Option geteilter Sciebo-Ordner <https://hochschulcloud.nrw/de/hilfe/webinterface/teilen-link.html>
     * Nachteil: man braucht einen Sciebo-Zugang
     * Marc schlägt öffentliche Links vor
  * Alternative Datensatztypen? Es gibt ein R Datenformat. Maik schlägt vor, dass wir direkt auch auf den Ursprung verlinken.
  * Datensätze nur das nötigste Speichern um Daten klein zu halten.
  * MP: Datei packen?!
3. Lizenzdatei (MF)
  * Lizensdatei in jedes Repository packen (siehe NumPy-Baustein). Regel erstellen, das jeder Baustein automatisch mit licence Datei erstellt wird.
4. pd.Series.plot.bar() vs. pd.Series.plot.line()
```
import pandas as pd
pd.set_option("display.precision", 2) # places after decimal for floats
import matplotlib.pyplot as plt
import random as rd

# Testdaten erzeugen.
n_values = 100
data = []
for i in range(n_values):
  zahl = rd.random()
  data.append(zahl)

data = pd.Series(data)
print(data)

# plotten
plt.subplot(2, 1, 1)
data.sort_values(ascending = False)[::4].plot.bar()
plt.title(label="Ein sortiertes Balkendiagramm für jeden 4. Wert")

plt.subplot(2, 1, 2)
data.sort_values(ascending = False)[::4].plot.line()
plt.title(label="pd.Series.plot.line(): Sortierung funktioniert nicht")

plt.tight_layout()
plt.show()
```

![pd Series plot line Fehler](https://github.com/bausteine-der-datenanalyse/bcd-dokumentation/assets/159253291/c21e1a94-5a28-425c-8a3a-f1202915a709)

Die Erklärung / Lösung:
pd.Series.plot.line() stellt xy-Koordinaten dar. Werden keine x-Koordinaten übergeben, wird der Index benutzt. Der Index wird in sortierter Reihenfolge dar. Dadurch wird sort_values rückgängig gemacht. Man kann das mit reset_index(drop = True) umgehen.

(MF) Alternativ geht auch: `data.sort_values(ascending = False,ignore_index=True)[::4].plot.line()`

5. Marc Stellt Profiles vor und zeigt, dass man mehrere Bücher mit unterschiedlichem Inhalt rendern kann.

**Treffen am 12.06.2024 (Protokoll: MP)**
1. Aktuelles
  - Marc hat den NumPy-Baustein hochgeladen.
2. Farbpalette standardisieren (Python und R, hauptsache barrierefrei)?
  - Florian verwendet aktuell: https://ggplot2.tidyverse.org/reference/scale_viridis.html
  - Diese ist seit Version 2.0 die default colormap in matplotlib.
  - Die Farbpalette soll Farbenblindheit entsprechen, das entspricht aber nicht dem Empfinden von MP
  - Probieren, ob einfarbige Paletten wie "Blues" besser funktionieren. Diese können bei Bedarf um eine weitere Palette wie "Reds" erweitert werden.
3. Querverweise im Text - Gestaltungsoptionen (Hyperlink?).
  - Hyperlinks klappen nur, wenn das Zielrepo Teil des Buches ist.
  - Querverweise in _voraussetzungen.md sammeln --> ggf. Skript erstellen, dass die Zielkapitel mit in ein Projekt holt bzw. einen Hinweis darauf ausgibt. 
4. Zweisprachigkeit Python und R?!
  - Erst mal alles in der jeweiligen Sprache bauen und dann muss man sich im Dreierteam absprechen, wie die Übersetzung umgesetzt wird.
  - Für die englischsprachige Übersetzung muss vermutlich auch der Code überarbeitet werden (Variablenbezeichnungen)

**Treffen am 29.05.2024 (Protokoll: FB)**
Teilnehmer: FB, MF, MP
1. Aktuelles
2. Verständnisfrage von FB zum Kanban-Board bei fertigen Bausteine, die noch Referenzen zu noch nicht erstellten Inhalten benötigen.
  - MF und MP sagen Baustein als fertig deklarieren und dann neues To-Do mit Referenzen erstellen
3. Datensätze einlesen in R und Python als Bausteine getrennt oder gemeinsam?
  - vermutlich zuerst getrennt und dann später kombinieren
4. Numpy-Baustein von MF kurz vor Fertigstellung und wird als eigenes repository bald hochgeladen.

**Treffen am 15.05.2024 (Protokoll: MP)**
Teilnehmer: FB, MF, MP
1. Aktuelles

2. Bug, Feature oder User Error: Quarto Issues für Anfänger
  - _Mermaid geht nicht im Callout Block https://github.com/quarto-dev/quarto-cli/issues/9677_
  - Mermaid geht nur als erstes Panel im panel-tabset, engine stürzt ansonsten ab
    - Ein ähnlicher Fall ist schon offen (Hier werden die Diagramme aber abgeschnitten.): 5145  
      <https://github.com/quarto-dev/quarto-cli/issues/5145>
      - im Kommentar https://github.com/quarto-dev/quarto-cli/issues/5145#issuecomment-2114276722 gemeldet
    - 9031 „mermaid diagrams do not render inside a tabset”  
      <https://github.com/quarto-dev/quarto-cli/issues/9031>  
      Hier geht es darum, dass mermaid nicht rendert

  - Mermaid in R-Codezelle (in panel-tabset) <https://github.com/quarto-dev/quarto-cli/issues/9693>
  - Einbindung mehrerer html-Dateien
    - 2 minimale, aus Text bestehende HTML-Dateien lassen sich problemslos einbinden. Es liegt also an den komplexen H5P-Dateien, womit die Quarto-Leute wohl nicht helfen können (auch angesichts des backlogs)
  - Lokalisierung von Querverweisen auf Callout-Blocks (nte-title, nte-prefix usw.)
    - bereits offen unter 8281 <https://github.com/quarto-dev/quarto-cli/issues/8281>

Vorgehen allgemein: 
  - Testen mit der aktuellen Quarto-Version, auf der Quarto-GitHub-page <https://github.com/quarto-dev/quarto-cli> gucken, ob schon jemand issues und discussions ein ähnliches Problem angemerkt hat (auch is:open entfernen, falls es schon ein gefixtes Problem gibt)
  - Meldung via Issues - New Issue - Bug report 
  - Code um den Fehler zu reproduzieren + Umgebung angeben + Quarto check ausführen


**Treffen am 24.04.2024 (Protokoll: MF)**
Teilnehmer: FB, MF, MP
1. Aktuelles
  - Maik teilt mit, dass studentische Hilfskraft Pilotbaustein durchgearbeitet hat. Anmerkung kleine Beispielaufgaben in regelmäßigen Abständen einbinden, da sonst Übungsaufgaben nur am Ende kommen -> zu lang bis Wissen abgefragt wird.
  - Marc teilt mit, dass Frontseite der Organisation nun schicker aussieht (keine Einrichteseite mehr und Titel angepasst)
2. Styleguide
  - Marc schlägt Änderung vor für Vektrographiken. Quarto kann automatisch SVG in PDF umwandeln ([Quarto](https://quarto.org/docs/prerelease/1.3/pdf.html)). Dazu muss aber Dateiendung .svg an Datei beibehalten werden und librsvg installiert sein. Marc kümmert sich um Änderung des Styleguides.
  - Maik fügt Zitiervorschlag zu Stylguide hinzu
  - CSS-Hinweis kann aus Styleguide entfernt werden
  - yml Option: engine Knitr braucht zusätzlichen Kommentar
  - Tabsets Beispiel sollte nicht für unterschiedliche Programmiersprachen sein (Python und R wird ja getrennt gehandhabt) sondern allgemein gehalten werden.
  - Optionen für Codeblöcke sind soweit vollständig und werden aber ergänzt sollten weitere Optionen benötigt werden.
3. GitHub Push eines neuen Repos (Pseudocode)
  - Unklar wie Bausteine in Github abgelegt werden. Maik lädt Testbaustein hoch, damit andere diesen schonmal einsehen können. Maik wird diesen Baustein aber noch aktualisieren. Gemeinsames pushen des Repositorys.
4. Vorplanung Werkzeugbaustein BOW/DO Python
  - Marc hat mit numpy-Baustein "begonnen" und Maik setzt sich an Energiedatenanalyse-Baustein sobald Pseudocode fertig ist. 

***

**Treffen am 10.04.2024 (Protokoll: FB)**
Teilnehmer: FB, MF, MP

1. Aktuelles
2. Git für Dummies
* MP hat git grundlegend verstanden
3. Migration von diesem Wiki zu bausteine-der-datenanalyse/bcd-dokumentation (Marc)
* Wiki umziehen zur Organisation. BCD-Dokumentation erstellen: Agendapunkt für Projektreffen am 11.04.
* Dieses Repository redundant/komplett löschen?
4. Stand der Pilotbausteine
* MP plant  nächster Woche mit einer ersten vorstellbare Version und Testung der SHK : 
  * Momentane Arbeit Flussdiagramme mit mermaid
  * Aufpassen bei Syntax und Kommentaren
  * Theme von mermaid immer in quarto anpassen

***

**Treffen am 03.04.2024 (Protokoll: MP)**
Teilnehmer: FB, MF, MP

1. Aktuelles
* FB ist mit Kapiteln 1 und 2 des Skripts von MB fertig
  * die optische Gestaltung wird noch abgestimmt
  * Der Block zu Wahrscheinlichkeitstheorie wird mglw. verschoben

2. Styleguide
* Umgang mit dekorativen Grafiken: Lizenzhinweis nach TULLU-Regel in Div ::: {.border}

![grafik](https://github.com/lu-kas/BCD/assets/159253291/683f65fa-21c7-4835-ae5e-fdf998eab7d1)

  * Dadurch wird das Quellenverzeichnis nicht mit inhaltlich unbedeutenden Quellen gefüllt
* MF hat den Styleguide gepusht unter BCD Styleguide --> FB übernimmt

3. Quarto Profiles https://quarto.org/docs/projects/profiles.html
* MF: Man kann verschiedene YAML-Dateien definieren, z. B. für ein Buch mit mehreren Kapiteln. Dann kann man sich ein Buch mit ausgewählten Kapiteln erstellen lassen. Ebenfalls ist es möglich, verschiedene Variablen zu übergeben, um z. B. nur R-Code rendern zu lassen, etwa um einen Kurs Datenanalyse mit R zu erstellen.
  * MP: Problematisch bleiben dann die Formulierung in den Texten, z. B.: „Im Folgenden finden Sie ein Beispiel für R und Python“ (auch: Querverweise auf andere Bausteine)

4. Beschreibbares Textfeld: H5P-Element exportable text area kann nicht in tabset panel integriert werden
* MF: HTML-Textfeld geht  
<textarea id=“test” name=“test” rows="4" cols="50"></textarea>


5. GitHub Actions, Desktop Clients und Mergen
* In VS Code kann man sich in GitHub einloggen – da kann man alle Aktionen für GitHub auswählen
* Mit RStudio muss man den Client benutzen.
  * Wenn eine Datei mehrfach parallel bearbeitet wird, müssen die Änderungen gemerged werden – das war nach den Erfahrungen von FB nicht so einfach
  * MF: Es hat sich bewährt, auf verschiedenen Branches zu arbeiten.
    * Main Branch:  das, was die Leute später sehen und nie kaputt gehen sollte
    * 2 Development Branches für Florian und Matthias, auf denen gearbeitet wird und deren Entwicklungen regelmäßig in den Main Branch gemerged werden.
  * MF: Im GitHub-Ordner werden die Branches zusammen gespeichert. Um in einen anderen Development Branch zu schauen, muss der eigene Development Branch vorher gepusht werden.
  * MF: Bei Arbeitsbeginn sollte zunächst GitPull ausgeführt werden, um den aktuellen Stand vom Repo lokal zu holen. Vorher kann mit GitStatus geprüft werden, ob die lokale Version niedriger ist als die im Repo.

***

**Treffen am 13.03.2024 (Protokoll: MF)**

Teilnehmer: FB, MF, MP
1. Aktuelles
* Zoom löscht je nach Accountart die Chatnachrichten nach 7 bzw. 14 Tagen. Es wird nochmal nach permanenter 
Verängerung gefragt.
2. Erster Entwurf Styleguide
* Maik stellt aktuellen Stand des Styleguides vor. Muss von Florian und Marc gesichtet 
und ergänzt (z.B. Codeblöcke) werden. Marc fängt an mit Sichtung und leitet Dokument dann an Florian weiter.
3. Callout-Boxen
* Marc stellt kurz vor das callout-Boxen nur mit Hilfe von Filtern zu implementieren sind und Forderungen 
nach einer vereinfachten Lösungen stetig in github eintrudeln.
4. Besprechungstermin für pdd Dokument noch offen.

***

**Treffen am 06.03.2024 (Protokoll: FB)**

Teilnehmer: FB, MF, MP
1. Aktuelles
2. Soll das PDD in das Wiki überführt werden?
3. Handreichungen zu einzelnen Bausteinen erstellen / Vollständiges PDF als Handreichung für Lernende deklarieren?
4. Ersteindruck: Typst keine sinnvolle Alternative zur LaTeX PDF-Erstellung
5. Erstellung von interaktiven Aufgaben : 
     * Möglich für R-Code mithilfe von Extension webR https://github.com/coatless/quarto-webr
     * (noch) keine Möglichkeit für python
6. Serifenlose Schriften verwenden für Barrierefreiheit

***

**Treffen am 21.02.2024 (Protokoll: MP)**

Teilnehmer: FB, MF, MP
1. Aktuelles
2. Zoom-Chat-Gruppe einrichten (erledigt)
* Chat-Gruppe für die kleine Frage zwischendurch - Einrichtung durch Marc Fehr. Unverschlüsselte Kommunikation funktioniert, sobald man sich wechselseitig als Kontakt hinzugefügt hat.
3. Minesweeper in JavaScript mit Quarto
* MP: Idee, im Baustein Pseudocode einen Lösungsalgorithmus für das Spiel Minesweeper entwickeln zu lassen. Problem: Es gibt mehrere Varianten des Spiels.
     * Lösung schnell und einfach: mit Bildern und Link auf Minesweeper Online arbeiten. <https://minesweeper.online/de/>
     * Lösung elegant: Einbindung des Spiels in JavaScript aus dem CC-BY Repositorium <https://github.com/krisb1220/minesweeper> --> Lohnt aber nur, wenn es wenig Aufwand macht.
4. Verfahren für Formatvorlage / Styleguide
* MP erarbeitet eine erste Vorlage, die dann in der Gruppe abgestimmt / weiterbearbeitet und dann im Projekttreffen vorgestellt wird
     * Bereitstellung via GitHub