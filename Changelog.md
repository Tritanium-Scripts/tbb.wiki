## Table of Contents
Here is the complete **changelog** grouped by each major project.
1. [Tritanium Bulletin Board 1.5+](#tritanium-bulletin-board-15)
2. [Tritanium Bulletin Board 2](#tritanium-bulletin-board-2)
3. [Tritanium Bulletin Board 1.2.3](#tritanium-bulletin-board-123)

## Tritanium Bulletin Board 1.5+
```
**********************************************************
Tritanium Bulletin Board 1.5+ - Changelog (German version)
Last changed: 2024-05-30 (Version 1.10.1)
**********************************************************

30.05.2024: Version 1.10.1 (offiziell)
    - Typenfehler korrigiert
    - Smarty auf Version 4.5.3 aktualisiert
    - Boterkennung verbessert
    - Wertefehler korrigiert
    - Dokumentation aktualisiert
    - Passwörter mit alten Hash werden beim Login automatisch auf neuen Hash migriert
    - Mögliche SSL-Zertifikatsprobleme bei cURL behoben
    - Versionscheck bei GitHub via cURL korrigiert
    - Ungültige Seitenangabe nicht mehr möglich

17.03.2024: Version 1.10.0 (offiziell)
    - Fehler beim Hinzufügen von leeren speziellen Benutzer- und Gruppenrechten behoben
    - Umstellung auf Composer und dessen Autoloader
    - Smarty auf Version 4.4.1 aktualisiert
    - Umstellung und Nutzung der Features und Syntax von PHP 7.4 (= Mindestversion)
    - Mögliche Enkodierungsprobleme bei "Zuletzt hier am" in der Profilansicht behoben
    - Formatierung des Quellcodes mit Leerzeichen statt Tabs
    - Unterstützung für Plug-ins mit vielen Stellen zum Einhaken
    - Neue Konfigurationswerte!
    - Globale Konstanten als Klassenkonstanten
    - Verwalten von Plug-ins im ACP
    - Planen und Verwalten von Ereignissen für die Kalenderansicht im ACP
    - Anzeige von geplanten Ereignissen in der Kalenderansicht mit Pop-up für mehr Details
    - Verwalten von Themenpräfixen in den jeweiligen Foreneinstellungen im ACP
    - Themen und Umfragen mit (farbigen) Präfixen
    - Editieren von Beiträgen mit Präfixauswahl des Themas/Umfrage für (S-)Mods und Admins
    - Hochladen von Bildern erkennt WebP-Format
    - Hochladen von Dateien gegen Directory Traversal abgesichert
    - Cache-Problem von leeren Admin- & Moderatoren-Smileys behoben
    - WIO-Liste nur für Mitglieder anzeigbar
    - Laden von Steam-Errungenschaften wahlweise per Steam Web API (benötigt Zugangsschlüssel)
    - Clickjacking-Schutz auch via Content Security Policy Level 2
    - Download von vCards in Version 4.0
    - Geburtstag als neues Profilfeld
    - Anzeige von Geburtstagen in der Kalenderansicht
    - Mehr Kalendereinstellungen im ACP
    - Auswahl von BBCode und Smileys beim Schreiben von PNs
    - PHP 9 kompatibel
    - Sperren von einzelnen E-Mail-Adressen oder ganze Bereiche davon
    - Verwalten von E-Mail-Sperren im ACP
    - Gruppen können auch eine Farbe für die Namen ihrer Mitlieder vorgeben
    - Farbige Hervorhebung von Mitgliedern in WIO-Box auch außerhalb nutzbar
    - Hashes von Passwörtern basieren nun auf SHA3-512
    - Forenverwaltung um optionale Bilder ergänzt
    - Anzeige von Foren mit Grafik in der Forumübersicht
    - Verwendung von disk_free_space() lässt sich nicht mehr aktivieren wenn Befehl deaktiviert
    - Boterkennung verbessert
    - Standard für maximale Dateigröße zum Hochladen auf 5 MiB erhöht
    - Dokumentation aktualisiert und FAQ ergänzt
    - Über [img]-BBCode eingebundene Bilder werden nicht mehr breiter angezeigt als das Forum selber ist
    - Mögliche Enkodierungsprobleme der Monatsnamen bei externer Anzeige behoben
    - Glüh- und Schattenschrift nicht mehr IE-only
    - Alle Schriftfarben auch bei Glüh- und Schattenschrift zur Auswahl

10.12.2023: Version 1.8.1 (offiziell)
    - Mögliche Enkodierungsprobleme der Monatsnamen im Kalender behoben
    - Fehlende PHP 8 Kompatibilität bei "Alle Foren als gelesen markieren"
    - Smarty auf Version 3.1.48 aktualisiert
    - Fehlende PHP 8 Kompatibilität bei neue Umfrage erstellen
    - Beitragslink nach Editieren des ersten Beitrags eines Themas korrigiert
    - RSS-Feed mit gelöschten Beiträgen korrigiert
    - Dokumentation aktualisiert

31.12.2021: Version 1.8.0 (offiziell)
    - Umzug zu GitHub: https://github.com/Tritanium-Scripts/tbb
    - Warnung bei Moderatorenanzeige ab PHP 7.2 behoben
    - Benachrichtigung per E-Mail über neue PNs erfolgt nur es keine anderen ungelesenen PNs gibt
    - [flash]-BBCode entfernt
    - Boterkennung verbessert
    - PHP 8 Kompatibilität; die Mindestversion ist nun PHP 5.3
    - Smarty auf Version 3.1.40 aktualisiert
    - Automatisches Einloggen aktualisiert auch "Zuletzt hier am"
    - Neue Konfigurationswerte!
    - Profile nur für Mitglieder anzeigbar
    - Dokumentation aktualisiert
    - Suche nach neuen Forumversionen umgestellt auf github.com
    - Neue Kalenderansicht für planbare Ereignisse und Jubiläen von Mitgliedern
    - ICQ-UIN-Link aktualisiert

31.12.2020: Version 1.7 (offiziell)
    - Datenstrukturfehler bei Neuberechnung der Zähler behoben
    - Anzeige von Bots in WIO- und WWO-Boxen
    - ICQ-UIN-Link aktualisiert
    - Boterkennung verbessert
    - Neue Konfigurationswerte!
    - Löschmodi für differenziertes bis kein Löschen von Profilen
    - Dokumentation aktualisiert
    - Optionaler Link für Datenschutzerklärung
    - Vorkonfigurierte Datenschutzerklärung gemäß DSGVO
    - Neue Benutzer müssen vorhandene Datenschutzerklärung akzeptieren
    - Copyright-Jahreszahl aktualisiert
    - Fehler bei Seitenberechnung im RSS-Feed und der Suche korrigiert
    - Smarty auf Version 3.1.36 aktualisiert
    - Themen für alle Mitglieder jederzeit (de)abonnierbar
    - Benachrichtigung per E-Mail über neue private Nachrichten
    - Verlust von Beiträgen in größeren Themen bei Aktualisierung von Views behoben
    - Aufruf von unbekannten oder fehlenden Modulen endet mit passenden HTTP-Statuscode

07.08.2016: Version 1.6.5 (offiziell)
    - Fehlerhafter Link bei Benachrichtigungen von Moderatoren behoben
    - Mögliche Umlautdarstellungsprobleme im Firefox behoben
    - Alle HTML Kopfbereiche überarbeitet und vereinheitlicht
    - Neuer [iframe]-BBCode
    - Fehler beim automatischen Einloggen, nachdem ein neues Passwort angefordert wurde, behoben
    - Mögliche Enkodierungsprobleme ab PHP 5.6 behoben
    - Ungültiges HTML durch Parsen des ;) Smileys durch bestimmte ISO-8859-15 Zeichen behoben
    - Fehler bei Generierung von Rangbilder behoben, wenn kein Rang für eine bestimmte Anzahl von Beiträgen definiert ist
    - Fehler bei Löschen des eigenen Profils über das ACP behoben
    - Fehlerhafte Weiterleitung mit SID bei "Alle Foren als gelesen markieren"-Link behoben
    - ICQ-UIN-Link aktualisiert
    - Editieren der Homepage bei Benutzer bearbeiten im ACP
    - Copyright-Jahreszahl aktualisiert
    - cURL mit Unterstützung für gzip-komprimierte Steam-Webseiten
    - Smarty auf Version 3.1.30 aktualisiert (PHP 7 Kompatibilität)

04.01.2015: Version 1.6.4 (offiziell)
    - Manuelles Nachverfolgen von Weiterleitungen wenn cURL dies nicht unterstützt
    - Verkürzte Thementitel von letzten Beiträgen komplett sichtbar als Tooltip
    - Mögliche XSS-Schwäche bei der Behandlung von Session-IDs behoben
    - Mitgliederliste nur für Mitglieder anzeigbar
    - Smarty auf Version 3.1.21 aktualisiert
    - Ungültiges HTML durch Parsen des ;) Smileys behoben
    - Copyright-Jahreszahl aktualisiert

02.02.2014: Version 1.6.3 (offiziell)
    - Irreführende PHP-Warnungen auf schlecht konfigurierten Systemen bei Erstregistrierung tauchen wirklich nicht mehr auf
    - Verwendung des Edge-Modus im Internet Explorer
    - Laden von Steam-Spielen und -Errungenschaften mittels cURL als Alternative bei fehlender Unterstützung von Zugriffen auf entfernte Dateien
    - Smarty auf Version 3.1.16 aktualisiert
    - Copyright-Jahreszahl aktualisiert

27.12.2012: Version 1.6.2 (offiziell)
    - Potenzieller Fehler beim Speichern der Zeitzone behoben
    - Fehler bei der Anwendung des ausgewählten Datenschutzmodus von IP-Adressen behoben
    - Potenzielle Probleme bei der Darstellung von englischen Zeiten behoben
    - Potenzielle Endlosschleifen bei der Suche, bei Wartungsfunktionen und beim Versand von Newslettern behoben
    - Smarty auf Version 3.1.12 aktualisiert
    - Leere Kategorien ohne Foren werden nicht mehr angezeigt
    - Irreführende PHP-Warnungen auf schlecht konfigurierten Systemen bei Erstregistrierung tauchen nicht mehr auf
    - Anzeige der aktuellen Uhrzeit im Seitenkopf auf Basis der eingestellen Zeitzone

16.03.2012: Version 1.6.1 (offiziell)
    - Falsch gesetzten Anker bei den neuesten Beiträgen korrigiert
    - Deutsche Sprachstrings korrigiert
    - Fehler behoben, dass ein Admin seine Rechte verliert wenn er sich selber als Moderator beim Hinzufügen eines neuen Forums einträgt
    - Aufrufe von unbekannten Modulen werden geloggt
    - Keine möglichen leeren Einträge beim Loggen von unbekannten Modi in öffentlichen Modulen mehr
    - Automatisches Sperren einer IP-Adresse nach spätestens zehn Aufrufen von unbekannten Modi
    - Mögliches Fehlverhalten von disk_free_space() wird abgefangen
    - Dokumentation aktualisiert und alleiniges Update der Template-Engine beschrieben
    - Smarty auf Version 3.1.8 aktualisiert
    - Fehler bei Datumsanzeige mit Text und bestimmten Datenkonstellationen behoben
    - Copyright-Jahreszahl aktualisiert
    - Enkodierungsprobleme bei externer Anzeige der neuesten Beiträge behoben

04.11.2011: Version 1.6 (offiziell)
    - Fehler bei Anzeige der neuesten Beiträge nach heruntersetzen der Anzahl behoben
    - Neue Konfigurationswerte!
    - Option für verkürzte Darstellung von Seitennavigationsleisten
    - Sprachstrings überarbeitet, korrigiert und ergänzt
    - 1.5.5-spezifischer Fehler bei Ergänzung von Spezialrechtüberprüfung für Beitrag bearbeiten in der Themenansicht behoben
    - Überprüfung der Endungen von hochgeladenen Dateien unabhängig von Groß-/Kleinschreibung
    - Stufe für PHP-Fehlermeldungen einstellbar
    - Spamschutz mit Wartezeit zwischen dem Erstellen von neuen Beiträgen
    - Zeitlich begrenztes Bearbeiten von neu erstellten Beiträgen möglich
    - Dokumentation aktualisiert
    - Datenschutzmodi für differenziertes bis kein Speichern von IP-Adressen
    - Testfunktion für die Templateinstallation im ACP hinzugefügt
    - Bessere Nutzung der Smarty-API
    - Überspringen von Bestätigungsmeldungen wie im TBB2 möglich
    - Weitere Nebenläufigkeitsprobleme (z.B. Besucherrekord zurück auf 0) mit separaten Sperrdateien behoben
    - Datumsanzeige wahlweise als Text mit "Gestern" und "Heute"
    - Optionale Anzeige des letzten Bearbeiters eines Beitrags
    - Ausgewählte Optionen beim Erstellen einer neuen PN gehen im Fehlerfall nicht mehr verloren
    - Postausgang für private Nachrichten
    - Fehlende SID bei "Alle Foren als gelesen markieren"-Link nachgetragen
    - Smarty auf Version 3.1.4 aktualisiert
    - Komplett neue Ajax-basierte Verwaltung der Steam-Spiele und -Errungenschaften
    - Steam-Errungenschaften eines Benutzers werden gecachet und daher schneller angezeigt
    - Speicherort- und mögliche Enkodierungsprobleme von gecacheten Steam-Spielen behoben
    - Sprungmarken für letzte, neueste und heutige Beiträge hinzugefügt
    - Automatische Berechnung der Sommerzeit; kein Wechsel der Zeitzone mehr nötig
    - Präzisere Berechnung der Beiträge pro Tag in der Profilansicht
    - Boterkennung in der WIO-Liste korrigiert
    - Anzeige von User-Agents als Tooltip in der WIO-Liste für Admins

19.05.2011: Version 1.5.5 (offiziell)
    - Smarty auf Version 3.0.7 aktualisiert
    - Automatisches Hinzufügen von [url]-BBCode kompatibel mit BBCode in Großbuchstaben
    - Kodierung von Monatsnamen in der Profilansicht korrigiert
    - Unbekannte Modi von öffentlichen Modulen werden abgefangen und geloggt
    - 1.5.3-spezifischer Fehler beim automatischen Hinzufügen von [url]-BBCode behoben
    - Maskierung von XHTML-Sonderzeichen in der Logdatei-Ansicht
    - Zurücksetzen der BBCode-Auswahllisten nach Benutzung
    - Spezialrechtüberprüfung für Beitrag bearbeiten in der Themenansicht ergänzt
    - Behandlung von ungültigen Zeichen im Forumnamen beim Versand von E-Mails
    - "Profil anzeigen"-Link nach Bearbeitung des eigenen Profils hinzugefügt
    - Suche nach neuen Forumversionen via tritanium-scripts.com und ggf. Anzeige von Neuigkeiten
    - Löschen von Benutzerrängen nur möglich wenn mindestens einer übrig bleibt
    - Cache-Problem bei nicht vorhandenen Smileys behoben
    - Hinweis in der Smiley-Tabelle im FAQ wenn gar keine Smileys vorhanden sind

10.02.2011: Version 1.5.4 (offiziell)
    - Logging-Funktion arbeitet sicherer
    - Fehler bei der internen Erfassung von freigeschalteten Benutzerkonten zu verschiedenen Anlässen behoben
    - Fehler beim Cachen von Steam-Spielen mit bestimmten Zeichen im Namen behoben
    - Datenstrukturfehler bei Aktualisierung der Themenansichten behoben
    - Loggen von Exceptions (z.B. von Smarty)

20.01.2011: Version 1.5.3 (offiziell)
    - Bestimmte ISO-8859-15 Zeichen (u.a. €) werden als Entitäten konvertiert, so dass sie als ISO-8859-1 gespeichert werden können
    - Aktualisierung des Caches beim Verwalten von Smileys korrigiert
    - Smarty auf Version 3.0.6 aktualisiert
    - Animation des Hochladen-Statusbild verbessert
    - Steam-Spiele eines Benutzers werden gecachet und daher schneller angezeigt
    - Spam-Schutz mit drei Sekunden Wartezeit zwischen dem Schreiben von neuen Beiträgen
    - Anzeige von ungelesen Beiträgen mit Forensymbolen verbessert
    - Alle Foren als gelesen markieren
    - Zusätzliche Überprüfung auf korrekte Steam-Spielenamen
    - Nochmal Fehler beim automatischen Hinzufügen von [url]-BBCode behoben
    - Fehlerhafter Link bei Benachrichtigungen von Themenabos behoben
    - Copyright-Jahreszahl aktualisiert
    - Handhabung von Logouts bei bereits ausgeloggten Benutzern verbessert
    - error_reporting Level korrigiert
    - Diverse Optimierungen

24.11.2010: Version 1.5.2 (offiziell)
    - Fehler beim Verlinken von Adressen, die kein http-Protokoll verwenden, behoben
    - Dokumentation aktualisiert
    - Indikator für angegebene Steam-Errungenschaften in der Themenansicht arbeitet eindeutiger
    - Schutz vor Auflistung der Inhalte im uploads-Ordners auf PHP umgestellt
    - Kleinere Entitätsprobleme behoben
    - Wartungsfunktion zur Neuerstellung des Themenindex im ACP hinzugefügt
    - Marginaler Fehler während des Einloggens behoben
    - Weitere BBCode-Beispiele im FAQ
    - Hochladen von Dateien mit Statusbild
    - Smarty auf Version 3.0.5 aktualisiert
    - WIO-Box-Farbe für Verbannte in Grau geändert
    - Boterkennung in der WIO-Liste erweitert
    - Mein Profil bietet Bearbeitung von Steam-Errungenschaften nur an wenn diese aktiviert sind
    - Fehler beim Versand von Formular-E-Mails bzgl. Absendername behoben

06.10.2010: Version 1.5.1 (offiziell)
    - Fehler beim automatischen Hinzufügen von [url]-BBCode behoben
    - Fehler mit beim Auslesen von Templateeinstellungen mit mehreren conf-Dateien behoben
    - Nicht lokalisierter String in den Suchergebnissen übersetzt
    - Fehler beim Zitieren von gelöschten Benutzern behoben
    - Fehler beim Verwalten der Empfänger-ID beim Versenden von PNs mit leeren Betreff behoben
    - Fehler bei [php]-BBCode behoben
    - Fehler bei [lock]-BBCode in Verbindung mit vorhandener Forumnews behoben
    - Nutzung eines nicht vorhandenen Styles wird nun abgefangen und stattdessen der Standard geladen
    - Sprachstrings überarbeitet, korrigiert und ergänzt
    - Forumversionsnummer für Templates und Sprachpakete eingeführt zwecks Mindestvoraussetzungen
    - Neuer Abschnitt über Systeminformationen in der Administration
    - Anzeige von Steam-Errungenschaften mit Datum des Freischaltens (wenn bekannt/vorhanden)
    - Steam-Errungenschaften aus Alien Swarm werden nun angezeigt
    - Indikator für angegebene Steam-Errungenschaften in der Themenansicht
    - Smarty auf Version 3.0 RC4 aktualisiert
    - Anzeige von ungelesen Beiträgen mit Foren- und Themensymbolen korrigiert
    - Themenansicht mit Links zu Beiträgen zum Kopieren
    - Heutige Beiträge listen nun Beiträge aus privaten Foren, sofern Berechtigung vorhanden ist

28.08.2010: Version 1.5 (offiziell)
    - Alle Features des TBB 1.2.3 übernommen
    - Komplett neuer technischer Unterbau in PHP 5.1 (= Mindestvoraussetzung) oder höher
    - Komplett valides XHTML 1.0 transitional
    - Code komplett mit phpDoc dokumentiert
    - PHP 6 kompatibel
    - Design als Template ausgelagert mit Smarty 3.0 als Engine
    - Leichte Anpassungen am Design an heutige Forenstandards
    - Abwärtskompatibel mit TBB 1.2.3 CSS-Dateien
    - Schreibt Daten nicht mehr im Zeichensatz des Benutzers
    - UTF-8 fähig, schreibt aber intern zwecks Ab- und Aufwärtskompatiblität in ISO-8859-1
    - Nutzt Multibyte für UTF-8, wenn möglich
    - Abwärtskompatibel mit TBB 1.2.3 Daten (Foren, Themen, Umfragen, Mitgliedern, Logs, Einstellungen, News usw.)
    - Cache-Funktionalität teils persistent
    - Automatische Spracherkennung und -auswahl
    - Aufwärtskompatibel für TBB 2.0 oder höher
    - Rang für Supermoderatoren
    - Neue Sterne bei Rangbilder
    - Admin- & (Super-)Moderatoren-Smileys
    - Neues Format für Übersetzungen auf Basis von INI-Dateien (nicht abwärtskompatibel)
    - Upload-Funktion für Dateien mit automatischer Verlinkung im Beitrag
    - Kontakt-Mail-Adresse(n) verschlüsselt mit JavaScript
    - Newsfader (Newstyp "2") nicht mehr IE-only
    - Optionaler Clickjacking-Schutz für IE 8.0, Safari und Chrome
    - Speichernutzung in technischen Statistiken
    - Alle Größenangaben in Bytes gemäß IEC 60027-2 Norm
    - WIO mit mehr Details zu Position und Zeit des letzten Klicks
    - WIO unterscheidet zwischen Bots und Gästen
    - Anzeige von Geistern in WIO und WWO für Admins
    - Anzahl von Geistern in WIO-Box in der Forenübersicht
    - Einstellbare, farbige Hervorhebung von Admins, (S-)Mods, Nutzer und Verbannten in WIO-Box
    - Credits nicht mehr IE-only
    - WWO-Box mit Rekordanzeige unter der WIO-Box
    - Datum von letzten Beiträgen als fett bei bestimmten Alter
    - Keine Cookie-Probleme mehr unter PHP 5
    - SID-Parameter in URL komplett optional
    - Hinweis-Link bei verschobenen Themen
    - Themen als wichtig anpinnen
    - Registrierungsdaten exakt, nicht mehr Monats-weise
    - Verwendung von getimagesize() ist nun schneller
    - Abwärtskompatibel mit vielen "Hacks" für das TBB 1.2.3
    - Wesentlich mehr BBCode inkl. Liste, Spoiler, erst-antworten-dann-Text, PHP-Code, Farbe, Größe und Flash
    - Kein separates Login für Admins im Wartungsmodus mehr nötig
    - Vorhandene Passwörter bleiben weiterhin gültig, bis man ein neues, angefordertes Passwort auch benutzt hat
    - Hashes von Passwörtern basieren nun auf SHA-512, wenn vom System unterstützt, ansonsten DES zwecks Abwärtskompatiblität
    - Aktuelle Uhrzeit wird im eingeloggten Zustand über der Werkzeugleiste angezeigt
    - Mitgliederliste lässt sich nun ab- und aufsteigend für alle Kritieren sortieren
    - Mitglieder pro Seite in der Mitgliederliste einstellbar
    - Mitgliederliste mit Sortierung nach ID weniger speicherintensiv
    - Unterstützung zur Präsentation von Errungenschaften aus Steam-Spielen
    - Angabe von Steam-Spielen mit Errungenschaften im eigenen Profil
    - Profilansicht mit PN-Link, "Suche alles von"-Links, vCard-Download und Errungenschafts-Listen von Steam-Spielen
    - Profilansicht mit Details zu Anmeldedatum, vor x Wochen registriert, durchschnittliche Beiträge pro Tag, letzter Aktivität und Gruppe
    - Zusätzliche Erklärungen zu den E-Mail-Einstellungen im eigenen Profil
    - Automatische Generierung von Metatags zu Keywords und Description
    - Fehlermeldungen vereinheitlicht in separaten Boxen
    - Vergabe von eigenen Spezialrängen, die normale Ränge überschreiben
    - Senden von leeren E-Mails per Formular mit Bestätigung
    - Registrierung überprüft nun auch auf bereits vorhandene E-Mail-Adressen
    - Registrierungen können zusätzlich eine Freischaltung durch Gültigkeitsprüfung der E-Mail-Adresse durch versenden eines Aktivierungscode erfordern
    - FAQ mit Übersicht zu vorhandenen Rängen und mehr Beispielen zu BBCode
    - Postfach mit "Alle markieren"-Funktion
    - PNs beantworten mit automatischem Zitat
    - Erinnerung alle x Minuten für neue PNs
    - Checkboxen auch per Beschriftung anklickbar
    - Anzahl letzter Beiträge beliebig einstellbar
    - Ausgewählte Beitragsgrafik bleibt nach Vorschau selektiert
    - Anzeige der neuesten Beiträge mit Beitragsgrafik
    - Umfragen mit unbegrenzten Antwortmöglichkeiten, keine Vorauswahlseite mehr nötig
    - Hinzufügen und Löschen von Antwortmöglichkeiten "on-the-fly" wie im TBB 2.0
    - Automatisches entfernen von SID-Parametern bei jedem neuen Beitrag
    - URLs in Beiträgen können automatisch mit [url]-BBCode versehen werden
    - Sperren von IP-Adressen für das gesamte Forum von Beiträgen aus funktioniert nun
    - Sperren von IP-Adressen von Beiträgen aus mit Rückmeldung
    - Kein "Mehr Smileys"-Fenster mehr notwendig
    - Thementitel und Beitragsgrafik können nun auch mit Beitrag bearbeiten geändert werden
    - Verschieben von Themen mit optionalen Verweis im alten Forum zur Position im neuen Forum
    - Letzter Beitrag eine verschobenen Themas kann als neuster Beitrag des Zielforum eingestellt werden
    - Links zu Beiträgen von verschobenen Themen in der Anzeige der letzten Beiträge werden auch aktualisiert
    - Suche mit neuem Algorithmus und Beachtung der maximalen Ausführungszeit des Skripts, so dass auch größere Foren ohne Timeout durchsucht werden können
    - Suche mit neuen Optionen UND, ODER, exakte Eingabe und Benutzer
    - Bereits fertige Suchergebnisse werden zwischen gespeichert
    - Suchergebnisse mit mehr Details und Beitragsansicht
    - "Cache leeren"-Funktion im ACP
    - Zähler von Themen, Beiträgen und Mitglieder neu berechnen lassen im ACP
    - Verwalten von Admin- & Moderatoren-Smileys, Templates und Logdateien im ACP
    - Zeitzonen aktualisiert
    - Mehr Optionen zu den Forumeinstellungen im ACP
    - Forumnews mit Unterstützung für BBCode und Smileys
    - Mitglieder können andere Templates und Styles auswählen
    - Angabe von maximalen Beiträgen wird für Ränge automatisch berechnet (keine 1000000 mehr als Limit)
    - Korrekte Benennung von Smileys und IP-Adressen
    - Versenden von Newslettern auch bei vielen Mitgliedern ohne Probleme oder Timeouts
    - Optionale Archivierung von verschickten Newslettern
    - Schnell antworten in der Themenansicht
    - Übersicht heutiger Beiträge
    - Externe Anzeige der neuesten Beiträge und WIO-Daten funktioniert nun auch mit geänderten Datenpfad (DataPath.php)
    - Externe Anzeige der WIO-Box mit Anzahl von Geistern und funktioniert nun auch mit geänderten Datenpfad (DataPath.php)
    - RSS Feed der neuesten Beiträge
    - Die Datenstruktur kann nicht mehr durch Tabulatoren oder Neue Zeile-Zeichen zerstört werden
    - Verbesserte Locking-Technik verhindert die Vergabe von gleichen IDs bei neuen Benutzern, Themen und Umfragen und falschen Mitgliederzahlen im Falle von DDoS-ähnlichen Attacken

Written by Chrissyx
(c) 2010–2024 Tritanium Scripts
http://www.tritanium-scripts.com/
```

## Tritanium Bulletin Board 2
```
Tritanium Bulletin Board 2 - History

Alpha 9 (0.2.0.9.20050502)
	- NEU: Alle Klassen kommen in den Ordner 'classes' => 'templates.class.php'->'classes/templates.class.php'
	- NEU: navbar.class.php ist nun für die Technik der Navigationsleiste zuständig. Bringt einige Erleichterungen und etwas
	  mehr Komfort
	- NEU: pheader.php erkennt nun an bestimmten Konstanten (IN_ADMINISTRATION, IN_EDITPROFILE), ob ein anderer oder zusätzlicher
	  Seitenkopf/-fuß angezeigt werden soll. Damit entfallen z.B. ad_pheader.php und ad_ptail.php
	- NEU: Per index.php?p=,  index.php?t=, index.php?f= und index.php?c= kann man nun auch das entsprechende Thema usw. aufrufen
	- NEU: Die vom User verwendete Sprache wird nun automatisch erkannt und, falls vorhanden, werden die entsprechenden
	  Sprachdateien automatisch verwendet
	- NEU: User können sich nun Notizen über andere User in deren Profil machen. Admins und Mods können die Notizen so schreiben,
	  dass sie auch von anderen Admins und Mods gelesen werden können
	
	- UPDATE: Supermoderatoren existieren nun nicht mehr nur theoretisch, sondern werden an den entsprechenden Stellen auch
	  als solche erkannt bzw. angezeigt und haben auch die entsprechenden Rechte
	  
	- BUGFIX: user_memo wird nun nicht mehr vergessen, damit funktioniert der Notitzzettel nun auch bei Neuinstallationen
	- BUGFIX: Die Einstellungen können nun im Profil endlich gespeichert werden (Button hatte gefehlt)
	- BUGFIX: Foren ohne Kategorie können nun wieder bearbeitet werden
	- BUGFIX: Falls ein User es nicht wünscht, wird nun auch in der Themenansicht die Emailadresse nicht mehr angezeigt
	- BUGFIX: Die Account-Aktivierung bei der Registrierung funktioniert nun wieder richtig
	- BUGFIX: HTML-Code in Foren aktivieren macht nun keine Probleme mehr
	- BUGFIX: Schreibfehler "&quotWer ist..." => "&quot;Wer ist..." in der Sprachdatei korrigiert
	- BUGFIX: Bei der Installation gibt es keine Probleme mehr mit der Tabelle profile_fields
	- BUGFIX: Sicherheitslöcher entfernt in editprofile.php
	- BUGFIX: Weiße Seite nach Speichern im Profil durch entsprechende Meldung ersetzt
	- BUGFIX: Einige Fehler bei neueren MySQL-Versionen beseitigt


Alpha 8 (0.2.0.8.20050121)
	- UPDATE: "Profil bearbeiten" komplett überarbeitet (s.u.)
	- UPDATE: "userslist.php"=>"memberlist.php" zwecks korrekter Bezeichnung
	- UPDATE: Registrierung komplett überarbeitet (s.u.)
	- UPDATE: In der Mitgliederliste werden nun die gewünschten Profilfelder angezeigt (s.u.)
	- UPDATE: Die Mitgliederliste zeigt nun auch die Ränge an, allerdings werden Moderatoren nicht richtig einsortiert
	- UPDATE: Die Seitenanzeige bei mehreren Seiten z.B. in der Themenübersicht wurde überarbeitet
	- UPDATE: Design leicht überarbeitet, CSS-Datei komplett überarbeitet
	- UPDATE: [code]-Tags werden jetzt wesentlich besser dargestellt
	- UPDATE: $db durch $DB und $lng durch $LNG ersetzt
	
	- NEU: Unter "Profil bearbeiten" gibt es nun einen Notitzzettel, den man als solchen verwenden kann
	- NEU: Man kann sich jetzt unter "Profil bearbeiten" seine Themenabos übersichtlich anzeigen lassen und gegebenenfalls löschen
	- NEU: Per Administration können nun beliebige Profilfelder erstellt werden, dazu kann eine Regex-Überprüfung angegeben werden,
	  es kann gewählt werden, ob die Felder angegeben werden müssen, ob sie bei der Registrierung angezeigt werden sollen und
	  ob sie in der Mitgliederliste angezeigt werden sollen
	- NEU: In Templates können nun andere Templates à la <templatefile:"template.tpl" /> eingefügt werden
	  
	- BUGFIX: Man kann nun Beiträge wieder bearbeiten
	- BUGFIX: Themen administrieren (Verschieben etc. funktioniert wieder) funktioniert wieder
	- BUGFIX: Die Beitragsvorschau beim Themenerstellen funktioniert jetzt
	- BUGFIX: Beim Bearbeiten von Beiträgen verschwinden nun keine Backslashes mehr
	- BUGFIX: Die Anzeige des neuesten Mitglieds in der Forenübersicht wird jetzt wieder aktualisiert
	- BUGFIX: Das Updatescript erkennt nun den gelesen-Status von PMs richtig
	- BUGFIX: Viele Kleinigkeiten...


Alpha 7 (0.2.0.7.20041116)
	- UPDATE: Die Einstellungen für ein Template werden nun nicht mehr in template_config.php, sondern template_config.cfg angegeben.
	  Damit können "böswillige" Templateersteller keinen Schaden mehr anrichten
	- UPDATE: Per .htaccess wird nun (falls unterstützt) verhindert, dass die SID automatisch angehangen wird. Falls das nicht
	  funktioniert wird es wenigstens XHTML 1.0 konform mit &amp; gemacht
	- UPDATE: Datenbankstruktur aktualisiert: Tabellen 'pms_text' und 'posts_text' entfernt und in 'pms' bzw. 'posts' integriert
	- UPDATE: Templates durch Templatecaching um ca. 85% beschleunigt, gecachte Templates werden außerdem automatisch aktualisiert
	- UPDATE: Die Datenbank verwendet nun nicht mehr den Typ DATETIME. Damit können die Zeiten besser verarbeitet werden (Zeitzonen)
	- UPDATE: Die Templateklasse wurde komplett überarbeitet und unterstützt nun auch if-Anweisungen. Praktisch alle Templates
	  konnten vereinfacht werden, Dinge wie z.B. $tpl->unset_block() werden nicht mehr benötigt.
	- UPDATE: Die Moderatoren werden nun in der Forenübersicht und in der Kategorieansicht korrekt dargestellt
	  
	- NEU: User können nun ein neues Passwort anfordern, falls sie das alte vergessen haben
	- NEU: Es kann nun eine Zeitzone für das Board bestimmt werden, außerdem kann jeder registrierte Benutzer einen persönliche
	  Zeitzone angeben
	- NEU: Die Mitgliederliste ist nun vollständig verfügbar
	- NEU: Benutzer können nun über die Administration erstellt, gesucht, bearbeitet und gelöscht werden
	- NEU: In der Forenübersicht und in der Kategorieansicht wird nun der letzte Beitrag in einem Forum nicht mehr angezeigt,
	  wenn der User kein Zugriff auf dieses Forum hat
	- NEU: Per Administration kann nun ein Newsforum bestimmt werden und das neueste Thema aus diesem in der Forenübersicht
	  angezeigt werden
	- NEU: Bestimmte statische Dinge wie z.B. die Kategorien oder die Smilies werden nun gecacht. Dadurch werden Datenbank-
	  zugriffe und damit auch Ladezeit gespart
	- NEU: Registrierte Benutzer können nun anderen Benutzern eine Email per Formular schicken, auch wenn diese ihre Emailadresse
	  nicht angezeigt haben wollen
	- NEU: Per Updatescript kann man nun eine TBB 1.2.3-Installation auf das TBB 2 updaten
	- NEU: Benutzer können (erstmal) per Administration für einen beliebigen Zeitraum gesperrt werden. Entweder dürfen
	  sie dann keine Beiträge, PMs usw. mehr erstellen oder sie dürfen sich gar nicht erst einloggen

	- BUGFIX: Bei der Vorschau beim Erstellen eines Themas wird nun kein Fehler mehr angezeigt
	- BUGFIX: Die Emailbenachrichtigung über neue Antworten enthält nun keine SID mehr
	- BUGFIX: Foren ohne Kategorie werden nun in der Administration wieder korrekt angezeigt
	- BUGFIX: In pm.php, viewforum.php und viewtopic.php einige & durch &amp; ersetzt (XHTML 1.0 konform)
	- BUGFIX: Gästenamen werden nun beim Themenerstellen und Antworten richtig gespeichert und später auch wieder angezeigt

Alpha 6 (0.2.0.6.07032004)
	- NEU: Emailadressen können bei Registrierungen nun per Zufallspasswort verifiziert werden
	- NEU: Emailadressen können bei Registrierungen nun per Aktivierungscode verifiziert werden
	- NEU: Themen können nun abonniert und deabonniert werden
	- NEU: Themen können nun geschlossen und geöffnet werden
	- NEU: Es wird nun mitgezählt und angezeigt, wie oft bzw. von wem zuletzt ein Beitrag editiert wurde
	- NEU: Signaturen werden nun unter Beiträgen angezeigt
	- NEU: Das TBB verwendet nun ein eigenes datenbankgestütztes Session-Management, das gleichzeitig die Verwendung von "Wer ist
	  online?" vereinfacht
	- NEU: Auf Wunsch werden in der Forenübersicht nun die neuesten Beiträge aus den Foren angezeigt, die man dazu ausgewählt hat
	- NEU: Falls der User die Session-ID per Cookie übergibt, wird nun keine gültige Session-ID mehr per URL übergeben
	- NEU: Besucherrekord wird nun automatisch ermittelt und in der "Wer ist online?"-Box in der Forenübersicht angezeigt
	- NEU: Die Kategoriestruktur wird nun per "Nested Set" beschrieben, was zwar eine kompliziertere Struktur ist, aber
	  eine wesentlich performantere und einfachere Ausgabe (d.h. ohne rekursive Funktionen) eines Baumes ermöglicht. Das wird vor allem
	  bei der Navigationsleiste von Vorteil sein
	- NEU: Kategorien können nun direkt angesteuert werden
	- NEU: Es werden in der Navigationsleiste nun alle "Vor-Kategorien" angezeigt
	- NEU: Es kann nun eingestellt werden, dass ein User die Boardregeln akzeptieren muss, bevor er sich registrieren kann
	- NEU: Themen können nun verschoben werden, dabei kann auch eine Referenz auf das veschobene Thema erstellt werden
	- NEU: Für jede Kategorie kann nun ausgewählt werden, ob sie standardmäßig offen oder geschlossen sein soll
	- NEU: Ränge für User eingebaut: Es können nun Ränge für eine bestimmte Anzahl von Beiträgen festgelegt werden, außerdem kann man
	  einem User einen bestimmten Rang fest zuteilen
	- NEU: Es steht nun eine Suche zur Verfügung (allerdings noch nicht alle Features funktionsfähig)
	- NEU: Avatare sind nun verfügbar. Es kann eine Standardauswahl gegeben werden, vom User kann ein Avatar hochgeladen werden und
	  es kann ein beliebiger im Internet verfügbarer angegeben werden. Dabei kann alles über die Administration gesteuert werden.
	
	- UPDATE: Einige Texte aus login.php entfernt und in lng_main.php integriert
	- UPDATE: Templateklasse wiederum verbessert: Es werden nun auch einfache Anführungszeichen bei Variablen unterstützt. Außerdem
	  wird ein Template nun mit <template:xxx> begonnen und mit </template:xxx> beendet, was etwas einfacher zu handhaben ist
	- UPDATE: Diverse Performanceoptimierungen am MySQL-Schema durchgeführt
	- UPDATE: Zitat-Layout geändert
	- UPDATE: Im Themenrückblick werden nun auch Smilies/BBCode/HTML-Code verarbeitet
	- UPDATE: Beim Erstellen von Themen/Antworten kann das Thema nun direkt geschlossen oder als wichtig markiert werden
	- UPDATE: Datumsangaben werden nun wieder mit dem Beisatz "Heute" und "Gestern" angegeben, außerdem verwendet die Funktion zum
	  Formatieren von Datumsangaben wieder die Angaben aus der Sprachdatei
	- UPDATE: Signaturen dürfen nun länger als 255 Zeichen sein und können Smilies enthalten
	- UPDATE: ad_config.php/ad_config.tpl stark vereinfacht
	- UPDATE: Die Boardstatistiken zeigen nun auch die Zeiten an, die die Datenbank benötigt hat und die Zeit, die PHP benötigt hat.
	- UPDATE: $user_id, $user_logged_in und $user_data in $USER_ID, $USER_LOGGED_IN und $USER_DATA umbenannt, um die Bedeutung besser
	  zu kennzeichnen
	- UPDATE: Sämtliche sizeof() durch count() ersetzt
	- UPDATE: Die "Wer ist online?"-Box in der Forenübersicht zeigt nun auch die Gesamtanzahl der momentanen Besucher an
	
	- BUGFIX: Gepinnte (als wichtig markierte) Themen werden nun wieder ganz oben angezeigt
	- BUGFIX: Moderatoren haben nun auch die Möglichkeit Themen zu bearbeiten, schließen/öffnen...
	- BUGFIX: Der Moderatorenstatus wird nun beim Hinzufügen eines User- bzw. Gruppenrechts korrekt verarbeitet
	- BUGFIX: Javascript-Fehler in pheader.tpl und pms_newpmreceived.tpl beseitigt, jetzt funktioniert die "Bei neuer PM Pop-Up öffnen"-
	  Funktion auch in nicht-IE-Browsern
	- BUGFIX: In pms_viewpm.tpl wurde an einer Stelle {$MYSID} nicht interpretiert
	- BUGFIX: Jetzt werden nur noch die Themen in einem Forum angezeigt, die auch zu diesem Forum gehören
	- BUGFIX: Wird der neueste Beitrag eines Forums gelöscht, wird dieser nun korrekt aktualisiert
	- BUGFIX: An einigen Stellen wurden Backslashes nicht entfernt
	- BUGFIX: Falls der Login als Admin fehlschlägt, wird nun kein (nutzloser) Link zur Administration mehr angezeigt
	- BUGFIX: In der Forenübersicht werden in der "Wer ist online?"-Box nun keine User mehr doppelt aufgeführt, falls sie doppelt
	  eingeloggt sind
	- BUGFIX: Am Ende der startup.php war eine neue Zeile, mögliche Fehler dadurch wurden also beseitigt (eventuell Probleme mit leerer
	  Seite)
	- BUGFIX: Link "Alle Foren als gelesen markieren" ist nun korrekt
	- BUGFIX: IP-Adressen werden nun vollständig gespeichert

Alpha 5 (0.2.0.5.01012004)
	- NEU: Daten werden nun nicht mehr in Dateien gespeichert, sondern in einer Datenbank
	- NEU: Ein Beitrag kann nun lediglich über seine ID direkt angesprungen werden
	- NEU: Der Themenrückblick wird nun beim Antworten angezeigt
	- NEU: Umfangreiches "Private Nachrichten"-System eingebaut
	- NEU: Bei einer neuen privaten Nachricht wird dies nun per Pop-Up angezeigt
	- NEU: Moderatoren werden nun in der Forenübersicht angezeigt
	- NEU: Gruppen komplett implementiert, User können nun auch in mehreren Gruppen Mitglied sein (<> TBB 1)
	- NEU: Ein einfaches Installationsscript richtet nun die Datenbank ein
	- NEU: BBCode-System implementiert, dabei wurde auch die Javascript-Gefahr beachtet
	- NEU: Falls entsprechende Rechte vorhanden sind, können nun Umfragen an Themen angehängt werden
	
	- UPDATE: Änderungen an der Datumsanzeige aus Version 0.2.0.4 wieder rückgängig gemacht, allerdings werden Daten des aktuellen
	  Tages fett angezeigt
	- UPDATE: "ad_forums_addcategory.tpl" verwendet nun auch die neuen Möglichkeiten der Templateklasse (-> Alpha 4)
	- UPDATE: In der Forenübersicht der Administration findet man nun bei jedem Forum direkt ein Link zu den Spezialrechten
	
	- BUGFIX: Den Standardzeichensatz von ISO-8859-1 wieder auf UTF-8 geändert, da die browserspezifischen Probleme gelöst wurden
	- BUGFIX: In den Boardstatistiken werden nun die Themen und Beiträge richtig angezeigt
	- BUGFIX: Der Nick des neuesten Mitglieds wird nun in der Forenübersicht korrekt angezeigt
	- BUGFIX: Beim Löschen eines Beitrages wird nun auch die Anzahl der Beiträge des Beitragserstellers um 1 verringert
	- BUGFIX: In der Themenübersicht kann nun nicht mehr eine höhere Seitenzahl als möglich angegeben werden

Alpha 4 (0.2.0.4.17092003)
	- NEU: Smilies integriert: Beim Erstellen von Themen und Antworten können nun bequem Smilies eingefügt werden, auch mitten im Text
	- NEU: Beitragsgrafiken: Beim Erstellen von Themen und Antworten kann nun dem Beitrag ein kleines Bild zugewiesen werden
	- NEU: GZIP-Komprimierung eingebaut, kann auch über die Administration ein- und ausgeschaltet werden
	- NEU: Beiträge können nun bearbeitet und gelöscht werden, der erste Beitrag eines Themas kann jedoch nicht gelöscht werden
	- NEU: Falls vorhanden wird nun bei jedem Beitrag die Homepage und die Emailadresse eines Users angezeigt
	- NEU: In der Forenübersicht werden nun die Boardstatistiken mit Anzahl an Mitgliedern/Themen/Beiträgen und neuestem User angezeigt
	- NEU: In der Session wird nun die IP des Users gespeichert und falls diese nicht mit der aktuellen IP übereinstimmt, wird die
	  Session gelöscht und eine Meldung ausgegeben
	- NEU: Das Board kann nun für Gäste komplett gesperrt werden
	- NEU: Die Registrierung kann nun deaktiviert werden, des Weiteren kann man eine maximale Zahl an Registrierungen festlegen
	- NEU: Die (noch nicht eingebaute) Suche kann nun entweder ganz ausgeschaltet werden, nur für Mitglieder freigegeben werden,
	  oder für alle freigegeben werden
	- NEU: Anstatt dem Namen des Boards kann nun auch ein Logo angegeben werden, dass immer ganz oben angezeigt wird

	- UPDATE: Templateklasse erheblich verbessert: Es treten nun keine leeren Zeilen mehr im endgültigen HTML-Code auf, außerdem kann
	  nun auf alle verfügbaren _Globalen_ Variablen per {$xyz} zugegriffen werden, auch auf Arrays. Andere Variablen müssen nach dem
	  alten Schema an das Template übergeben werden (per ->values) und haben nun die Form {xyz}, dürfen jetzt aber auch Arrays sein.
	- UPDATE: Die Anzahl der Themen/Beiträge in der Forenübersicht werden nun per number_format() etwas übersichtlicher (->Spischi)
	- UPDATE: Vieles aus administration.php/index.php in startup.php verlagert, damit werden eventuelle Änderungen später nicht
	  so umständlich
	- UPDATE: $CONFIG['time_format'] und $CONFIG['date_format'] entfernt, Daten werden jetzt standardmäßig mit d.m.Y H:i angezeigt,
	  allerdings wird d.m.Y eventuell mit "Heute" oder "Gestern" ersetzt
	- UPDATE: In der "Wer ist online?" Übersicht in der Forenübersicht werden nun auch Geister angezeigt, außerdem wurde die Darstellung
	  überarbeitet

	- BUGFIX: Forum arbeitet nun auch mit "magic_quotes_gpc = Off" korrekt
	- BUGFIX: User können nun ihre eigenen Themen korrekt bearbeiten, Admins können nun alle Themen korrekt bearbeiten
	- BUGFIX: Ein User sollte nun nicht mehr doppelt unter "Wer ist online?" erscheinen
	- BUGFIX: Den standard Zeichensatz des XHTML-Teils von UTF-8 auf ISO-8859-1 geändert, damit werden einige Probleme z.B. mit
	  Mozilla behoben


Alpha 3 (#09082003)
	- NEU: Links zum Bearbeiten und Löschen eines Beitrags angebracht
	- NEU: Funktionen zum Umwandeln von Smilies und verhindern von HTML-Code erstellt, vor allem der alte Fehler, dass
	  aus ") auch ein Smiley wird, wenn HTML-Code deaktiviert ist, taucht dank strtr() nicht mehr auf
	- NEU: Allgemeine Rechte (funktionsfähig) eingebaut, Spezialrechte fehlen noch
	- NEU: WhoIsOnline-Technik integriert, d.h. alle Besucher des Forums werden in einer Liste erfasst, aus der hervorgeht,
	  was ein User gerade macht, Mitglieder können beim Einloggen wählen, ob sie in dieser Liste erfasst werden wollen.
	- NEU: "Toolleiste" ganz unten in der Themenansicht integriert, von hier können User (und vor allem später Moderatoren) ein Thema
	  bearbeiten, verschieben, löschen und als wichtig markieren.
	- NEU: Themen können nun gelöscht werden, es wird nun auch der letzte Beitrag eines Forums korrekt geupdatet
	- NEU: Templateersteller haben nun wesentliche umfangreichere Konfigurationsmöglichkeiten, Sie können die Dateinamen
	  der einzelnen Templates und der Bilder bestimmen, außerdem können sie ein Kommentar über ihr Template abgeben
	- NEU: Für ein Template kann es nun verschiedene Styles geben
	- NEU: Es können nun alle bisher vorhandenen Konfigurationsmöglichkeiten komfortabel über die Administration bearbeitet
	  werden
	- NEU: Standardtemplates und -Styles können nun über die Administration ausgewählt werden
	- NEU: Nach dem Einloggen wird man nun wieder genau dorthin gebracht, wo man vor dem Einloggen war
	- NEU: Es wird nun erkannt, ob in einem Forum/einem Thema neue Beiträge sind, dies wird mit einem Bild angezeigt
	- NEU: Man kann nun alle Foren und alle Themen in einem Forum als gelesen markieren
	- NEU: Die Erkennung von Gästen und gelöschten Usern funktioniert nun wesentlich besser

	- UPDATE: Es wird nun nicht mehr die Sprache Deutsch und das Standardtemplate mit dem Standardstyle verwendet, sondern
	  die Sprache/das Template, die/das in der Konfiguration festgelegt wird.
	- UPDATE: pheader.tpl des Standardtemplates etwas erweitert (Idee vov www.mytbb.de)

	- BUGFIX: myfwrite() lädt nun die Dateien neu in den Cache
	- BUGFIX: Nicht-Administratoren haben nun kein Zugriff mehr auf die Administration
	- BUGFIX: Falls Dateien mit filetostr() öfters geladen werden, funktioniert dies nun auch dank clearstatcache() korrekt
	- BUGFIX: Themenanzahl, Beitragsanzahl und neuester Beitrag eines Forums werden nun beim Erstellen eines Themas oder einer Antwort
	  korrekt geupdatet
	- BUGFIX: Das Auf- und Zuklappen von Kategorien funktioniert nun auch bei eingeschaltetem register_globals
	- BUGFIX: Auch das Anzeigen von überlangen Thementiteln in der Forenübersicht funktioniert nun wieder problemlos


Alpha 2 (#01082003)
	- NEU: Hat ein Forum/Thema zu viele Themen/Beiträge wird es in mehrere Seiten unterteilt
	- NEU: $CONFIG['topics_per_page'] und $CONFIG['posts_per_page'] hinzugefügt, gibt an, wieviele Themen/Beiträge in einem Forum/Thema
	  pro Seite angezeigt werden sollen
	- NEU: User können nun ihr Profil bearbeiten
	- NEU: Im Ordner "db" befinden sich nun alle Datenbankfunktionen, momentan natürlich nur für Dateien (Ordner "filedb")
	- NEU: In allen update_blablabla Funktionen wird nun bei einem upgedateten Wert zwischen "STR" und "INT" unterschieden. Bei "STR"
	  wird einfach der alte Wert durch den neuen ersetzt, bei "INT" wird der alte Wert (eine Zahl) um den neuen verändert.
	- NEU: Die Views eines Themas werden nun mitgezählt
	- NEU: Gäste werden in der Themenansicht schon teilweise erkannt
	- NEU: In Themen kann nun geantwortet werden
	- NEU: Es kann nun auch mit Zitat geantwortet werden, BBCode ist aber noch nicht implementiert
	- NEU: Beim Antworten und Themenerstellen wird nun der neueste Beitrag des Forums korrekt geupdatet
	- NEU: Beim Antworten werden nun die Themen mit der neuesten Antwort ganz oben angezeigt
	- NEU: Themen können nun als wichtig markiert werden, d.h. sie bleiben in der Themenübersicht immer ganz oben
	- NEU: In der Themenübersicht wird nun angezeigt, ob ein Thema wichtig ist und ob es verschoben wurde
	- NEU: Vorschau funktioniert nun auch beim Themenerstellen
	- NEU: Der Autor eines Templates kann sich nun mit Namen des Templates, seinem eigenen Namen, einer URL und einer Emailadresse
	  "verewigen", die Informationen sollen später auf Wunsch des Admins auch unter dem Copyright angezeigt werden
	- NEU: Thementitel können nun vom Ersteller und von Admins bearbeitet werden
	- NEU: Foren und Kategorien können nun administriert werden
	- NEU: Es existieren nun auch Unterkategorien, mit beliebiger Tiefe

	- UPDATE: Kein Unterschied mehr zwischen "Dateizugriffe" und "DB Queries", beides ist nun in "Datenbankzugriffe" zusammengefasst
	- UPDATE: Datei dfunctions.php nach db/filedb verlegt und in functions.php umbenannt
	- UPDATE: update_user_posts(), update_topic_views() und update_topic_replies() aus db/filedb/functions.php entfernt
	- UPDATE: $DEFS wird nun nicht mehr aus Dateien geladen sondern direkt durch ein Array im Skript definiert
	- UPDATE: Forumindex komplett überarbeitet, zeigt nun auch verschachtelte Kategorien an und bietet Möglichkeit
	  Kategorien zu öffnen zu und schließen
	- UPDATE: Beim Registrieren werden nun alle Profilangaben berücksichtigt

	- BUGFIX: In allen update_blablabla Funktionen wird nun auch der geupdatete Wert per value_prepare_db "vorbereitet"
	- BUGFIX: In allen update_blablabla Funktionen werden nun keine Dateien mehr gecached
	- BUGFIX: In der Themenübersicht ist nun auch kein HTML-Code in den Thementiteln mehr möglich
	- BUGFIX: In der Themenansicht werden nun neue Zeilen korrekt dargestellt
	- BUGFIX: Beim Einloggen wird nun bei falscher Eingabe das Passwort nicht mehr schon in das Feld eingetragen


Alpha 1 Build #250402
	- NEU: In $CACHE werden nun per filetostr() ganze Dateien gecached
	- NEU: viewtopic.php nun verfügbar
	- NEU: dfunctions.php: get_posts_data(), get_post_data(), update_forum_data() hinzugefügt
	- NEU: Einige Variablen-Initialisierungen von auth.php nach startup.php verlagert

	- UPDATE: $stats ist nun $STATS

	- BUGFIX: In Thementiteln ist nun kein HTML mehr möglich
	- BUGFIX: Templateklasse kann nun wieder mehr als eine Verschachtelung verwalten


(c) 2004-2005 Tritanium Scripts
http://www.tritanium-scripts.com
```

## Tritanium Bulletin Board 1.2.3
```
***********************************************
Tritanium Bulletin Board - History (German version)
Last changed: 15.12.2002 (Version 1.2.3)
***********************************************

29.07.2001: Version 0.00001 PreAlpha
	- Erste Versuche mit cookies gestartet
	- Name: XBB (eXtendet Bulletin Board)
30.07.2001: Version 0.00002 PreAlpha
	- Es können nun unendlich Threads erstellt und gelesen werden
	- Zu den einzelnen Threads können schon (einzeilige) Antworten erstellt werden
	- Erste grafische "Studien"
	- Navigation hinzugefügt
	- Thread-Aufbau verändert => haben nun neue Funktionen (offen/geschlossen)
	- Foren hinzugefügt
	- Mitglieder-Funktion extrem stark eingeschränkt schon verfügbar
	- Berechnung der Zeit für den Seitenaufbau
31.07.2001: Version 0.0001 Alpha
	- Logo eingefügt
	- einige Funktionen hinzugefügt
	- Seitenaufbau durch pageheader.php und pagetail.php umstrukturiert
	- Navigation im Forum wesentlich erleichtert (Navigationsleiste)
	- "Neues Thema erstellen" und "Antwort erstellen" durch Buttons ersetzt
	- Status Eingeloggt/Nichteingeloggt wird nun per Cookie erkannt
	- Login-Script erstellt
	- index.php ruft nun readforum.php auf und nimmt auch Variablen dafür entgegen
	- Einige Fehler beseitigt
	- Mehrzeilige Texte nun möglich
01.08.2001: Version 0.001 Alpha
	- Anmelde Script erstellt
	- Crypt-Verschlüsselung für Passwort eingebaut
	- reply.php, newtopic.php und readforum.php grafisch überarbeitet
	- Es wird nun angezeigt ob und mit welchen Namen man angemeldet ist
	- In der Forenübersicht wird nun die Anzahl der Themen und Posts angezeigt
	- Kleinere Logik-Fehler beseitigt
02.08.2001: Version 0.01 Alpha
	- Es wird nun korrekt erkannt, wer einen Beitrag/eine Antwort verfasst hat
	- Bei einem neuen Beitrag/einer neuen Antwort werden nun auch die Gesamtzahlen erhöht
	- Neuster Beitrag wird nun in der Forenübersicht korrekt angezeigt
	- Fehler in makedatum() beseitigt: Jetzt werden alle Monatszahlen in -namen umgewandelt
	- Wenn Themen geschlossen sind, kann man nun nichts mehr posten
	- Beiträge können nun von autorisierten Usern (Ersteller, Moderator, Admin) editiert
	  werden
	- Ab jetzt können durch flock() auch mehrere User gleichzeitig auf eine Datei zugreifen
	- In der Forumübersicht werden nun die Moderatoren angezeigt und User können darauf
	  überprüft werden, ob sie Moderator eines Forums sind.
	- Ist man Moderator eines Forums oder Administrator erscheind nun unten eine "Toolbar",
	  mit der man später Threads löschen, verschieben und schließen/öffnen können wird
03.08.2001: Version 0.1 Alpha
	- Nun wird der aktuellste Topic an erster Stelle angezeigt
	- Einige Copyrightinfos korrigiert
	- profile.php erstellt. Nun kann ein Profil angesehen werden und bearbeitet werden
	- Komplette grafische Überarbeitung
	- Name zu Ultimate PHP Board (UPB) geändert und neues Logo erstellt
	- Kleiner Fehler in pageheader.php beseitigt (das Profil wurde nicht angezeigt)
04.08.2001: Version 0.2 Alpha
	- Weiter das Design überarbeitet
	- profile.php fertiggestellt
	- Mit topic.php begonnen. Damit werden Themen gelöscht, geöffnet/geschlossen und
	  verschoben
05.08.2001: Version 0.3 Alpha
	- Wenn das Passwort im Profil geändert wird, wird nun auch das Cookie geupdatet
	- Themen können nun gelöscht und geschlossen/geöffnet werden
	- Der offen/geschlossen Zustand eines Topics wird nun in der Themenübersicht per Bild
	  angezeigt
	- Man kann sich nun nicht mehr mit einem Namen registrieren, der schon existiert
	- Beim Antworten und Topic erstellen wird nun die Anzahl der Posts des Users um 1 erhöht
06.08.2001: Version 0.4 Alpha
	- Signatur-Feature hinzugefügt
	- Einige grafische Fehler verbessert
	- Alle Farbangaben liegen nun in einer externen Datei (settings.php) und sind nun so
	  leichter zu editieren
07.08.2001: Version 0.5 Alpha
	- User können nun gelöscht werden, die Beiträge werden aber nicht gelöscht
	- Umstrukturierung des Topic-Anzeigen Quellcode
08.08.2001: Version 0.6 Alpha
	- Mit der Administration begonnen
	- Nun können neue Foren erstellt werden
	- Falls ein Forum keine Beiträge hat, wird das nun auch angezeigt
	- Wenn ein User nicht eingeloggt ist, bekommt er die ID 0 (=Gast)
	- Foren können nun offen und privat sein, wenn sie privat sind, dürfen nur User, die
	  speziell für dieses Forum autorisiert sind, darauf zugreifen
14.08.2001: Version 0.7 Alpha
	- Einige Sicherheitslücken beseitigt
	- Beim neue-Foren-erstellen werden nun auch die benötigten Ordner/Dateien erstellt
	- settings.php erweitert
	- ad_user.php erstellt: nun können Status und Forumzugriff bestimmt werden
	- ad_forum.php erweitert: Foren können nun geändert werden
	- Es können nun überall die Sonderzeichen "'$\ verwendet werden
	- Ein Fehler in register.php beseitigt (es wurde eine Zeile zu wenig geschrieben)
	- Fehler in der Verlinkung, nachdem man eine Antwort erstellt hat, beseitigt
	- HTML Befehle können nun nicht mehr verwendet werden
15.08.2001: Version 0.8 Beta
	- 1. öffentlicher Test erfolgreich => Beta Status
	- Smilies hinzugefügt
	- Topicbild-Feature hinzugefügt
	- edit.php vervollständigt
	- einige kleinere Fehler beseitigt
	- Rankingbilder hinzugefügt
	- regeln.php erstellt
	- Zum registrieren müssen nun die Boardregeln akzeptiert werden
	- Einzelne Beiträge können nun gelöscht werden
16.08.2001: Version 0.9 Beta
	- Fehler beim Forumerstellen beseitigt (neue Ordner/Dateien bekamen nicht 777)
	- Kategorien erstellt, voll funtionsfähig (in ad_forum.php integriert)
	- Mit den PMs begonnen
	- Wartungsmodus eingebaut (nicht sehr effizient :-), sperrt aber die wichtigsten
	  Funktionen)
	- settings.php erweitert
17.08.2001: Version 0.91 Beta
	- Administration übersichtlicher und "ansprechender" gemacht
	- functions.php erweitert
20.08.2001: Version 0.92 Beta
	- pagetail.php zeigt nun bei Admin-Status auch einen Link zur Administration an
	- Bei PMs wird nun erkannt und angezeigt, ob sie gelesen oder ungelesen sind
	- PMs können nun gelöscht werden
21.08.2001: Version 0.93 Beta
	- Formular um PMs zu verschicken erstellt
	- pageheader.php zeigt nun bei Bedarf "Thema", "Antwort" usw. anstatt des UPB Namen an
	- Richtiges User Ranking eingebaut (3 Stufen)
	- functions.php um die PM-Funktionen erweitert
22.08.2001: Version 0.94 Beta
	- UPB-Code angefangen (fett und kursiv)
	- PMs können nun verschickt werden
23.08.2001: Version 0.95 Beta
	- UPB-Code erweitert: Nun können auch URLs, Emailadressen und Bilder eingefügt werden
	- Fehler in faq.php beseitigt
	- "News"-System eingebaut (aber noch kein Web-Interface verfügbar)
	- in reply.php und newtopic.php jeweils ein Sicherheitloch beseitigt
	- PM-System fast fertig gestellt
	- faq.php fertiggestellt
	- wenn ein Thema geschlossen ist, man aber Mod des Forums oder Admin ist, kann man
	  nun trotzdem noch Antworten erstellen
24.08.2001: Version 0.96 Beta
	- Fehler in reply.php und newtopic.php beseitigt (Es konnte niemand mehr posten...)
	- PMs fertiggestellt, d.h. PMs können nun beantwortet werden und es wird eine PM-Box
	  Statistik unten angezeigt (ungelesene Nachrichten...)
25.08.2001: Version 0.97 Beta
	- Es wird nun nur noch die gewünschte Anzahl Themen/Beiträge pro Seite angezeigt
	- Administration komplett überarbeitet (Nav-Leiste, Login...)
	- Fehler in pm.php beseitigt (es wurde immer nur bis zum ersten Leerzeichen gesendet)
26.08.2001: Version 0.98 Beta
	- Webinterface für die News hinzugefügt (ad_news.php)
31.08.2001: Version 0.99 Beta
	- Fehler in newtopic.php beseitigt (Smilies wurden falsch angezeigt)
	- Downloadversion erstellt
	- Forumsystem komplett umgestellt (es werden nun keine neuen Ordner mehr gebraucht)
01.09.2001: Version 0.991 Beta
	- Einige Fehler beseitigt
	- Suche eingebaut(search.php)
	- ad_user.php bei "Userstatus" überarbeitet
02.09.2001: Version 0.992 Beta
	- "Read-Only" Status für Foren eingebaut (auch in der Administration)
	- Darstellungsfehler beseitigt
	- viewip.php eingebaut, zeigt die IP eines beliebigen Beitrages an (nur Admins und Mods)
03.09.2001: Version 0.993 Beta (offiziell)
	- Rankings können nun selber bestimmt werden
04.09.2001: Version 0.994 Beta (offiziell)
	- Fehler in ad_user.php beseitigt (es wurde nicht der richtige Status angezeigt)
	- pageheader.php und pagetail.php in Administration integriert
06.09.2001: Version 0.995 Beta
	- Status "banned" und "killed" für User eingebaut
	- Kleine Überarbeitung von ad_user.php
21.09.2001: Version 0.996 Beta
	- WhoIsOnline begonnen (wio.php), Grundgerüst steht schon
	- Viele kleinere Fehler beseitigt
22.09.2001: Version 0.997 Beta
	- WhoIsOnline komplett integriert
	- User können nun beim Login wählen, ob sie als "online" angezeigt werden sollen
	- Überarbeitung von login.php
	- Einige Fehler beseitigt (vor allem mit WhoIsOnline)
	- Anzahl der Seiten eines Themas wird nun auch in der Topic-Übersicht angezeigt
	- Administration überarbeitet
23.09.2001: Version 0.998 Beta
	- Eingabefelder für neue Beiträge vergrößert
	- Webinterface um Rankings zu bearbeiten erstellt (Administration)
	- WhoIsOnline in Administration integriert
	- Fehler in newtopic.php und reply.php beseitigt (Administratoren wurden nicht erkannt)
08.10.2001: Version 0.999 Beta (offiziell)
	- ad_rank.php fertiggestellt
	- Smilie-System komplett umgestellt, es können nun eigene Smilies bestimmt werden
	- ad_smilies.php erstellt - Webinterface für eigene (T-)Smilies
	- WhoIsOnline kann nun bei Bedarf (de-)aktiviert werden
	- Mit kompletter Überarbeitung des Codes begonnen, Kommentare werden nun auch eingebaut
	- Fehler in readforum.php beseitigt, die Seitenanzahl eines Themas wurde falsch
	  angezeigt und eigene T-Smilies wurden gar nicht angezeigt
	- Fehler in topic.php beseitigt, Mods wurden nicht erkannt
	- Durch ein Cookie wird man nun nach dem Einloggen wieder dorthin gebracht, wo man
	  vorher war, falls man sich ein Forum oder Thema angesehen hatte
	- Fehler in edit.php beseitigt, falls ein Thema ganz gelöscht wurde, wurde zu viel (1)
	  von der Gesamtzahl abgezogen
	- In ad_rank.php müssen nun nur noch die Anzahl der Sterne angegeben werden und nicht
	  der gesamte HTML-Code
	- User können nun ihre Homepage angeben
	- Fehler in functions.php beseitigt, der "gelöscht"-Status eines Users wurde nicht
	  korrekt erkannt
	- Themen können nun verschoben werden
	- Viele Fehler in functions.php beseitigt, Daten wurden machmal nicht "imploded"
30.10.2001: Version 1.0 Beta (offiziell)
	- Beschriftungsfehler in ad_forum.php beseitigt
	- Codeüberarbeitung zum größten Teil abgeschlossen
	- Beim Forenerstellen stehen nun wesentlich mehr Optionen zur Verfügung
	- Fehler beseitigt (viewip.php) : Man konnte nur eine IP sehen, wenn man Mod UND
	  Administrator war
	- Fehler beseitigt (readforum.php): Wenn man keine hp hatte, hatte man trotzdem die
	  des "Vorbeitrags" bekommen, falls es einen gab
	- Neuer UPB-Code: Zitat ([quote][/quote]), es kann nun auch mit Zitat geantwortet
	  werden
	- Neuer UPB-Code: Unterstrichen ([u][/u])
	- Neuer UPB-Code: Durchgestrichen ([s][/s])
	- Neuer UPB-Code: Code ([code][/code])
	- Neuer UPB-Code: Textfarbe ([color=][/color])
	- Neue Funktion: Bei jedem Beitrag ist nun ein Link, um dem Ersteller eine PM zu senden
	- User können nun ein Bild angeben, dass bei jedem Beitrag angezeigt wird und automatisch
	  verkleinert wird, falls es zu groß ist
	- Mail-Einstellungen liegen nun in mailsettings.php
	- User können sich nun über neue Antworten auf ihr Thema per Mail benachrichtigen lassen
	- Neue Funktion: Newsletter. Über die Administration kann nun ein Newsletter geschrieben
	  werden, wahlweise per PM oder Email und wahlweise an Alle, nur an Admins oder nur an Mods.
	- Fehler beseitigt: get_pm_status() hat nicht das richtige Ergebnis geliefert
	- Fehler beseitigt: Falls PMs Anführungszeichen enthielten, wurden sie komplett falsch
	  gesendet
	- Einige Farbwerte in settings.php ausgelagert
	- Die Seitenaufbauzeit wird nun nur noch bei Bedarf angezeigt
	- Fehler beseitigt: An manchen Stellen wurde der Userstatus nicht richtig erkannt
	  ("Gelöscht" anstatt "killed")
	- Foren können nun endlich verschoben werden
	- Verschieben von Kategorien ist nun "sicherer"
	- Es wird nun "1" anstatt "yes" für die verschiedenen Stati von Beiträgen verwendet, was
	  Speicherplatz spart
	- Der letzte Beitrag eines Forums wird nun detaillierter angezeigt
	- Der User ist nun (endlich!) immer noch eingeloggt, auch wenn er den Browser beendet
	  und wieder startet. Zum Löschen des Cookies muss der User sich einfach nur ausloggen
	- Alle Userstati werden nun durch Zahlen erkannt (1,2,3,4,5), was wiederum Platz spart
	- Alle Forenstati werden nun durch Zahlen erkannt (wie bei Userstati)
	- In settings.php kann nun selbst die Bezeichnung für Admin, Mod, Verbannt und Gelöscht
	  angegeben werden
	- Fehler in WIO beseitigt: Der User wurde nicht korekkt zu Themen weitergeleitet
	- Wartungsmodus nun wesentlich effektiver
	- Per settings.php kann nun eingestellt werden, dass nur eingeloggte User das Forum
	  betreten können
	- Alle Scripte außer der Administration werden nun über index.php aufgerufen, was nun
	  vieles einfacher macht (für mich zumindest :-)
	- In der Signatur kann nun auch UPB-Code verwendet werden, aber nicht [quote][/quote]
	- Wenn User Moderatoren beim Forenändern/erstellen werden, wird der Status nun
	  automatisch zugewiesen (endlich!)
	- Die weiterleitung durch ein Cookie nach dem Einloggen wurde erweitert, funktioniert
	  nun auch mit newtopic.php und reply.php
	- In der Themenübersicht werden nun andere Icons verwendet, wenn der Beitrag über 15
	  Antworten hat
	- Endlich wird nun auch sowohl in der Forenübersicht, als auch in der Themenübersicht
	  abgezeigt, ob ein neuer Beitrag seit dem letzten Besuch vorhanden ist
	- Auf Wunsch wird nun in der Forenübersicht eine Boardstatistik angezeigt
	- In den Navigationsleisten der Administration ist nun auch ein Link zurück zum Forum
	  integriert
	- Neue Funktion: Mitgliederliste. Man kann sich diese anzeigen lassen und sogar nach
	  verschiedenen Aspekten sortieren
	- Im Profil und in der Mitgliederliste werden nun, falls man Admin ist, direkt Links
	  zur Administration angezeigt um die User dort direkt bearbeiten zu können
	- Neue Funktion: IP-Sperre. IPs können nun gesperrt werden, wahlweise für ein bestimmtes
	  Forum oder für das gesamte UPB. Die Sperrzeit kann auch festgelegt werden bzw. die IP
	  für immer gesperrt werden. Dazu ad_ip.php erstellt.
	- Fehler beseitigt: Wenn ein Forum keinen Mod hatte und es privat war, hatte trotzdem
	  jeder Zugang
23.01.2002: Version 1.1 Final (offiziell)
	- 1. Finalversion
	- Bei Themen wird nun überprüft, ob auch ein Titel eingegeben wurde
	- Bei den Memberbildern wird nun keine Fehlermeldung mehr ausgegeben
	- ad.php heißt jetzt adminpanel.php, was ein Problem mit zu kurzen Dateinamen beseitigt
	- Bei der automatischen Mail-Benachrichtigung wird nun auch ein Link zum Thema angegeben
	- Der Text für die automatische Mail-Benachrichtigung kann nun selber bestimmt werden
	- Zitate haben nun eine größere Schrift
	- Bei neuen Themen und neuen Antworten kann man sich nun auf Wunsch erst eine Vorschau
	  anzeigen lassen
	- Alle Themen, deren letzter Beitrag ein bestimmtes Alter hat, können nun auf einmal
	  über die Administration gelöscht werden (auf Wunsch in allen oder nur einem Forum)
	- Mods werden nun je nach Einstellung des jew. Forums bei neuen Themen per Mail
	  benachrichtig
	- Alle globalen Cookie-Variablen wurden nun durch "normale" ersetzt, was Probleme mit
	  bestimmten PHP-Pugins beseitigt
	- Es kann nun festgelegt werden, ab wievielen Einträgen ein Thema als "hot" gilt
	- Die Zeiten werden nun richtig angezeigt (wenn die Zeitzone korrekt angegeben wird...)
	- Fehler beseitigt: Beim Bearbeiten von Kategorien wurde manchmal der Name nicht
	  richtig angezeigt
	- Beim Forenerstellen/-ändern werden nun alle Kategorien in einer Auswahlliste angezeigt
	- Viele Meldungen werden nun per Template angezeigt, was die Forenmodifizierung
	  einfacher macht
	- Man kann man sich, falls man sein PW vergessen hat, ein neues zuschicken lassen
	- Ab jetzt liegen nur noch Beiträge in /foren, alles andere in /vars
	- User können nun ihren Namen und ihre ICQ-Nummer eingeben
	- ad_user.php überarbeitet, hat nun mehr Funktionen und ist "besser"
	- Falls das Forum geupdatet wurde, wird nun jeder User nach dem Einloggen erst mal zu
	  seinem Profil geleitet, um die Angaben zu ergänzen
	- Fehler beseitigt: User konnten maximal nur zu einem privaten Forum Zutritt haben
	- Einige Dateien überarbeitet: Gesamtperformance sollte nun besser/höher sein
	- News komplett überarbeitet: Haben nun wesentlich mehr Konfigurationsmöglichkeiten, es
	  gibt sogar 2 verschiedene Anzeigemöglichkeiten
	- Beim Verschieben wird nun nicht mehr das Ursprungsforum als Zielforum zur Auswahl
	  gestellt
	- umfangreiche Logging-Funktion eingebaut
	- Nach Antwortenerstellen und in der Forenübersicht beim letzten Beitrag wird man direkt
	  auf die Seite des letzten Beitrags gelinkt (falls es mehrere Seiten sind...)
	- Einige "kosmetische" Korrekturen
	- Zur technischen Statistik ist nun die Anzahl der Dateien, die per file() geöffnet wurden,
	  hinzugekommen
	- Foren können nun auch gelöscht werden
	- Fehler beim Forenbearbeiten beseitigt: Mods wurden nicht korrekt in ihrem Status
	  umgestellt
	- Die Mitgliederliste zeigt nun nach Status sortiert korrekt an (also sekundär nach
	  Posts sortiert) und wurde außerdem überarbeitet
	- Admins können nun nicht mehr fremde PM-Boxen einsehen
	- SID in alle URLs integriert
	- Es wird nun angezeigt, wie oft ein Thema schon "besucht" wurde
	- Logindaten und WIO werden nun per Session gespeichert, was viel Kompatiblität schafft
	  und viele Cookieprobleme beseitigt
	- Forum komplett auf CSS umgestellt
	- Bei Mails vom Forum wird nun auch eine Absenderadresse angegeben
	- Bei geringem Speicherplatz wird der nun Admin gewarnt, bzw. das Forum gesperrt
	- Viele Mailfunktionen hinzugefügt
	- Funktion eingebaut, um das Forum schnell und komplett per Browser zu sperren
	- Wenn ein Forum privat ist, wird beim letzten Beitrag nur das Datum angezeigt
	- Die Anzahl der Sterne für Mods und Admins können nun selber bestimmt werden
	- GZIP Kompression eingebaut, was Traffic spart (wenn zlib-Modul installiert ist und der
	  Server nicht sowieso schon alles komprimiert)
	- In Beiträgen ist nun HTML-Code möglich
	- Es kann nun für jedes Forum extra bestimmt werden, ob HTML-Code aktiviert sein soll
	  oder nicht
	- In der Forenübersicht werden nun auf Wunsch die letzten 5 Beiträge angezeigt
	- User werden nun bei Bedarf wirklich gelöscht (d.h. auch die Dateien)
	- Durch Filecaching konnte die Anzahl der geöffneten Dateien zum Teil um bis zu 85%
	  gesenkt werden (Geschwinidgkeitszuwachs vor allem bei mehreren Benutzern)
	- Ein User kann nun bestimmen, ob er Emails vom Forum erhalten will und ob seine
	  Emailadresse angezeigt werden soll
	- formmail.php erstellt: Dient zum Verschicken von Mails an User, die ihre Emailadresse
	  nicht anzeigen lassen wollen
	- Mitgliederliste kann nun bei Bedarf deaktiviert werden (da sie später unheimlich viele
	  Ressourcen verbrauchen könnte)
	- Nun kann per externe Dateien WIO und letzte x Beiträge auf der Website angezeigt werden
	- Suche stark verbessert, es kann nun in verschiedenen Dingen gesucht werden, eine
	  "Altersgrenze" ist nun auch verfügbar
26.05.2002: Version 1.2 (offiziell):
	- Name geändert in "Tritanium Bulletin Board" (TBB)
	- Fehler in auth.php beseitigt: Login-Cookies wurden nicht erkannt
	- Fehler in sendpw.php beseitigt: Mails wurden gar nicht abgeschickt
	- Fehler in ad_newsletter beseitigt: Anstatt an die Emailadrese wurde an die ID verschickt
	- Ab jetzt muss ein Betreff für eine PM eingegeben werden
	- Die gesamte Sprache des Forums ist nun per language-Datei konfigurierbar
	- "Datenbank" komplett geändert, nun gibt es keine Probleme mehr mit bestimmten Zeichen
	- Es werden nun nur noch die benötigten Backslashes gelöscht
	- Die Forenübersicht arbeitet nun vor allem bei mehreren Kategorien und vielen Foren
	  schneller
	- Gruppensystem eingebaut
	- Forenrechte komplett umgestellt, nun wesentlich umfangreicher und exakter zu
	  konfigurieren
	- In der Forenübersicht werden nun beim letzten Beitrag eines Forums auch der
	  entsprechende Smilie angezeigt
	- Beim Passwortsenden wird nun nicht mehr die Emailadresse angezeigt
	- search.php zeigt nun korrekt an, dass kein Ergebnis gefunden wurde
	- ext_lposts.php zeigt nun die richtigen Links an (ohne Pfad)
	- Falls ein Moderator nicht mehr existiert wird dieser nun in der Forenübersicht auch
	  nicht mehr angezeigt
	- Wenn in der Mitgliederliste weitergeblättert wird, dann bleibt die Sortiermethode nun
	  erhalten
	- Gastposting eingebaut
	- Umfragen eingebaut
	- Fehler beseitigt: Beim Themenerstellen können nun keine Foren mehr angeben werden, die
	  nicht existieren
	- Newsletterfunktion sollte nun korrekt arbeiten
	- Es wird nun die "echte" Anzahl der momentan registrierten Besucher angezeigt und nicht
	  mehr die Anzahl der insgesamt bisher überhaupt registrierten Besucher
	- Es ist nun möglich, das Forum mit einer anderen CSS-Datei aufzurufen
	- In der Themenübersicht werden nun zulange Thementitel automatisch "umgebrochen"
	- "Letzte Beiträge" und die Signatur werden nun auch gegebenenfalls zensiert
	- TBB-Codes [center][/center] und [marquee][/marquee] hinzugefügt
	- ad_user.php verfügt nun über eine "echte" Suche
	- Man kann nun die Registrierung sperren und eine maximale Userzahl festlegen
	- In der Administration können nun auch neue User erstellt werden
	- Die Userverwaltung in der Administration verfügt nun über eine "echte" Suche
	- Kategorien werden nun nur noch angezeigt, wenn ihr ein Forum zugewiesen wurde
	- User können sich in ihrem Profil nun selbst löschen
	- Bei "Passwort vergessen" muss man nun den Nick und nicht die ID angeben
	- Es kann nun angegeben werden, ob Foren, zu denen man keinen Zugriff hat, angezeigt
	  werden sollen
	- Es können nun beliebig viele PMs auf einmal gelöscht werden
	- Alle Einstellungen können nun auch per Administration vorgenommen werden
	- Es ist nun nicht mehr möglich sich mit einem Trick mehrmals mit dem selben Namen zu
	  registrieren
	- Per [img][/img] kann nun kein Javascript mehr verwendet werden
	- TBB-Code kann nun wesentlich einfacher per Buttons eingefügt werden
	- Das Forum kann nun mit einer anderen CSS-Datei, als in den settings angegeben
	  aufgerufen werden
04.08.2002: Version 1.2.1 (offiziell):
	- Per Tabulatoren kann nun die Datenstruktur nicht mehr zerstört werden
	- Beim Antworten erhält man keine Emailbenachrichtigung mehr bei "eigenen" Themen
	- "Über Antworten benachrichtigen" macht nun das was man will
	- Beim Antworten sollten die "neusten Posts" nun richtig angezeigt werden
	- Der Umfragebalken sollte nun in allen Browsern richtig angezeigt werden
	- Keine Fehlermeldung mehr, wenn man als Gast eine PM schreiben will
	- Tabellenweite bei Neuem Thema/Antwort erstellen sollte nun stimmen
	- Beim Einloggen sollte es nun keine Probleme mehr mit den Cookies geben
	- Suchfunktion funktioniert nun auch ausgeloggt
	- Moderatoren benachrichtigen sollte nun korrekt funktionieren
	- Es ist nun nicht mehr möglich leere Beiträge zu posten
	- ext_lposts.php zeigt nun richtig an (geupdatet wurde aber ext_functions.php!)
	- Beim Newsletter versenden wird nun "per PM" und "per Mail" richtig verarbeitet
	- Die "Under-Construction"-Nachricht wird nun korrekt angezeigt
	- spmbox.php und index.php in die Sprachdatei fertig integriert
	- Forum-Links können nun ohne Bedenken eingefügt werden
	- [quote] funktioniert nun korrekt
08.12.2002: Version 1.2.2 (offiziell):
	- Sicherheitslücken endlich (hoffentlich) beseitigt
	- HTML-Fehler in adminpanel.php beseitigt
	- Beschriftungsfehler in ad_forum.php beseitigt (aber lng_admin.php geupdatet!)
15.12.2002: Version 1.2.2 (offiziell):
	- Nun sollten alle korrekten Emailadressen auch erkannt werden
	- Fehler beim Profil-ändern entfernt
	- Ein Nick darf nun maximal 15 Zeichen lang sein
	- Probleme mit Registrierungen und Profiländerungen (wegen zu alter PHP-Version)
	  beseitigt


(c) 2001-2002 Tritanium Scripts
http://www.tritanium-scripts.com
```