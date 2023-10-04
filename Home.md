Inhaltsverzeichnis
1.  [Beschreibung des FILERO Plugins](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__493_1913572327)

1.1.  [Einstellung „Mehrere Bewerter_innen“](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__495_1913572327)

1.2.  [Einstellung “Feedbacks erst nach Bewertung archivieren”](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__497_1913572327

1.3.  [Eigenständigkeitserklärung](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__499_1913572327)

1.4.  [UI - Anzeigen zur Archivierung ](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__501_1913572327)

2.  [Technische Dokumentation](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__503_1913572327)

2.1.  [Installation und Aktualisierungen](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__505_1913572327)

2.2.  [Archivierung](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__507_1913572327)

2.2.1.  [Kommunikation Moodle – FILERO – Moodle](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__726_1913572327)

2.2.2.  [Verifikation von Dateitransfers](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__509_1913572327)

2.2.3.  [Logging - Aufzeichnungen der Kommunikation zur Archivierung](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__511_1913572327)

2.3.  [Zeitstempel von Dateien](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__513_1913572327)

2.4.  [Globale Einstellungen des Plugins](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__515_1913572327)
2.5.  [Plugin Tabellen der Moodle Datenbank](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__517_1913572327)

2.5.1.  [Tabelle assignsubmission_filero](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__519_1913572327)

2.5.2.  [Tabelle assignsubmission_file](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__521_1913572327)

2.6.  [Copyright und Lizenz](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__523_1913572327)

2.7.  [Notizen zur Entwicklung des Plugins](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__525_1913572327)

2.7.1.  [Vertragsgegenstand Entwickler](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__527_1913572327)


2.7.2.  DHBW Projekt "DMS - Abgabe Bachelorarbeiten (DiPa)" Projektbeschreibung:

2.7.3.  [Anforderungsprofil und Umsetzung](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__531_1913572327)

2.7.3.1.  [Anforderung DHBW ab 2. Juni 2023](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__533_1913572327)

2.7.3.2.  [Anforderung der DHBW ab 7. Juli 2023](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__535_1913572327)

2.7.3.3.  [Anforderung der DHBW ab 21. Juli 2023](https://github.com/HarryBleckert/filero/wiki/_new#__RefHeading__537_1913572327)


1.   Beschreibung des FILERO Plugins
Das Plugin ist ein Subplugin der Moodle Aktivität "Aufgaben -> Abgaben" (Assign->Submissions). 
Es ermöglicht die rechtssichere Archivierung von Abgaben und Feedbacks inklusive der abgegebenen und annotierten Dateien nach FILERO DMS.
Als Entwurf gespeicherte Abgaben werden nicht archiviert und nicht mit den verbundenen Aufgaben synchronisiert.
Die Archivierung erfolgt jeweils unmittelbar nach Abgaben und Feedbacks bzw Bewertungen.
Der Archivierungsstatus wird in einer eigenen Spalte "Archivierung" unter "Aufgabe -> Abgaben einsehen" detailliert beschrieben. 
Bewerter_innen haben zusätzlich die Möglichkeit über einen Button "Log anzeigen" das gesamte Log der Archivierung einzehen.
Dazu werden bei Abgaben auch alle Daten zur Einverständniserklärung archiviert, wenn diese Einstellung gesetzt ist.
Wenn Abgaben gelöscht oder in den Enwurfsmodus zurückgesetzt werden, dann wird das FILERO Archiv der Abgaben und Feedbacks gelöscht.
Wenn Kurse oder Aufgaben gelöscht werden, bleiben die respektiven FILERO Archive erhalten.
Das Plugin ist standardmäßig nicht aktiviert. 
Diese Voreinstellung kann in den globalen Plugin Einstellungen geändert werden.


1.1.   Einstellung „Mehrere Bewerter_innen“

Wenn die globale Plugin Einstellung "Mehrere Bewerter_innen" aktiviert ist, dann werden Dateiabgaben aus Aufgaben eines Kurses mit dem konfigurierbaren Tag "Prüfungsabgabe" im Titel der Aufgabe in alle Aufgaben desselben Kurses mit dem Tag "Gutachten" im Titel (DHBW: Erstgutachten, Zweitgutachten) synchronisiert und so mehr als einer Bewerter_in zugänglich gemacht.
Bewerter_innen können, je nach Einstellung der Aufgaben, Prüfungsabgaben. aus allen so verbundenen Aufgaben auch löschen oder in den Entwurfsmodus zurücksetzen.
Wenn Abgaben gelöscht oder in den Entwurfsmodus zurückgesetzt werden, dann werden bereits archivierte Abgaben allen verbundenen Aufgaben sowie in FILERO und in den Tabellen des Plugins gelöscht.
Die globale Voreinstellung dieses Features ist "Ja".


1.2.   Einstellung “Feedbacks erst nach Bewertung archivieren”

Die Voreinstellung ist Ja.
Wenn aktiviert, dann werden Feedbacks der Bewerter_innen erst nach erfolgter Bewertung nach FILERO archiviert.
Falls bereits bei deaktivierter Einstellung bereits Feedbacks nach FILERO archiviert wurden, bleiben diese erhalten, werden aber erst nach Bewertung aktualisiert.


1.3.   Eigenständigkeitserklärung

Wenn per Einstellung gesetzt (Standard), dann erzwingt das Plugin die Einholung der Erklärung zur Eigenständigkeit vor Abgaben.
Der Name des Abgebenden, Datum und Uhrzeit der Abgabe und die genutzte IP Nummer werden zusammen mit dem Text der Eigenständigkeitserklärung in der FILERO Tabelle gespeichtert und archiviert.


1.4.   UI - Anzeigen zur Archivierung 

Im Bereich "Aufgabe –> Alle Abgaben anzeigen" gibt es eine Spalte "Archivierung".
In dieser Spalte werden Informationen zur Archivierung angezeigt.
Falls es noch keine Archiverung gibt, wird dort nur ein Bindestrich angezeigt (Moodle Standard).
Sobald Daten und Dateien archiviert wurden, steht dort der Text "Daten und N Dateien".
"N" ist die jeweilige Anzahl der archivierten Dateien. Rechts neben dem Text ist ein  ↓ - Symbol.
Nach Klick auf Text oder Symbol werden Details zur abgegebenen Eigenständigkeitserklärung und zu den archivierten Dateien angezeigt. 
Ein erneuter Klick (Toggle) auf den oben genannten Text verbirgt diese Details wieder.
Unter dem oben genannten Text befindet sich ein Button "Logs anzeigen".
Ein Klick auf diesen Button öffnet ein neues Browser Tab mit der vollständigen Aufzeichnung aller Archivierungs- und Löschvorgänge. 
Studierende sehen diesen Button nicht.


2.   Technische Dokumentation

Das FILERO Plugin wurde als reguläres Open Source Moodle Plugin gemäß Moodle Coding Richtlinien (PSR-12) unter GNU GPL entwickelt.
Einschränkung: Die Regeln zur ausschliesslichen Kleinschreibung von Variablen mussten teilweise mißachtet werden, da Fileo Variablen mit Kapitalisierung erwartet und zurückgibt.
Entwicklungsumgebung waren PHP 8.1, MariaDB und Debian Bullseye Linux.
Für Verbindungen zur Datenbank wurde ausschliesslich die DB API von Moodle genutzt.
Die aktuelle Version ist v1.0.0-rc (2023090600)


2.1.   Installation und Aktualisierungen

Das Plugin wird über ein öffentliches gitHub Repositoy aktualisiert und verwaltet.

gitHub Repository: github.com/HarryBleckert/FILERO
Hinweise zur Installation im README.md des gitHub Repositoriums.

Verbesserungsvorschläge und Fehlermeldungen bitte dort als Issues eintragen.
Wichtig: Bei Fehlermeldungen immer die Versionsnummer des Plugins, die Versionsnummer von Moodle sowie Datum und Uhrzeit angeben. Optimalerweise auch einen Screenshot liefern.


2.2.   Archivierung

2.2.1.   Kommunikation Moodle – FILERO – Moodle

Es wird eine SOAP WSDL Schnittstelle benutzt um mit FILERO zu kommunizieren.
Die Schnittstelle nutzt die Standard SOAP Funktionen von PHP 8.1.
Dateien werden als Base64 kodierter Stream übertragen.


2.2.2.   Verifikation von Dateitransfers

Zur Verifikation des Dateitransfers erhält FILERO SHA1 Content Hashes  und SHA512 Content Hashes. FILERO bildet aus dem Inhalt der erhaltenen Dateien einen eigenen SHA512 Hash und bestätigt diesen gemeinsam mit anderen Daten in der jeweiligen Antwort auf eine Archivierung.
Das Plugin vergleicht die selbst errechneten SHA512 Hashes mit dem von FILERO empfangenen SHA512 Hashes. Nur wenn alle SHA512 Hashes aller archivierten Dateien übereinstimmen wird das Flag "filerovalidated=1" in der Tabelle assignsubmission_filero gesetzt und die Archivierung wird als erfolgreich markiert und in den Tabellen des Plugins gespeichert.


2.2.3.   Logging - Aufzeichnungen der Kommunikation zur Archivierung

Die gesamte Kommunikation wird in Logdateien gespeichert. Pro Datensatz zur Abgabe (Submission) gibt es jeweils eine Logdatei. Die Logdateien werden permanent gespeichert und können nur extern gelöscht werden.
Speicherort der Logdateien ist ein vom Plugin angelegtes Unterverzeichnis "FILERO", dass im "dataroot" – Verzeichnis der jeweiligen Moodle Instanz angelegt wird.
Die Logdateien werden mit den Dateinamen "submission_<submission id>.log" angelegt.
Logdateien können durch Klick auf den Button "Log anzeigen" in der Spalte "Archivierung" eingesehen werden. Es wird nach dem Öffnen immer an das Ende einer Logdatei gescrollt.
Der Button wird Studierenden (role id = 5) nicht angezeigt.


2.3.   Zeitstempel von Dateien

Nach dem Upload einer Datei sind die OS Zeitstempel der Datei dem Browser und damit auch Moodle nicht bekannt.
Die Zeitstempel in Moodle sind Datum des Hochladens (timecreated) und gegebenenfalls der Modifikation des Dartensatzes einer Datei.
In der Tabelle mdl_files sind es immer die Daten der Anlage des Datensatzes (Hochladen abgeschlossen und Datensatz angelegt)


2.4.   Globale Einstellungen des Plugins

2.5.   Plugin Tabellen der Moodle Datenbank

Das Plugin nutzt 2 eigene Tabellen zum Speichern von Informationen zur FILERO Arcvhivierung:
assignsubmission_filero und assignsubmission_filero_file.


2.5.1.   Tabelle assignsubmission_filero

Ein Datensatz für jeden Teilnehmer und jede Aufgabe.


2.5.2.   Tabelle assignsubmission_file

Ein Datensatz für jede archivierte Datei.


2.6.   Copyright und Lizenz

Angaben im FILERO Moodle Plugin zu Copyright und Lizenz:
@package assignsubmission_filero
 * @copyright 2012 NetSpot {@link http://www.netspot.com.au}
 * @copyright 2023 onwards DHBW {@link https://dhbw.de/}
 * @license   https://www.gnu.org/licenses/gpl-3.0.html GNU GPL v3 or later
 * @author    Harry@Bleckert.com für LIB-IT DMS GmbH {@link https://www.lib-it.de/}
